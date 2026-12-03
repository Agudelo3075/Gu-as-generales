---
titulo: "Redes — captura con Wireshark y tcpdump"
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
  - "[[Captura y análisis de tráfico]]"
  - "[[ARP spoofing y MitM en laboratorio]]"
  - "[[Redes — modelo OSI y TCP-IP]]"
  - "[[Redes — TCP, UDP y sockets]]"
  - "[[Redes — HTTP, TLS y certificados]]"
  - "[[Trazabilidad - Tracing]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Redes — captura con Wireshark y tcpdump — Guía detallada 🧰

> Promiscuous mode, filtros BPF, display filters, follow stream, retransmisiones y descifrado TLS en el laboratorio. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Capturar no es "mirar paquetes": es construir evidencia. Sin filtros, te ahogás; con filtros mal elegidos, perdés justo lo que importaba. Aprendé a capturar poco, guardar bien y analizar con una pregunta concreta.

tcpdump te da el dato crudo en la terminal; Wireshark te da contexto visual. Un pentester usa ambos: tcpdump en el host remoto o en script, Wireshark en el análisis profundo.

Toda captura es sensible: contiene credenciales, tokens y metadatos. Cifrá y borra cuando corresponda.

## 2. Base teórica

**Promiscuous mode:** la NIC acepta tramas no dirigidas a su MAC. En switched networks solo ves tu tráfico + broadcast, salvo que estés en un puerto SPAN/TAP o hagas MitM en lab.

**Capture filters (BPF):** se aplican al capturar: `host`, `net`, `port`, `src`, `dst`, `tcp`, `udp`, `icmp`, `arp`, `vlan`, `greater N`.

**Display filters (Wireshark):** se aplican después: `ip.addr ==`, `tcp.flags.syn == 1`, `http.request`, `dns.qry.name contains`, `tls.handshake.type == 1`.

**Opciones de tcpdump:** `-i`, `-c`, `-n` (sin DNS), `-nn`, `-s 0` (snaplen completo), `-w archivo.pcap`, `-r archivo.pcap`, `-A`/`-X` (ASCII/hex), `-C` + `-W` (rotación).

**Wireshark:** columnas `No. Time Source Destination Protocol Length Info`, Follow TCP/UDP Stream, Statistics → Protocol Hierarchy / Conversations / I/O Graph, Expert Info.

**Color rules:** rojo = error/RST, amarillo = retransmisión, azul = ICMP.

**Descifrado TLS:** con `SSLKEYLOGFILE` del navegador y Wireshark → Preferences → Protocols → TLS → (Pre)-Master-Secret log.

**Formatos:** pcap, pcapng (con metadata e interfaces múltiples).

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `sudo tcpdump -i eth0 -c 20 -n` | captura rápida |
| `sudo tcpdump -i any host 10.10.10.20 -w lab.pcap` | guardar por host |
| `sudo tcpdump -i eth0 'tcp port 80 or tcp port 443' -A` | HTTP en ASCII |
| `sudo tcpdump -i eth0 arp -n` | solo ARP |
| `sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'` | SYN puros |
| `tcpdump -r lab.pcap -nn` | releer |
| `tcpdump -r lab.pcap -w corto.pcap 'host 10.10.10.20'` | filtrar sobre captura |
| `tshark -r lab.pcap -Y http.request -T fields -e http.host -e http.request.uri` | extraer URLs |
| `tshark -r lab.pcap -q -z conv,tcp` | conversaciones |
| `capinfos lab.pcap` | metadata |
| `editcap -c 1000 lab.pcap parte.pcap` | dividir |
| `wireshark lab.pcap &` | abrir GUI |

## 4. Flujo práctico en Kali

1. Capturá 20 paquetes con `tcpdump -c 20 -w` mientras hacés `ping` y `curl`
2. Abrí en Wireshark y aplicá `icmp` y `tcp` como display filters
3. Usá Follow TCP Stream sobre el `curl`
4. Identificá una retransmisión en Expert Info (si la hay)
5. Filtrá con BPF `port 443` y compará con el display filter `tls`
6. Configurá `SSLKEYLOGFILE` en Firefox/Chrome y describí un request desencriptado.

## 5. Profundidad: qué pasa por dentro

La diferencia entre capture filter y display filter es clave: BPF descarta antes de guardar (no podés recuperar lo no capturado); display filtra la vista. Por eso conviene capturar amplio pero acotado por host y tiempo, y afinar después.

`-n` evita que tcpdump haga DNS inverso y genere tráfico extra: en evidencia, querés ver las IPs reales, no nombres que pueden cambiar.

El snaplen por defecto (96 bytes en muchas versiones) corta payloads: usá `-s 0` si vas a analizar aplicación.

Los timestamps de pcap son relativos al reloj del capturador: si no está sincronizado, no podés correlacionar con logs del cliente. Anotá UTC.

En modo switched no ves el tráfico entre otras dos VMs: necesitás SPAN en el virtual switch, un hub/tap, o ARP spoofing en laboratorio.

Wireshark marca retransmisión cuando ve el mismo seq number otra vez; puede ser pérdida real, reordering o captura duplicada. No asumas ataque.

## 6. Configuración avanzada y rendimiento

Usá rotación `tcpdump -C 100 -W 5 -w sesion.pcap` para capturas largas sin llenar disco.

En host remoto, `ssh kali@host 'sudo tcpdump -i eth0 -w - host X' > local.pcap` trae la captura sin escribir en el cliente.

`tshark -T json` y `jq` permiten automatizar reportes: extraer hosts, SNI y User-Agents.

Para descifrar TLS conkeylog, el navegador debe iniciarse con `SSLKEYLOGFILE=/tmp/keys.log firefox`; después cargalo en Wireshark. Solo en tu laboratorio o con consentimiento.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `tcpdump no ve tráfico de otras VMs` | switched/SPAN ausente | capturar en modo Internal desde el host o hacer MitM en lab |
| `pcap sin payload` | snaplen corto | `-s 0` |
| `Wireshark no descifra TLS` | keylog incompleto o TLS 1.3 sin soporte | verificar archivo y versión |
| `tshark devuelve vacío` | display filter mal escrito | probar sin `-Y` |
| `timestamps raros` | reloj desincronizado | `timedatectl`. |

## 8. Seguridad, legal y alcance

Una captura puede contener contraseñas en claro, tokens de sesión y datos personales. Cifrá el archivo, limitá quién lo ve y borrarlo al cerrar el proyecto. Capturar en una red ajena sin autorización es intervención de comunicaciones privadas.

---

## 9. Ejercicios

1. Capturá un `curl` y reconstruí el request con Follow Stream
2. Escribí 5 BPF filters y 5 display filters para escenarios distintos
3. Encontrá un RST y un SYN retransmitido
4. Generá un pcapng con dos interfaces y explicá la diferencia con pcap
5. Descifrá un request TLS con keylog en tu laboratorio.

---

## 10. Relaciones

[[Captura y análisis de tráfico]] · [[ARP spoofing y MitM en laboratorio]] · [[Redes — modelo OSI y TCP-IP]] · [[Redes — TCP, UDP y sockets]] · [[Redes — HTTP, TLS y certificados]] · [[Trazabilidad - Tracing]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
