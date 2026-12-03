---
titulo: "Redes — TCP, UDP y sockets"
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
  - "[[Enumeración de puertos y servicios con Nmap]]"
  - "[[Redes — modelo OSI y TCP-IP]]"
  - "[[Redes — HTTP, TLS y certificados]]"
  - "[[Redes — firewalls, IDS y segmentacion]]"
  - "[[Redes — captura con Wireshark y tcpdump]]"
  - "[[Linux — redes y firewall nativo]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Redes — TCP, UDP y sockets — Guía detallada 🧰

> Handshake, estados, flags, ventanas, puertos y qué significa realmente un "puerto abierto". Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

TCP no es "confiable por magia": es un protocolo de estado con números de secuencia, confirmaciones y retransmisiones. UDP, en cambio, lanza el paquete y espera que llegue. Un pentester que entiende esto interpreta un `nmap` sin adivinar.

Cada conexión es un par de sockets (IP origen, puerto origen, IP destino, puerto destino). Ese cuádruple es la identidad real de la conversación.

Los estados del handshake explican por qué un SYN scan es sigiloso y por qué un RST significa "no hay servicio".

## 2. Base teórica

**TCP:** 3-way handshake SYN → SYN/ACK → ACK. Terminación FIN → ACK → FIN → ACK (o RST aborto). Flags: SYN, ACK, FIN, RST, PSH, URG, ECE, CWR. Números de secuencia y acknowledgment, ventana (flow control), checksum.

**Estados:** LISTEN, SYN-SENT, SYN-RECV, ESTABLISHED, FIN-WAIT-1/2, CLOSE-WAIT, LAST-ACK, TIME-WAIT, CLOSED.

**Control de congestión:** slow start, congestion avoidance, fast retransmit/recovery (Reno/CUBIC/BBR).

**UDP:** sin handshake, sin garantía de entrega, checksum opcional en IPv4. Ideal para DNS, DHCP,NTP, QUIC, streaming.

**Puertos:** well-known 0-1023, registrados 1024-49151, efímeros 49152-65535 (Linux usa

32768-60999, ver `/proc/sys/net/ipv4/ip_local_port_range`).

**Sockets:** `socket()`, `bind()`, `listen()`, `accept()`, `connect()`, `send()`, `recv()`. En Linux, todo socket es un file descriptor.

**Nmap y estados:** open (SYN/ACK), closed (RST), filtered (ICMP unreachable o sin respuesta), open|filtered (UDP sin respuesta).

**QUIC:** UDP + TLS 1.3 + multiplexación (HTTP/3).

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `ss -tulpn` | sockets en escucha y proceso |
| `ss -tan state established` | conexiones activas |
| `ss -o state time-wait` | TIME_WAIT |
| `nc -lvnp 4444` | escucha TCP en lab |
| `nc -uvz host 53` | prueba UDP |
| `socat TCP-LISTEN:8080,fork TCP:10.10.10.20:80` | redirección |
| `sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0'` | SYN en vivo |
| `sudo tcpdump -i eth0 udp port 53` | DNS/UDP |
| `hping3 -S -p 80 host` | SYN artesanal en lab |
| `nmap -sS -p 1-100 host` | SYN scan |
| `nmap -sU -p 53,111,161 host` | UDP scan |
| `cat /proc/sys/net/ipv4/ip_local_port_range` | rango efímero |
| `lsof -iTCP -sTCP:LISTEN` | dueño del puerto |

## 4. Flujo práctico en Kali

1. Levantá `nc -lvnp 4444` en una VM y conectate desde Kali
2. Capturá el handshake y marcá SYN, SYN/ACK, ACK y sus seq/ack
3. Cerrá con Ctrl+C y observá FIN/RST
4. Hacé `nmap -sS` y `-sT` contra el mismo puerto y compará resultados y ruido
5. Probá `nmap -sU` contra un host del lab y explicá `open|filtered`
6. Usá `ss` para encontrar el proceso dueño de cada conexión.

## 5. Profundidad: qué pasa por dentro

En un SYN scan (half-open), el escáner envía SYN; si recibe SYN/ACK, sabe que está abierto y manda RST antes de completar la conexión. Por eso muchos servidores no registran una conexión completa. `-sT` completa el handshake y es más ruidoso pero funciona sin root.

Un RST llega cuando nadie escucha: el kernel del host destino responde "no hay socket". Un `filtered` es distinto: alguien (firewall) descartó o respondió unreachable. Confundirlos lleva a conclusiones erróneas.

TIME_WAIT existe para que los segmentos rezagados no se confundan con una nueva conexión con el mismo cuádruple. En servidores con muchas conexiones cortas, acumula puertos: es un problema real de escala.

TCP tiene Nagle (agrupa pequeños writes) y delayed ACK; por eso una aplicación interactiva puede "pegarse" 40 ms. `TCP_NODELAY` lo desactiva.

UDP no "falla" silenciosamente por diseño: si necesitás confiabilidad, la aplicación la implementa (DNS reintenta, QUIC tiene retransmisión propia).

La ventana TCP limita cuántos bytes se pueden enviar sin ACK; con window scaling (RFC 7323) se superan los 65 KB clásicos en enlaces rápidos.

## 6. Configuración avanzada y rendimiento

`sysctl -w net.ipv4.tcp_congestion_control=bbr` cambia el algoritmo en Kali (si el kernel lo soporta): útil para comparar rendimiento en red con pérdida.

Usá `tc netem loss 2% delay 40ms` y compará `curl` con TCP vs QUIC para ver la diferencia de recuperación.

En script, `ss -H -tan` + `awk` permite contar estados por servicio: detectá muchos SYN-RECV (posible SYN flood).

Ajustá `ip_local_port_range` si vas a hacer muchas conexiones de prueba; si no, te quedás sin puertos efímeros.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `nc: connection refused` | RST, nadie escucha | revisar `ss -tulpn` |
| `nmap dice filtered` | firewall descarta | probar `-sA`/`-sF` |
| `UDP siempre open|filtered` | sin respuesta | usar `--version` o sondas de servicio |
| `TIME_WAIT acumulado` | conexiones cortas masivas | ajustar rango efímero y reused sockets |
| `curl lento 40ms` | Nagle/delayed ACK | revisar aplicación, no red. |

## 8. Seguridad, legal y alcance

Los escaneos SYN y UDPgeneran tráfico y dejan rastro en firewalls e IDS. Respetá ritmo y ventana. No hagás SYN flood "para probar": es un DoS aunque sea tu laboratorio si afecta servicios compartidos.

---

## 9. Ejercicios

1. Dibujá el handshake con seq/ack reales de tu captura
2. Compará `-sS`, `-sT` y `-sF` en el lab
3. Explicá closed vs filtered con evidencia
4. Encontrá el PID detrás de un puerto con `ss` y `lsof`
5. Provocá TIME_WAIT y explicá por qué aparece.

---

## 10. Relaciones

[[Enumeración de puertos y servicios con Nmap]] · [[Redes — modelo OSI y TCP-IP]] · [[Redes — HTTP, TLS y certificados]] · [[Redes — firewalls, IDS y segmentacion]] · [[Redes — captura con Wireshark y tcpdump]] · [[Linux — redes y firewall nativo]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
