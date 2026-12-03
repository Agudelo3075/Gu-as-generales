---
titulo: "Redes — HTTP, TLS y certificados"
categoria:
  - "13. Penetration Tester — SO y redes profundo"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "so-y-redes-profundo"
  - "guia-completa"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[HTTPS - TLS]]"
  - "[[Cadena de confianza]]"
  - "[[Security headers (CSP, HSTS)]]"
  - "[[Redes — TCP, UDP y sockets]]"
  - "[[Redes — DNS en detalle]]"
  - "[[SQLi detección y explotación]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Redes — HTTP, TLS y certificados — Guía detallada 🧰

> Del request HTTP al handshake TLS 1.3: códigos de estado, headers, cookies, cadenas de confianza y HSTS. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

HTTP es texto estructurado; TLS es la capa de cifrado y autenticación que lo protege. Un pentester web que no sabe leer `curl -v` o `openssl s_client` depende de herramientas que no entiende.

La mayoría de los hallazgos importantes (Cookie sin Secure, HSTS ausente, certificado caducado, CAA permisivo) se ven en la cabecera, no en un exploit.

HTTPS no significa "seguro": significa "cifrado hasta quien tenga el certificado válido".

## 2. Base teórica

**HTTP request:** método (GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS), ruta, versión, headers (Host, User-Agent, Accept, Authorization, Cookie, Content-Type).

**Response:** código (1xx info, 2xx OK, 3xx redirect, 4xx cliente, 5xx servidor), headers (Set-Cookie, Location, Cache-Control, Content-Type, Server, Content-Security-Policy, Strict-Transport-Security).

**Versiones:** HTTP/1.1 (texto, keep-alive), HTTP/2 (binario, multiplexación, HPACK), HTTP/3 (QUIC/UDP, TLS 1.3 integrado).

**Cookies:** `HttpOnly`, `Secure`, `SameSite`, `Domain`, `Path`, `Expires`.

**TLS 1.3 handshake:** ClientHello (SNI, ALPN, cipher suites, key share) → ServerHello + certificado + CertificateVerify + Finished → cliente Finished. 1-RTT; 0-RTT con sesión reanudada (riesgo de replay).

**Certificado X.509:** subject, SAN (lo que realmente se valida), issuer, validez, key usage, cadena hasta un CA raíz del trust store.

**Extensiones:** SNI (nombre en ClientHello), ALPN (`h2`, `http/1.1`), OCSP/CRL (revocación), HSTS ( fuerza HTTPS), CAA (restrige emisores).

**mTLS:** el servidor también pide certificado al cliente.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `curl -v https://dominio` | request/response + TLS |
| `curl -I https://dominio` | solo headers |
| `curl -H 'Authorization: Bearer TOKEN' url` | autenticación |
| `curl -c cookies.txt -b cookies.txt url` | guardar/enviar cookies |
| `openssl s_client -connect host:443 -servername host -showcerts` | cadena y cipher |
| `echo \| openssl s_client -connect host:443 2>/dev/null \| openssl x509 -noout -text` | ver certificado |
| `openssl x509 -in cert.pem -noout -dates -subject -ext subjectAltName` | SAN y validez |
| `testssl.sh host:443` | auditoría TLS |
| `sslscan host:443` | ciphers |
| `nmap --script ssl-cert,ssl-enum-ciphers -p 443 host` | desde Nmap |
| `http --headers url` | HTTPie |
| `curl --http2 -I https://host` | forzar h2 |

## 4. Flujo práctico en Kali

1. Levantá un servidor HTTP local con `python3 -m http.server` y mirá `curl -v`
2. Agregá HTTPS con un certificado autofirmado y observá el error de confianza
3. Generá CA + certificado con SAN correcto y verificá que `curl --cacert ca.pem` confía
4. Revisá `openssl s_client` y explicá cada línea del handshake
5. Configurá HSTS y compará headers antes/después
6. Comprobá una cookie con y sin `HttpOnly`/`Secure` y explicá el riesgo.

## 5. Profundidad: qué pasa por dentro

La validación de certificado comprueba tres cosas: que la cadena llega a un CA de confianza, que el nombre coincide (SAN, no CN) y que está dentro de vigencia y no revocado. Si cualquiera falla, el navegador avisa.

SNI viaja en claro en TLS 1.3 (salvo ECH): un observador ve qué nombre visitás aunque no vea el contenido. Por eso DoH y ECH importan.

ALPN negocia el protocolo (`h2` o `http/1.1`); si el servidor no anuncia `h2`, no hay HTTP/2 aunque soporte TLS.

HSTS se entrega con `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`. El preload list evita el primer request en claro, pero es irreversible: probalo en lab antes.

0-RTT reanuda sesión sin handshake completo, pero los datos pueden ser replayados: no es apto para operaciones no idempotentes.

HTTP/3 usa QUIC sobre UDP: los filters clásicos `tcp port 443` no lo ven. Muchos IDS aún tienen menos visibilidad ahí.

## 6. Configuración avanzada y rendimiento

Usá `openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365 -subj '/CN=lab.local' -addext 'subjectAltName=DNS:lab.local'` para certificados de prueba con SAN.

En Kali, `curl --resolve lab.local:443:10.10.10.20` prueba el certificado contra una IP del lab sin editar DNS.

Para medir HSTS, mirá `curl -I` dos veces: la primera puede venir de http://, la segunda ya debe ir a https:// por caché del navegador.

Configurá `SSLContext` con TLS 1.3_only en tu servidor de prueba y compará `testssl.sh` antes/después: verás cómo desaparecen los ciphers débiles.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `curl dice certificate verify failed` | cadena/SAN/fecha | revisar `openssl x509 -text` y reloj |
| `openssl s_client conecta pero curl falla` | SNI ausente | agregar `-servername` |
| `HTTP/2 no negocia` | ALPN no anunciado | revisar servidor |
| `cookie se pierde` | falta `Domain` o `Secure` en HTTP | inspeccionar `Set-Cookie` |
| `testssl muestra TLS 1.0` | configuración antigua | actualizar openssl/nginx. |

## 8. Seguridad, legal y alcance

Auditar TLS está dentro del alcance si el dominio es del cliente. No confundas "certificado autofirmado" con vulnerabilidad: en laboratorio es esperable. No guardes tokens de sesión reales decurl en el informe; redactalos.

---

## 9. Ejercicios

1. Explicá cada línea de un `curl -v` a HTTPS
2. Generá un certificado con SAN y validalo con `curl --cacert`
3. Provocá y explicá un error de cadena
4. Compará headers con y sin HSTS/CSP
5. Dibujá el handshake TLS 1.3 con sus mensajes.

---

## 10. Relaciones

[[HTTPS - TLS]] · [[Cadena de confianza]] · [[Security headers (CSP, HSTS)]] · [[Redes — TCP, UDP y sockets]] · [[Redes — DNS en detalle]] · [[SQLi detección y explotación]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
