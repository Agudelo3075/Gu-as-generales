---
titulo: "Redes — Ethernet, ARP y VLAN"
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
  - "[[ARP spoofing y MitM en laboratorio]]"
  - "[[Redes — modelo OSI y TCP-IP]]"
  - "[[Redes — captura con Wireshark y tcpdump]]"
  - "[[Redes — firewalls, IDS y segmentacion]]"
  - "[[Laboratorio de redes aislado]]"
  - "[[Captura y análisis de tráfico]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Redes — Ethernet, ARP y VLAN — Guía detallada 🧰

> Cómo se habla en la red local: tramas, MAC, switching, envenenamiento de ARP y segmentación con VLAN. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

La red local es un mundo de direcciones MAC y confianza ingenua. ARP pregunta "quién tiene esta IP" y cualquiera puede contestar. Entender eso explica el MitM, el DHCP rogue y por qué las VLAN y el port security existen.

En pentest, la capa 2 es donde se demuestra que un vecino puede convertirse en gateway. Es ruidosa y solo se toca en laboratorio o con RoE explícita.

## 2. Base teórica

**Ethernet:** trama con MAC destino, MAC origen, EtherType y payload (46-1500 bytes) + FCS. Half duplex histórico con colisiones (CSMA/CD) hoy sustituido por switching full duplex.

**Switch:** aprende MAC → puerto en una tabla; inunda broadcast/unknown unicast; evita colisiones por puerto.

**ARP:** broadcast `who has IP?` → respuesta `IP is at MAC`. Caché con TTL (`ip neigh`). Gratuitous ARP anuncia una asociación sin pregunta.

**ARP spoofing/poisoning:** enviar respuestas falsas para que la víctima asocie la IP del gateway con tu MAC. Con `ip_forward` activo, el tráfico pasa por vos.

**VLAN:** IEEE 802.1Q añade tag con VLAN ID (1-4094). Puertos access (una VLAN) y trunk (muchas). Native VLAN sin tag.

**Riesgos de capa 2:** VLAN hopping (double tagging / native VLAN abusada), ARP poisoning, DHCP spoofing, STP manipulation, CDP/LLDP leakage, MAC flooding (CAM table overflow).

**Defensas:** port security, DHCP snooping, Dynamic ARP Inspection (DAI), 802.1X, desactivar CDP en puertos de usuario, usar trunk con native VLAN dedicada.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `ip -br link` | interfaces y MAC |
| `ip neigh show` | caché ARP |
| `arp -a` | vista clásica |
| `sudo tcpdump -i eth0 arp -n` | ver ARP en vivo |
| `sudo arpspoof -i eth0 -t 10.10.10.20 10.10.10.1` | envenenar víctima (lab) |
| `sudo sysctl -w net.ipv4.ip_forward=1` | reenviar |
| `sudo ettercap -T -M arp:remote /10.10.10.20// /10.10.10.1//` | MitM en lab |
| `ip link add link eth0 name eth0.10 type vlan id 10` | subinterfaz VLAN |
| `ip -d link show eth0.10` | ver tag |
| `bridge vlan show` | VLAN en bridge |
| `ethtool eth0` | duplex y velocidad |
| `sudo tcpdump -i eth0 ether proto 0x8100` | filtrar tramas con VLAN |

## 4. Flujo práctico en Kali

1. En red Internal, mirá `ip neigh` antes y después de un ping
2. Capturá el intercambio ARP con `tcpdump -n arp`
3. Habilitá forwarding y hacé ARP spoofing entre víctima y gateway
4. Verificá que la tabla ARP cambió y que el tráfico pasa por Kali
5. Restaurá las tablas (`arp -d` o reinicio de VM)
6. Configurá una subinterfaz VLAN 10 y explicá por qué el host sin tag no la ve.

## 5. Profundidad: qué pasa por dentro

ARP no tiene autenticación: cualquier respuesta es aceptada y puede sobrescribir una entrada existente. Por eso un atacante con acceso a la misma red local puede convertirse en "gateway" sin tocar el router.

El switch aprende MAC por puerto; si inundás con miles de MAC falsas, la tabla CAM se llena y el switch empieza a inundar como un hub (MAC flooding). Es ruidoso ydetectable.

El doble tagging funciona cuando el puerto de acceso permite una VLAN que el trunk acepta: el atacante encapsula una trama con dos tags y, al quitar el externo, queda el interno que atraviesa. La defensa es no usar la VLAN de acceso como native del trunk.

DAI compara ARP con el binding DHCP snooping (IP-MAC-puerto). Si no coincide, descarta. Es la defensa directa contra ARP poisoning.

STP (Spanning Tree) evita bucles, pero un host puede enviar BPDU falsos para convertirse en root. PortFast/BPDU Guard lo frenan.

## 6. Configuración avanzada y rendimiento

En GNS3 o EVE-NG armá un trunk entre dos switches y dos VLAN con hosts separados: demostrá que el ping entre VLAN falla hasta que hay router-on-a-stick.

En Linux, `bridge vlan add vid 10 dev eth0 tagged` permite construir un switch virtual; útil para practicar sin hardware.

Desactivá CDP/LLDP en puertos de usuario: `(config-if)# no cdp enable` o `no lldp transmit`. Es información gratuita para un atacante.

Para medir detección, revisá los logs del switch después del spoofing: verás_MAC flapping o README de DAI.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `arp -a sigue igual tras spoof` | caché con TTL o filtro | reiniciá interfaz o esperá |
| `MitM corta Internet` | forwarding desactivado | `sysctl net.ipv4.ip_forward` |
| `no ve hosts en otra VLAN` | sin router entre VLAN | configurar subinterfaces |
| `tcpdump no muestra tag VLAN` | descapsulado por el host | capturar en el trunk o con `vlan` filter |
| `switch inunda todo` | CAM llena | reiniciar puerto y revisar port-security. |

## 8. Seguridad, legal y alcance

ARP spoofing afecta a terceros: redirige o corta su tráfico. Solo en laboratorio aislado o con autorización escrita y ventana definida. Restaurá la tabla ARP al terminar y borrá capturas que contengan credenciales.

---

## 9. Ejercicios

1. Documentá el flujo ARP completo con `tcpdump`
2. Hacé MitM en el lab y explicá qué vería la víctima
3. Configurá dos VLAN y probá el aislamiento
4. Explicá cómo DAI frenaría tu ataque
5. Investigá qué información revela LLDP en tu laboratorio.

---

## 10. Relaciones

[[ARP spoofing y MitM en laboratorio]] · [[Redes — modelo OSI y TCP-IP]] · [[Redes — captura con Wireshark y tcpdump]] · [[Redes — firewalls, IDS y segmentacion]] · [[Laboratorio de redes aislado]] · [[Captura y análisis de tráfico]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
