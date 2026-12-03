---
titulo: "Redes — firewalls, IDS y segmentacion"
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
  - "[[Redes — firewalls, IDS y segmentacion]]"
  - "[[Redes — enrutamiento, NAT e ICMP]]"
  - "[[Linux — redes y firewall nativo]]"
  - "[[Security Groups]]"
  - "[[NACL]]"
  - "[[Kubernetes RBAC y escape]]"
  - "[[WAF]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Redes — firewalls, IDS y segmentacion — Guía detallada 🧰

> nftables stateful, zonas, DMZ, microsegmentación, IDS/IPS con Suricata y cómo medir detección. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Un firewall decide qué pasa; un IDS decide qué avisar; un IPS además bloquea. Un pentest serio no solo pregunta "¿puedo entrar?" sino "¿quién lo vio?". Sin esa respuesta, el informe está a medias.

La segmentación limita el daño: si el atacante entra en la DMZ, no debería llegar a la base de datos ni al dominio.

Las reglas son código: se versionan, se respaldan y se prueban. Un `flush` sin backup puede tirar la red.

## 2. Base teórica

**Firewall packet-filter:** reglas por IP, puerto, protocolo e interfaz. Stateful usa conntrack (`established,related`) vs stateless.

**nftables:** tablas (`filter`, `nat`, `route`) con familia `inet` (IPv4+IPv6); cadenas con hooks `prerouting`, `input`, `forward`, `output`, `postrouting`; prioridades y política `accept`/`drop`; `ct state`.

**iptables legado:** -A/-I, -j ACCEPT/DROP/REJECT/LOG, tablas filter/nat/mangle.

**Zonas y segmentación:** LAN, DMZ, WAN, redes de gestión; reglas entre zonas; microsegmentación en cloud (Security Groups) y Kubernetes (NetworkPolicy).

**IDS vs IPS:** IDS en modo detector (SPAN/TAP) avisa; IPS en línea bloquea. Falsos positivos vs falsos negativos.

**Motores:** Snort (reglas), Suricata (multi-hilo, EVE JSON), Zeek (logs semánticos: conn.log, dns.log, http.log), YARA para archivos.

**Señales útiles:** muchos SYN a puertos distintos (scan), 4624 tipo 3 + 7045 (lateral), DNS con etiquetas largas (tunneling), User-Agent raro, geografía imposible.

**Limitaciones:** tráfico cifrado reduce inspección; ECH/DoH y HTTP/3 complican el filter por puerto.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `sudo nft list ruleset` | estado actual |
| `sudo nft list ruleset > firewall-backup.nft` | backup |
| `sudo nft add rule inet filter input ct state established,related accept` | permitir respuestas |
| `sudo nft add rule inet filter input tcp dport 22 accept` | SSH |
| `sudo nft add rule inet filter input drop` | política restrictiva |
| `sudo nft delete rule inet filter input handle 5` | borrar por handle |
| `sudo nft monitor` | cambios en vivo |
| `sudo iptables -L -n -v` | legado |
| `sudo suricata -c /etc/suricata/suricata.yaml -i eth0` | IDS en lab |
| `tail -f /var/log/suricata/fast.log` | alertas |
| `jq -r '.alert.signature' /var/log/suricata/eve.json \| sort \| uniq -c` | resumen |
| `zeek -i eth0 local` | logs Zeek |
| `nmap -sA -p 80 host` | ACK probe (filtrado vs no) |
| `nmap -sF -p 80 host` | FIN probe |

## 4. Flujo práctico en Kali

1. Guardá backup del ruleset
2. Escribí reglas nft que permitan SSH y HTTP y bloqueen todo lo demás en `input`
3. Verificá con `nmap` que el puerto 22 responde y el 9999 no
4. Instalá Suricata en el lab con reglas básicas y generá un scan
5. Revisá `fast.log` y `eve.json` y explicá qué alerta saltó
6. Restaurá el ruleset con `nft -f firewall-backup.nft`.

## 5. Profundidad: qué pasa por dentro

El error clásico: poner `drop` al final sin `ct state established,related accept`. Entonces tus propias conexiones salientes no reciben respuestas y parece que "Internet se cayó". Siempre permití established primero.

`REJECT` envía ICMP/RST y el escáner ve `closed`; `DROP` no responde y ve `filtered`. Esa diferencia es la que interpreta Nmap.

Los hooks importan: una regla en `input` no afecta tráfico que solo atraviesa (`forward`). Para filtrar entre VLANs, trabajás en `forward`.

Un IDS en SPAN ve copia del tráfico pero no puede bloquear; un IPS en línea puede introducir latencia y convertirse en punto de falla.

Suricata con reglas desactualizadas da falsos negativos: `suricata-update` es tan importante como `nuclei -update-templates`.

Zeek no es firma: genera logs de lo que vio (conexiones, DNS, HTTP). Es excelente para responder "qué pasó" después del pentest.

## 6. Configuración avanzada y rendimiento

Versioná tus reglas en Git con comentario de autor y fecha; en equipo, un `git diff` explica mejor que un ticket.

Usá `nft -c -f reglas.nft` para validar sintaxis antes de aplicar.

En cloud, Security Groups son stateful por defecto; NACLs son stateless y requieren reglas de ida y vuelta. No apliques la misma lógica.

En Kubernetes, NetworkPolicy actúa en capa 3/4 dentro del cluster: por defecto todo se permite hasta que se selecciona un pod con una política de deny.

Para medir detección, pedí al cliente que comparta alertas generadas durante tu prueba y anotalas en el informe: es un entregable de valor.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `nft -f da error` | sintaxis o familia | `nft -c -f` y `nft list ruleset` |
| `perdí conexión tras aplicar` | falta established | restaurar backup y agregar regla |
| `nmap dice closed en vez de filtered` | REJECT en vez de DROP | ajustar política |
| `Suricata no alerta` | reglas desactualizadas o interfaz errónea | `suricata-update` y `tcpdump` en la misma NIC |
| `IDS ve solo su tráfico` | sin SPAN/TAP | configurar puerto de espejo. |

## 8. Seguridad, legal y alcance

Cambiar firewalls en producción es riesgoso: requiere backup, ventana y autorización. Un IPS mal calibrado puede bloquear negocio. En pentest, no desactives controles para "pasar": si los evitás, documentá cómo y por qué (y solo si la RoE lo permite).

---

## 9. Ejercicios

1. Escribí un ruleset nft con allow SSH + HTTP y default drop, y validalo con `nft -c`
2. Diferenciá `reject` de `drop` con Nmap
3. Generá una alerta en Suricata y explicala
4. Compará logs de Suricata y Zeek del mismo tráfico
5. Escribí 3 recomendaciones de detección para el cliente.

---

## 10. Relaciones

[[Redes — firewalls, IDS y segmentacion]] · [[Redes — enrutamiento, NAT e ICMP]] · [[Linux — redes y firewall nativo]] · [[Security Groups]] · [[NACL]] · [[Kubernetes RBAC y escape]] · [[WAF]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
