---
titulo: "ARP spoofing y MitM en laboratorio"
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
  - "[[HTTPS - TLS]]"
  - "[[Cadena de confianza]]"
  - "[[Captura y análisis de tráfico]]"
  - "[[Telecomunicaciones y redes]]"
  - "[[Túneles proxies y pivoting]]"
  - "[[INDICE - Sistemas y redes]]"
  - "[[PENETRATION-TESTER]]"
---

# ARP spoofing y MitM en laboratorio — Guía completa 🧰

> Engañar a la red para pasar por el gateway y observar el tráfico ajeno, solo en entorno aislado. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

MitM es una técnica de observación, no un fin. Su valor está en demostrar qué información viaja sin protección. Fuera de un lab o de una RoE explícita, no se hace.

## 2. Instalación y primeros pasos

- `arpspoof` o `ettercap`, `ipforward` habilitado, VM en red interna, `tcpdump` para verificar
- `iptables` para redirigir.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `echo 1 > /proc/sys/net/ipv4/ip_forward` | reenviar |
| `arpspoof -i eth0 -t victim gateway` | envenenar |
| `ettercap -T -M arp:remote /victim// /gateway//` | MitM |
| `tcpdump -i eth0 host victim` | observar |

## 4. Flujo de trabajo / ejemplo mínimo

1. Aislar la red
2. Verificar tabla ARP inicial
3. Habilitar forwarding
4. Envenenar ambas direcciones
5. Capturar pocos segundos
6. Restaurar ARP y borrar captura.

## 5. Profundidad: qué pasa por dentro

Con [[HTTPS - TLS]] y HSTS, el contenido cifrado resiste; lo que queda es metadata. Un MitM efectivo demuestra por qué importa la validación de certificados y la [[Cadena de confianza]].

## 6. Configuración avanzada y rendimiento

Probá `sslstrip` solo en laboratorio para entender por qué HSTS y el preload list son necesarios.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

Nunca hagas MitM en una red real sin autorización escrita. Es disruptivo y afecta a terceros ajenos al alcance.

---

## 9. Ejercicios para dominarlo

1. Montá MitM entre dos VMs
2. Verificá la tabla ARP antes y después
3. Explicá qué protege HSTS.

---

## 10. Relaciones

[[HTTPS - TLS]] · [[Cadena de confianza]] · [[Captura y análisis de tráfico]] · [[Telecomunicaciones y redes]] · [[Túneles proxies y pivoting]] · [[INDICE - Sistemas y redes]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Sistemas y redes]]
