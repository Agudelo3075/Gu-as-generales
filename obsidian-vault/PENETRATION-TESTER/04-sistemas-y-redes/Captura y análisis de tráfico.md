---
titulo: "Captura y análisis de tráfico"
categoria:
  - "13. Penetration Tester — Sistemas y redes"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "04-sistemas-y-redes"
  - "guia-completa"
nivel: dominar
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[HTTP]]"
  - "[[HTTPS - TLS]]"
  - "[[Telecomunicaciones y redes]]"
  - "[[ARP spoofing y MitM en laboratorio]]"
  - "[[Logs estructurados]]"
  - "[[INDICE - Sistemas y redes]]"
  - "[[PENETRATION-TESTER]]"
---

# Captura y análisis de tráfico — Guía completa 🧰

> Ver lo que la red dice: el lugar donde se prueban secretos en claro y anomalías. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Un packet capture es una verdad incómoda: muestra lo que el sistema hace, no lo que dice que hace. Aprendé a mirar antes de interpretar.

## 2. Instalación y primeros pasos

- `tcpdump`, `tshark`, `wireshark`
- `sudo setcap cap_net_raw+eip /usr/bin/tcpdump` para no correr como root
- filtros guardados en `~/.wireshark`.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `tcpdump -i eth0 -w cap.pcap` | captura |
| `tcpdump -r cap.pcap -A` | ver ASCII |
| `tshark -r cap.pcap -Y http` | filtro display |
| `tshark -r cap.pcap -T fields -e ip.src -e ip.dst` | extraer |
| `tcpdump port 443` | TLS |

## 4. Flujo de trabajo / ejemplo mínimo

1. Definí interfaz y filtro
2. Capturá con tamaño acotado
3. Filtrá por conversación
4. Seguí el stream TCP
5. Identificá datos en claro
6. Guardá el pcap con hash como evidencia.

## 5. Profundidad: qué pasa por dentro

Ver [[HTTP]] y [[HTTPS - TLS]] para interpretar capas. Incluso con TLS, el SNI, el DNS y el patrón de tráfico revelan información. Un pcap puede contener secretos: manejarlo como dato sensible.

## 6. Configuración avanzada y rendimiento

Usá `tshark -z follow,tcp,ascii,0` para reconstruir una conversación y `zeek` para resúmenes de alto nivel en redes grandes.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El pcap está vacío" | interfaz equivocada | verificá `ip a` y el modo promiscuo |
| "No veo HTTP" | cifrado | mirá DNS y SNI. |

## 8. Seguridad y buenas prácticas

Capturar en una red compartida puede recibir tráfico de terceros. Limitá el filtro al alcance y descartá lo demás sin leerlo.

---

## 9. Ejercicios para dominarlo

1. Capturá una visita HTTP en tu lab
2. Extraé el SNI de una conexión TLS
3. Explicá por qué un pcap es evidencia sensible.

---

## 10. Relaciones

[[HTTP]] · [[HTTPS - TLS]] · [[Telecomunicaciones y redes]] · [[ARP spoofing y MitM en laboratorio]] · [[Logs estructurados]] · [[INDICE - Sistemas y redes]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Sistemas y redes]]
