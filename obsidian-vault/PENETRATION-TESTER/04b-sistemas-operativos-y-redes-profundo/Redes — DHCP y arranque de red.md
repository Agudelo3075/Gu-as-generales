---
titulo: "Redes — DHCP y arranque de red"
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
  - "[[Laboratorio de redes aislado]]"
  - "[[Redes — Ethernet, ARP y VLAN]]"
  - "[[Redes — DNS en detalle]]"
  - "[[Redes — modelo OSI y TCP-IP]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Redes — DHCP y arranque de red — Guía detallada 🧰

> DORA, opciones, leases, relay y por qué un servidor DHCP falso es tan peligroso. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Cuando una máquina arranca, no sabe su IP, la máscara, el gateway ni el DNS. DHCP se los entrega. Esa simplicidad esconde un problema de confianza: el primero que responda gana.

En laboratorio, levantar tu propio DHCP es la forma más rápida de dar red a las víctimas. En cliente, un DHCP rogue redirige todo el tráfico por el atacante.

DORA no es un acrónimo para memorizar: es el diálogo exacto que podés ver con `tcpdump`.

## 2. Base teórica

**DORA:** Discover (cliente→broadcast 255.255.255.255:67), Offer (servidor→68), Request (cliente→broadcast, acepta una oferta), ACK (servidor→configuración final).

**Puertos:** UDP 67 servidor, UDP 68 cliente. Relación con BOOTP.

**Opciones clave:** 1 máscara, 3 router/gateway, 6 DNS, 51 lease time, 54 servidor DHCP, 82 relay agent info, 43 vendor-specific (PXE, VoIP), 66/67 TFTP boot.

**Estados de lease:** INIT, SELECTING, REQUESTING, BOUND, RENEWING (T1 = 50% lease), REBINDING (T2 = 87,5%).

**Scope y pool:** rango asignable, exclusiones, reservas por MAC, lease time.

**Relay:** un agente en otra red reenvía el broadcast con `giaddr` y opción 82; permite un DHCP central.

**Riesgos:** DHCP starvation (agotar el pool con MAC falsas), rogue DHCP (falso gateway/DNS), IP conflict, respuesta más rápida que la legítima.

**Defensas:** DHCP snooping en switches (solo puertos de confianza pueden ofrecer), port security, 802.1X, DAI.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `sudo tcpdump -i eth0 -n 'port 67 or port 68'` | ver DORA |
| `dhclient -v eth0` | renovar manualmente |
| `dhclient -r eth0` | liberar lease |
| `cat /var/lib/dhcp/dhclient.leases` | leases guardados |
| `ip -4 addr show eth0` | IP asignada |
| `ip route` | gateway entregado |
| `resolvectl status` | DNS entregado |
| `sudo dnsmasq -d --interface=eth1 --dhcp-range=10.10.10.50,10.10.10.150,12h` | DHCP simple en lab |
| `grep -v '^#' /etc/dhcp/dhcpd.conf` | configuración ISC |
| `dhcpdump -i eth0` | decodificarDHCP |
| `sudo yersinia dhcp -attack 1` | starvation en lab (si disponible) |

## 4. Flujo práctico en Kali

1. Levantá `dnsmasq` en una VM aislada con rango `10.10.10.50-150`
2. Conectá una VM cliente y capturá DORA con `tcpdump`
3. Identificá las opciones 1, 3, 6 y 51 en el OFFER
4. Renová con `dhclient -v` y observá REQUEST/ACK (ya no hay DISCOVER)
5. Configurá una reserva por MAC y verificá que siempre recibe la misma IP
6. Apagá el DHCP legítimo y levantá uno falso para demostrar el cambio de gateway (solo en lab).

## 5. Profundidad: qué pasa por dentro

El Discover es broadcast porque el cliente todavía no tiene IP: usa 0.0.0.0 como origen y 255.255.255.255 como destino. El servidor responde con un Offer que incluye la IP propuesta y las opciones.

Si hay varios servidores, el cliente elige una oferta (normalmente la primera) y emite un Request con el `server identifier` (opción 54). Los demás liberan su oferta.

Un atacante con DHCP rogue no necesita ser más "legítimo": solo más rápido. Puede entregar un gateway malicioso y un DNS controlado, logrando MitM sin tocar ARP. Por eso DHCP snooping es más efectivo que intentar filtrar por MAC.

La opción 43 es la que usan PXE e instalaciones automáticas: un atacante puede redirigir un arranque de red a su propio servidor de arranque.

El lease time bajo (ej. 300 s) genera más tráfico y más oportunidad de renovación maliciosa; en redes grandes es una decisión de diseño.

En contenedores, Docker tiene su propio DHCP/DNS interno: no asumas que el `/etc/resolv.conf` del host aplica al pod.

## 6. Configuración avanzada y rendimiento

En GNS3, poné el DHCP en un router VyOS con `set service dhcp-server shared-network-name LAN subnet ...`.

Para Starvation, herramientas como `yersinia` generan miles de Discover con MAC aleatorias: en laboratorio, mirá cómo se agota el pool y cómo reacciona el servidor.

Combiná DHCP snooping + DAI: el binding IP-MAC generado por DHCP es lo que permite validar ARP después.

En Kali, desactivá NetworkManager en la interfaz del lab (`nmcli dev set eth1 managed no`) si `dhclient` pelea con él por la configuración.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `cliente no recibe IP` | DHCP apagado o VLAN distinta | `tcpdump port 67` en el segmento |
| `IP incorrecta` | reserva o pool agotado | revisá `dhcpd.leases` |
| `gateway no responde` | opción 3 mal entregada | `ip route` y OFFER |
| `dhclient y NetworkManager se pelean` | dos gestores | `nmcli dev set ... managed no` |
| `DHCP rogue gana siempre` | respuesta más rápida | activar DHCP snooping en el switch. |

## 8. Seguridad, legal y alcance

Un DHCP falso afecta a todos los hosts del broadcast domain, no solo al objetivo. Requiere RoE explícita y laboratorio aislado. Restaurá el servidor legítimo y purga leases al terminar.

---

## 9. Ejercicios

1. Capturá y anotá los cuatro mensajes DORA
2. Identificá opciones 1, 3, 6, 51 en una respuesta
3. Configurá reserva por MAC y comprobá
4. Explicá por qué DHCP rogue es peor que ARP spoofing en algunos escenarios
5. Investigá cómo DHCP snooping + DAI frenarían ambos.

---

## 10. Relaciones

[[Laboratorio de redes aislado]] · [[Redes — Ethernet, ARP y VLAN]] · [[Redes — DNS en detalle]] · [[Redes — modelo OSI y TCP-IP]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
