---
titulo: "DNS y subdominios"
categoria:
  - "13. Penetration Tester — Reconocimiento"
tags:
  - "mapa-tecnologico"
  - "nivel-entender"
  - "pentest"
  - "01-reconocimiento"
  - "guia-completa"
nivel: entender
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[OSINT y reconocimiento pasivo]]"
  - "[[Footprinting y reconocimiento activo]]"
  - "[[Certificados - CA - SNI]]"
  - "[[Modelo de amenazas y superficie de ataque]]"
  - "[[HTTPS - TLS]]"
  - "[[INDICE - Reconocimiento]]"
  - "[[PENETRATION-TESTER]]"
---

# DNS y subdominios — Guía completa 🧰

> Encontrar los nombres que la organización olvidó: staging, legacy y servicios internos expuestos. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

El DNS es un árbol de confianza mal cuidado. Un subdominio viejo suele tener menos controles que el principal.

## 2. Instalación y primeros pasos

- `dig`, `dnsrecon`, `amass`, `ffuf` con wordlist de subdominios
- `curl crt.sh` para certificados transparencia.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `dig +short dominio` | A |
| `dig MX dominio` | correo |
| `dig CNAME www.dominio` | alias |
| `amass enum -d dominio` | enumeración pasiva+activa |
| `ffuf -u https://FUZZ.dominio -w subs.txt` | fuerza bruta controlada |

## 4. Flujo de trabajo / ejemplo mínimo

1. Recolectá de certificados y OSINT
2. Resolvé cada nombre
3. Detectá CNAMEs apuntando a servicios externos
4. Verificá cuáles responden HTTP
5. Clasificá por criticidad
6. Documentá los huérfanos.

## 5. Profundidad: qué pasa por dentro

Los CNAME a plataformas de terceros son oro: si el proveedor permite takeover, el riesgo es del dominio, no del proveedor. Prestá atención a registros DNS antiguos que apuntan a IPs ya reassigned.

## 6. Configuración avanzada y rendimiento

Correlacioná con `https://crt.sh` y con `certspotter` para detectar subdominios recién creados durante el propio ejercicio.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "Muchos resultados son falsos" | NXDOMAIN universal | filtrá por resolución real |
| "El staging está fuera de scope" | ambigüedad | consultá antes de seguir. |

## 8. Seguridad y buenas prácticas

No hagas transferencia de zona (`AXFR`) salvo autorización explícita: es ruidosa y a veces ilegal según jurisdicción.

---

## 9. Ejercicios para dominarlo

1. Enumerá 10 subdominios de tu dominio
2. Identificá un CNAME externo y explicá el riesgo
3. Automatizá la salida en CSV.

---

## 10. Relaciones

[[OSINT y reconocimiento pasivo]] · [[Footprinting y reconocimiento activo]] · [[Certificados - CA - SNI]] · [[Modelo de amenazas y superficie de ataque]] · [[HTTPS - TLS]] · [[INDICE - Reconocimiento]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Reconocimiento]]
