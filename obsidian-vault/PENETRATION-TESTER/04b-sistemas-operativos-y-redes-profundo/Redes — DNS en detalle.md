---
titulo: "Redes — DNS en detalle"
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
  - "[[Windows — usuarios, grupos y Active Directory]]"
  - "[[Redes — IP, subredes y CIDR]]"
  - "[[Redes — HTTP, TLS y certificados]]"
  - "[[OSINT y reconocimiento pasivo]]"
  - "[[Enumeración de puertos y servicios con Nmap]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Redes — DNS en detalle — Guía detallada 🧰

> Resolución de nombres por dentro: recursión, registros, TTL, DNSSEC, DoH y abusos clásicos. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

DNS es la agenda de Internet y también un canal de datos. Si no entendés cómo resuelve, no sabés por qué `curl` tarda, por qué un subdominio "existe" o por qué un atacante puede filtrar información con consultas.

Para pentest es superficie: zonas mal configuradas, zone transfers abiertos, subdominios olvidados, DNS tunneling y envenenamiento de caché.

Un nombre no es una IP: es una cadena de delegaciones con TTL y confianza delegada.

## 2. Base teórica

**Jerarquía:** root (`.`) → TLD (`.com`, `.ar`) → autoridad (`ejemplo.com`) → host.

**Resolvedor vs servidor autoritativo:** el resolvedor hace las preguntas por vos (recursión); el autoritativo solo responde por su zona (iteración). `dig +trace` muestra la cadena.

**Tipos de registro:** A (IPv4), AAAA (IPv6), CNAME (alias), MX (correo), NS (servidores de zona), SOA (inicio de autoridad, serial/refresh/expire), TXT (texto: SPF, DKIM, verificación), PTR (reverse, en `in-addr.arpa`), CAA (emisor de certificados permitido), SRV (servicios, crítico en AD `_ldap._tcp`).

**TTL:** tiempo de cacheo; afecta cambios y explotación.

**Puertos:** UDP/53 para consultas (TCP/53 para respuestas grandes, zona y DNSSEC).

**DNSSEC:** firma las respuestas con cadena de confianza desde root; valida integridad, no confidencialidad.

**DoH/DoT:** HTTPS (443) / TLS (853) para cifrar consultas.

**Ataques:** AXFR abierto (zone transfer), DNS cache poisoning, amplification DDoS, tunneling (exfiltrar datos en subdominios TXT), fast-flux, shadowing de subdominios, NXDOMAIN hijacking.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `dig dominio A` | consulta simple |
| `dig dominio ANY +noall +answer` | todos los registros |
| `dig +trace dominio` | cadena desde root |
| `dig @ns1.dominio dominio AXFR` | intentar zone transfer (autorizado) |
| `dig -x IP` | reverse PTR |
| `dig dominio TXT` | SPF/DKIM/tokens |
| `dig +dnssec dominio` | validar DNSSEC |
| `dig +short CNAME dominio` | alias |
| `host -t MX dominio` | correo |
| `nslookup -type=SRV _ldap._tcp.dominio` | DCs de AD |
| `resolvectl status` | resolvedor del sistema |
| `cat /etc/resolv.conf` | configuración local |
| `dnsrecon -d dominio -t axfr` | enumeración (lab) |
| `fierce -dns dominio` | descubrimiento de subdominios |

## 4. Flujo práctico en Kali

1. En tu lab, levantá un `dnsmasq` con una zona `lab.local`
2. Consultá con `dig @<IP> www.lab.local` y mirá la sección ANSWER/AUTHORITY/ADDITIONAL
3. Hacé `dig +trace` contra un dominio real y dibujá la delegación
4. Configurá un registro TXT con un token falso y explicá cuánto tarda en cachearse con TTL=300
5. Intentá AXFR contra tu propio servidor y luego bloquealo
6. Capturá una consulta con `tcpdump port 53` y leé el ID de transacción.

## 5. Profundidad: qué pasa por dentro

Cada consulta lleva un ID de 16 bits. El envenenamiento clásico consistía en adivinarlo y responder antes que el servidor legítimo; DNSSEC y la aleatorización de puertos lo frenaron.

La respuesta de una consulta `ANY` puede ser grande: por eso DNS tiene TCP. Un resolvedor mal configurado que responde amplificado es arma para DDoS; por eso se restringe el acceso recursivo.

CNAME encadena nombres: si `www` es CNAME de `web`, hay que resolver `web`. Un CNAME no puede convivir con otros registros en el mismo nombre.

En Active Directory, DNS no es opcional: los DCs se encuentran por SRV. Sin `_ldap._tcp.dc._msdcs`, el dominio "no existe" para los clientes.

DoH cambia el panorama: el tráfico parece HTTPS normal y sale por 443. Un IDS que solo mira el puerto 53 se queda ciego.

El TLS certificate incluye SANs con los nombres: enumerar SANs de certificados es una forma de descubrir subdominios sin tocar DNS.

## 6. Configuración avanzada y rendimiento

Usá `dig +time=2 +tries=1` para scripts y no esperar timeout en hosts muertos.

Configurá `resolvectl dns eth0 <IP>` en Kali para apuntar al DNS del laboratorio y no mezclar con el de tu ISP.

Para DNS tunneling, mirá volumen de consultas TXT y longitud de etiquetas: `tcpdump -n -s 0 port 53 -w dns.pcap` y analizá con `tshark -r dns.pcap -Y dns.qry.name.len > 30`.

En reportes, listá subdominios con su IP y TTL; el TTL bajo suele indicar infraestructura elástica o preparada para cambiar rápido.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `dig falla pero ping por IP funciona` | DNS caído o resolv.conf mal | `resolvectl status` |
| `AXFR funciona en producción` | servidor mal configurado | restringir `allow-transfer` |
| `respuesta NXDOMAIN rara` | wildcard o hijacking | comparar con servidor público |
| `DNS lento` | recursión lejana o TTL expirado | `dig +stats` |
| `DoH evita filtro` | puerto 443 | inspeccionar SNI/certificado, no solo puerto. |

## 8. Seguridad, legal y alcance

La enumeración de DNS debe ceñirse al dominio autorizado. Un AXFR contra un servidor de terceros sin permiso es acceso no autorizado. No guardes tokens reales que aparezcan en TXT; documentá la exposición.

---

## 9. Ejercicios

1. Explicá la diferencia entre consulta recursiva e iterativa con `dig +trace`
2. Encontrá todos los registros de tu dominio de prueba y dibujá la zona
3. Habilitá y luego bloqueá AXFR
4. Capturá una consulta UDP/53 y una respuesta TCP/53
5. Explicá cómo DNSSEC cambia la confianza y qué no protege.

---

## 10. Relaciones

[[Windows — usuarios, grupos y Active Directory]] · [[Redes — IP, subredes y CIDR]] · [[Redes — HTTP, TLS y certificados]] · [[OSINT y reconocimiento pasivo]] · [[Enumeración de puertos y servicios con Nmap]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
