---
titulo: "Load balancers, CDN y WAF: interpretación de resultados"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Escaneo y evasión de red"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - Reconocimiento]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Load balancers, CDN y WAF: interpretación de resultados — Guía exhaustiva 🧰

> Escaneo y evasión de red. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En escaneo y evasión de red, load balancers, cdn y waf: interpretación de resultados es una competencia core del pentester. La mentalidad es metódica: entender el protocolo/sistema, identificar la superficie, validar hipótesis con evidencia, documentar para reproducibilidad.

Cada técnica tiene su contexto: no se aplica fuerza bruta donde basta enumeración pasiva; no se escala privilegios sin antes mapear el grafo de confianza. El pentester profesional prioriza signal over noise.

## 2. Base teórica

TCP scans: SYN (-sS), Connect (-sT), ACK (-sA), FIN (-sF), NULL (-sN), Xmas (-sX). UDP: -sU, top-ports. Idle/zombie: -sI. OS fingerprint: -O, -sV. Evasion: -f (fragment), -D (decoy), -S (spoof), --mtu, --data-length, --ttl. Timing: -T0 a -T5. NSE: categorias auth, broadcast, brute, default, discovery, dos, exploit, external, fuzzer, intrusive, malware, safe, version, vuln. masscan: async, rate-limited. IPv6: neighbor discovery, SLAAC, multicast. CDN/WAF: Cloudflare, Akamai, detection via headers, cookies, challenge. Port knocking: secuencia puertos -> apertura dinámica.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `nmap -sS -p- target` | SYN scan |
| `nmap -sU --top-ports 100 target` | UDP scan |
| `nmap -sA -p80 target` | ACK scan firewall |
| `nmap -sF target` | FIN scan |
| `hping3 -S -p 80 target` | SYN manual |
| `masscan -p1-65535 --rate 1000 target` | masivo |
| `nmap --script vuln target` | NSE |

## 4. Flujo práctico en Kali

1. SYN scan + Connect scan + ACK scan mismo target, comparar
2. UDP top-100 + reasoning puertos abiertos/filtrados
3. Idle scan con zombie printer
4. OS fingerprint + service version (-sV)
5. Evasion: fragmentación + decoys + timing -T2
6. NSE: vuln + auth + default scripts
7. masscan descubridor + nmap enum pipeline.

## 5. Profundidad: qué pasa por dentro

Escaneo no es 'correr nmap': es hipótesis -> prueba -> evidencia. SYN scan (-sS) es sigiloso (no completa handshake). Connect (-sT) usa OS TCP stack (ruidoso). ACK (-sA) mapea reglas firewall (RST=unfiltered, no resp=filtered). FIN/NULL/Xmas explotan RFC 793: puerto cerrado responde RST. Idle scan (-sI) usa IP ID de zombie para spoofear origen. UDP scan lento: puerto abierto no responde, cerrado -> ICMP port unreachable. OS fingerprint analiza TCP ISN, window size, options, IP ID. Evasion: fragmentación (-f) rompe reassembly en IDS; decoys (-D) ocultan origen real; timing (-T2 polite) evita rate limits. NSE scripts automatizan detección vulnerabilidades específicas. masscan es async (millones pps) pero requiere rate limiting responsable. IPv6: espacio 128-bit = escaneo imposible sin inteligencia (SLAAC, ND, multicast). CDN/WAF: detectar via headers (cf-ray, x-sucuri-id), cookies (__cfduid), challenge pages. Port knocking: daemon escucha secuencia -> abre puerto via iptables/nftables.

## 6. Configuración avanzada y rendimiento

nmap --min-rate/--max-rate para control de ancho de banda. --host-timeout/--max-retries para hosts lentos. -oA para output triple (normal, XML, grepable). NSE scripts custom (lua) para detecciones específicas. hping3/scapy para paquetes artesanales. masscan + nmap pipeline: masscan descubre puertos -> nmap enumera servicios.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| SYN scan bloqueado | firewall/IPS | -sT connect o -sA ACK |
| UDP scan sin respuesta | puerto abierto\|filtrado | --reason + retransmisiones |
| Idle scan falla | zombie no incremental IP ID | buscar otro (printer, old Windows) |
| OS fingerprint inexacto | múltiples matches | -O --osscan-guess + -sV |
| Fragmentación evadida | IDS reassembly | --mtu 24 + -D decoys |
| Timing agresivo | rate limit/drop | -T2 polite + --max-rate |
| NSE script crashea | bug script | --script-args safe=1 |
| masscan sin rate | saturación red | --rate 1000 + --wait |
| IPv6 sin vecinos | multicast ff02::1 | ping6 -I eth0 ff02::1 |
| CDN/WAF oculta origen | headers/cookies challenge | bypass WAF (encoding, case, chunked) |
| Port knocking secuencia errónea | daemon no abre | capturar tráfico legítimo. |

## 8. Seguridad, legal y alcance

Escaneo solo en alcance autorizado. Rate limiting para no degradar servicio. No DoS intencional. Fragmentación/evasión solo para probar defensas, no para evadir en producción. IPv6: mismo alcance que IPv4. CDN/WAF: probar detección, no bypass en producción. Port knocking: solo en lab o con autorización.

---

## 9. Ejercicios

1. SYN scan + Connect scan + ACK scan mismo target, comparar
2. UDP top-100 + reasoning puertos abiertos/filtrados
3. Idle scan con zombie printer
4. OS fingerprint + service version (-sV)
5. Evasion: fragmentación + decoys + timing -T2
6. NSE: vuln + auth + default scripts
7. masscan descubridor + nmap enum pipeline.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - Reconocimiento]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
