---
titulo: "Topologías y medios de transmisión: estrella, malla, bus, anillo, lomo-hoja; cable UTP Cat5e/6/6a, fibra monomodo/multimodo, inalámbrico 802.11"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Fundamentos y encapsulación"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - Sistemas y redes]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Topologías y medios de transmisión: estrella, malla, bus, anillo, lomo-hoja; cable UTP Cat5e/6/6a, fibra monomodo/multimodo, inalámbrico 802.11 — Guía exhaustiva 🧰

> Fundamentos y encapsulación. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En redes, topologías y medios de transmisión: estrella, malla, bus, anillo, lomo-hoja; cable utp cat5e/6/6a, fibra monomodo/multimodo, inalámbrico 802.11 es una superficie donde la configuración y el protocolo definen el riesgo. El pentester valida hipótesis sobre cómo el tráfico fluye, se segmenta y se controla. Cada prueba en Kali tiene objetivo medible y límite de tasa.

La mentalidad es incremental: descubrimiento pasivo → activo selectivo → validación con evidencia reproducible. No se escanea por escanear; cada paquete enviado debe responder a una pregunta concreta del alcance.

## 2. Base teórica

Fundamentos teóricos de topologías y medios de transmisión: estrella, malla, bus, anillo, lomo-hoja; cable utp cat5e/6/6a, fibra monomodo/multimodo, inalámbrico 802.11 aplicados a pentest.

Protocolos, cabeceras, máquinas de estado y vectores de abuso documentados en RFCs y MITRE.

Diferencias entre implementaciones (Linux/Windows/Cisco) y su impacto en detección/evasión.

Herramientas de referencia en Kali: nmap, tcpdump, wireshark/tshark, scapy, mitm6, bettercap, responder.

Métricas clave: latencia, pérdida, ancho de banda, TTL, window size, MSS, cwnd.

Controles defensivos: ACLs, uRPF, port security, DHCP snooping, DAI, RA guard, TCP SYN cookies.

Evidencia: pcap con timestamps, hashes SHA-256, cadena de custodia.

Límites legales: RoE firmado, ventana, ancho de banda, segmentos autorizados, no interceptación de terceros.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `nmap -sn 192.168.1.0/24` | descubrimiento hosts ARP/ICMP |
| `arp-scan -l` | descubrimiento ARP local |
| `ip neigh show` | caché ARP kernel |
| `ss -tuln` | puertos en escucha |
| `tcpdump -ni eth0 -w capture.pcap` | captura |
| `wireshark capture.pcap` | análisis gráfico |
| `dig @8.8.8.8 example.com AXFR` | transferencia zona |
| `nmap -sSU -p- --min-rate 1000 target` | escaneo SYN/UDP rápido |
| `masscan -p1-65535 --rate 5000 target` | escaneo masivo |
| `scapy` | paquetes artesanales |

## 4. Flujo práctico en Kali

1. Confirmar autorización y segmento en RoE
2. Levantar Kali en lab aislado con snapshot limpio
3. Descubrimiento pasivo (ARP, CDP/LLDP, mDNS)
4. Escaneo activo selectivo según hipótesis
5. Captura y análisis de tráfico relevante
6. Validación de hallazgos con evidencia reproducible
7. Documentación con pcap, timestamps, hashes
8. Limpieza y restauración de snapshot.

## 5. Profundidad: qué pasa por dentro

La profundidad de topologías y medios de transmisión: estrella, malla, bus, anillo, lomo-hoja; cable utp cat5e/6/6a, fibra monomodo/multimodo, inalámbrico 802.11 reside en la interacción entre capas: lo que ocurre en L2 (ARP, STP) afecta a L3 (routing) y L4 (TCP). El kernel procesa hasta L4; middleboxes inspeccionan hasta L7. Un ataque en L2 (ARP spoof) compromete todas las superiores sin que lo detecten. La fragmentación IPv4 overlapping evade IDS que no reensambla. TCP timestamps y ECN revelan topología interna. El pentester domina scapy para construir paquetes que prueban parsing de firewalls, LBs y endpoints.

## 6. Configuración avanzada y rendimiento

Configurar SPAN/mirror port para captura pasiva completa. Usar `tc qdisc netem` para emular latencia/pérdida/reordenamiento. Habilitar ECN y TCP timestamps (`sysctl net.ipv4.tcp_timestamps=1`). Jumbo frames (MTU 9000) en VLANs storage/backup. LACP para redundancia y balanceo. Rate limiting en escaneos (`--min-rate`, `--max-rate`) para no saturar. `tcpdump -s 0` sin truncar. `tshark -T fields` para exportación estructurada.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| Sin respuesta ARP | host down, firewall drop, VLAN aislada | `arp-scan`, `ping -c 3`, verificar VLAN/ACL |
| TCP RST inesperado | firewall stateful, LB idle timeout, app cierra | `ss -ti`, `tcpdump` flags, ajustar keepalive |
| TLS handshake falla | cipher mismatch, cert expired, SNI absent | `openssl s_client -connect host:443 -servername host` |
| Escaneo SYN sin resultados | rate limiting, drop silencioso, host down | `--max-retries 1`, `--host-timeout`, verificar con `hping3 -S` |
| ICMP admin prohibida | filtrado en perimeter | usar TCP SYN/ACK para discovery |
| VLAN tag perdido | trunk mal config, native mismatch | `show interface trunk`, `tcpdump -e vlan` |
| DNS AXFR denied | servidor autoritativo bloquea | probar subdomain enum con `amass`, `sublist3r` |
| STP loop | broadcast storm, CPU 100% | BPDU guard/root guard, `show spanning-tree`. |

## 8. Seguridad, legal y alcance

Toda actividad requiere RoE firmado con ventana, ancho de banda y segmentos. Escaneo masivo sin control dispara IDS/IPS, satura enlaces, viola políticas cloud. Evidencia en pcap con timestamps, SHA-256, cadena de custodia. No interceptar terceros sin autorización. Reporte distingue confirmado (evidencia reproducible) de observación (requiere validación).

---

## 9. Ejercicios

1. Mapear topología lab con LLDP/CDP y dibujar grafo
2. Capturar HTTP/DNS/SSH/SMB y anotar PDU por capa en Wireshark
3. Con scapy crear IP spoofado y probar uRPF en firewall
4. SYN flood controlado en lab y medir backlog con `netstat -s`
5. Configurar port mirror y verificar tráfico bidireccional
6. Probar fragmentación IPv4 overlapping con fragroute vs IDS
7. Analizar handshake TLS 1.3 vs 1.2 (0-RTT, encrypted SNI).

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - Sistemas y redes]] · [[INDICE - SO y redes profundo]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
