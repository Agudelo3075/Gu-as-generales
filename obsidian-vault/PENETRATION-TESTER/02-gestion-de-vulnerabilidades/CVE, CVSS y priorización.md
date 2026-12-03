---
titulo: "CVE, CVSS y priorización"
categoria:
  - "13. Penetration Tester — Gestion de vulnerabilidades"
tags:
  - "mapa-tecnologico"
  - "nivel-entender"
  - "pentest"
  - "02-gestion-de-vulnerabilidades"
  - "guia-completa"
nivel: entender
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Escaneo de vulnerabilidades]]"
  - "[[Triaje de falsos positivos]]"
  - "[[WAF]]"
  - "[[Rate limiting]]"
  - "[[Snyk - Dependabot - Trivy]]"
  - "[[INDICE - Gestion de vulnerabilidades]]"
  - "[[PENETRATION-TESTER]]"
---

# CVE, CVSS y priorización — Guía completa 🧰

> Traducir cientos de alertas en una lista corta de cosas que importan. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

CVSS mide severidad técnica, no riesgo de negocio. Un 9.8 en un sistema aislado puede importar menos que un 5.4 expuesto a Internet.

## 2. Instalación y primeros pasos

- Acceso a `nvd.nist.gov`, `cve.org`
- calculadora CVSS v3.1/v4
- spreadsheet de riesgo con columnas: activo, exposición, CVSS, explotabilidad, impacto, esfuerzo.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `CVE-2026-XXXX` | identificador |
| `CVSS` | 0.0 a 10.0 |
| `vector` | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| `EPSS` | probabilidad de explotación |
| `CISA KEV` | explotado en la wild |

## 4. Flujo de trabajo / ejemplo mínimo

1. Normalizá IDs
2. Calculá CVSS con vector
3. Cruzá con EPSS y KEV
4. Ajustá por exposición y compensaciones
5. Ordená por riesgo
6. Escribí una línea de justificación por cada hallazgo.

## 5. Profundidad: qué pasa por dentro

La priorización madura combina CVSS (severidad), EPSS (probabilidad) y contexto (activo y control). Un servicio con [[WAF]] y [[Rate limiting]] puede bajar de prioridad, pero documentalo como compensación temporal, no como solución.

## 6. Configuración avanzada y rendimiento

Sumá el tiempo medio de remediación por equipo como métrica de seguimiento; es lo que el cliente puede mejorar mes a mes.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "Todo es crítico" | sin priorización | aplicá matriz de exposición |
| "El equipo no entiende el vector" | jerga | acompañalo con una frase de impacto. |

## 8. Seguridad y buenas prácticas

No publiques CVEs sin parche como si fueran nuevas para el cliente; verificá si ya existía un parche y no se aplicó.

---

## 9. Ejercicios para dominarlo

1. Calculá CVSS de un vector real
2. Priorizá 5 CVEs con EPSS
3. Escribí una frase ejecutiva para cada una.

---

## 10. Relaciones

[[Escaneo de vulnerabilidades]] · [[Triaje de falsos positivos]] · [[WAF]] · [[Rate limiting]] · [[Snyk - Dependabot - Trivy]] · [[INDICE - Gestion de vulnerabilidades]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Gestion de vulnerabilidades]]
