---
titulo: "Redes — modelo OSI y TCP-IP"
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
  - "[[Redes — Ethernet, ARP y VLAN]]"
  - "[[Redes — IP, subredes y CIDR]]"
  - "[[Redes — TCP, UDP y sockets]]"
  - "[[Redes — captura con Wireshark y tcpdump]]"
  - "[[Captura y análisis de tráfico]]"
  - "[[Redes — enrutamiento, NAT e ICMP]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Redes — modelo OSI y TCP-IP — Guía detallada 🧰

> Las capas como contrato: encapsulación, PDU, direcciones, puertos y cómo se arma un paquete de principio a fin. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Memorizar las 7 capas no sirve si no sabés qué problema resuelve cada una. Pensalas como contratos entre vecinos: la capa de abajo le promete algo a la de arriba y la de arriba no necesita saber cómo lo hace.

Cuando un pentest falla, casi siempre es un problema de capa mal identificada: DNS (capa 7) no resuelve, ARP (capa 2) no contesta, ruta (capa 3) inexistente o puerto (capa 4) filtrado. Saber dónde mirar evita perder horas.

TCP/IP es el modelo real de Internet; OSI es el mapa conceptual que usamos para hablar. No los opongas: usá OSI para razonar y TCP/IP para nombrar protocolos.

## 2. Base teórica

**OSI (7 capas):** 1 Física (bits, voltaje, radio), 2 Enlace (MAC, Ethernet, ARP, VLAN, switches), 3 Red (IP, ICMP, routers), 4 Transporte (TCP, UDP, puertos), 5 Sesión (conexiones, TLS session), 6 Presentación (codificación, cifrado, compresión), 7 Aplicación (HTTP, DNS, SMTP, SSH).

**TCP/IP (4 capas):** Enlace/Acceso a red, Internet (IP), Transporte (TCP/UDP), Aplicación (todo lo demás).

**Encapsulación:** datos → segmento (TCP) / datagrama (UDP) → paquete (IP) → trama (Ethernet) → bits. Cada capa agrega una cabecera; al llegar, se desencapsula en orden inverso.

**Direcciones:** MAC identifica interfaz en la red local; IP identifica host en una red internetwork; puerto identifica proceso dentro del host.

**PDU:** bits, frame, packet, segment/datagram, message/data.

**MTU:** Ethernet 1500 bytes; si un paquete excede, IP fragmenta (o DF + ICMP Frag Needed en IPv6/path MTU discovery).

**Protocolos por capa (los que más ves):** ARP (2/3), IP e ICMP (3), TCP y UDP (4), DNS/DHCP/HTTP/TLS/SSH (7).

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `ip -br a` | capa 2/3: interfaces y MAC/IP |
| `ip neigh` | tabla ARP (capa 2) |
| `ip route` | tabla de rutas (capa 3) |
| `ping -c 3 host` | ICMP, prueba de capa 3 |
| `traceroute host` | TTL por salto |
| `ss -tulpn` | capa 4: puertos y procesos |
| `curl -v https://host` | capa 7 con detalle de TLS |
| `dig dominio` | DNS |
| `tcpdump -i eth0 -c 10` | ver encapsulación real |
| `ethtool eth0` | capa 1/2: velocidad, duplex, MAC |
| `ipcalc 10.10.10.0/24` | cálculo de red |
| `nmap -sS -p 22,80 host` | comprobar capa 4 expuesta |

## 4. Flujo práctico en Kali

1. En tu lab, hacé `ping` de una VM a otra
2. Capturá con `tcpdump -i eth0 -c 4` y abrí la trama: Ethernet → IP → ICMP
3. Anotá MAC origen/destino, IP origen/destino y TTL
4. Hacé `curl -v` a un servicio local y marcá dónde aparece TCP y dónde HTTP
5. Dibujá en papel el mismo viaje con las 7 capas
6. Rompé una capa a propósito (borrá ruta, bajá interfaz, cerrá puerto) y verificá qué comando falla primero.

## 5. Profundidad: qué pasa por dentro

El TTL no es solo contador: cada router lo resta de 1 y, al llegar a 0, devuelve ICMP Time Exceeded. Eso es lo que usa `traceroute`.

En la cabecera IP está el protocolo (6=TCP, 17=UDP, 1=ICMP); en Ethernet, el EtherType (0x0800=IPv4, 0x86DD=IPv6, 0x8100=VLAN). Saber esos números te permite filtrar capturas con precisión.

La capa 2 no conoce IPs: un switch reenvía por MAC. Por eso ARP existe: para traducir IP → MAC dentro de la red local. Si ARP falla, el ping ni siquiera sale.

La capa 5 y 6 son difusas en TCP/IP moderno: TLS suele ubicarse entre transporte y aplicación. Lo importante es que cifrado, compresión y serialización ocurren antes de que la aplicación vea los datos.

Los firewalls pueden actuar en varias capas: `nftables` filtra IP/puerto (3/4), un WAF filtra HTTP (7), un IDS inspecciona payloads. Un mismo ataque se ve distinto según dónde mires.

## 6. Configuración avanzada y rendimiento

Ajustá MTU con `sudo ip link set eth0 mtu 1400` cuando haya túneles (VPN, GRE, VXLAN): la sobrecarga reduce el MTU efectivo y sin eso aparecen páginas que cargan a medias.

En túneles, recordá que cada capa nueva añade cabeceras: IPv4 dentro de IPv4 inside Ethernet. Eso explica la fragmentación y la lentitud.

Usá `tc qdisc add dev eth0 root netem delay 50ms loss 1%` para simular red mala y ver cómo responde TCP; es un buen ejercicio de laboratorio para entender retransmisiones.

En hosts con varias interfaces, `ip route get <IP>` dice qué interfaz y qué gateway se usan: es la forma correcta de comprobar la capa 3 antes de culpar al firewall.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `ping falla pero curl funciona` | ICMP bloqueado | no es caída de red, probá `curl -v` o `nc -vz` |
| `ARP no resuelve` | distinta red o interfaz apagada | `ip neigh`, `ip link` |
| `puerto abierto pero aplicación no responde` | service en otro puerto o IPv6 | `ss -tulpn46` |
| `página a medias` | MTU/fragmentación | `ping -M do -s 1472 host` |
| `tcpdump no ve nada` | interfaz equivocada o promiscuo desactivado | `tcpdump -i any` y `ip -br a`. |

## 8. Seguridad, legal y alcance

Enumerar capas es Observación autorizada: escuchar tu propio laboratorio está bien. Capturar tráfico de una red compartida sin permiso expone credenciales de terceros. Documentá qué capa verificaste y con qué evidencia; no asumas que "no responde" significa "no existe".

---

## 9. Ejercicios

1. Capturá un `ping` y etiquetá cada cabecera con su capa
2. Explicá qué cambia entre `curl http://` y `curl https://`
3. Usá `ip route get` para predecir la interfaz de salida y comprobá con `tcpdump`
4. Provocá un ICMP Time Exceeded con `traceroute`
5. Reducí el MTU a 1200 y explicá el efecto en TCP.

---

## 10. Relaciones

[[Redes — Ethernet, ARP y VLAN]] · [[Redes — IP, subredes y CIDR]] · [[Redes — TCP, UDP y sockets]] · [[Redes — captura con Wireshark y tcpdump]] · [[Captura y análisis de tráfico]] · [[Redes — enrutamiento, NAT e ICMP]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
