---
titulo: "Reporte ejecutivo y técnico"
categoria:
  - "13. Penetration Tester — Entrega y carrera"
tags:
  - "mapa-tecnologico"
  - "nivel-conocer"
  - "pentest"
  - "07-entrega-y-carrera"
  - "guia-completa"
nivel: conocer
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Auditoría]]"
  - "[[CVE, CVSS y priorización]]"
  - "[[Validación y PoC responsable]]"
  - "[[Comunicación con el cliente y seguimiento]]"
  - "[[SOFTWARE-ENGINEERING]]"
  - "[[INDICE - Entrega y carrera]]"
  - "[[PENETRATION-TESTER]]"
---

# Reporte ejecutivo y técnico — Guía completa 🧰

> El entregable final: el documento que convierte tu trabajo en decisiones y cambios reales. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Un hallazgo que nadie entiende no se corrige. Escribí dos niveles: una página para dirección y fichas técnicas para el equipo.

## 2. Instalación y primeros pasos

- Plantilla de reporte en Markdown, `pandoc` para PDF, `mermaid` para diagramas, `sha256sum` para evidencia
- `markdownlint`.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `Resumen ejecutivo` | 1 página |
| `matriz` | severidad x esfuerzo |
| `ficha` | ID, título, CWE, CVSS, evidencia, impacto, remediación |
| `apéndice` | comandos |

## 4. Flujo de trabajo / ejemplo mínimo

1. Ordená hallazgos por riesgo
2. Escribí el resumen ejecutivo sin jerga
3. Redactá fichas técnicas reproduccibles
4. Redactá datos sensibles
5. Adjuntá evidencia con hash
6. Revisá con el cliente antes de cerrar.

## 5. Profundidad: qué pasa por dentro

La estructura recomendada es: resumen, alcance, metodología, resultados, fichas, recomendaciones y apéndice. Cada ficha debe poder reproducirse con los comandos documentados. Ver [[Auditoría]] y [[Reporte ejecutivo y técnico]] como referencia de forma.

## 6. Configuración avanzada y rendimiento

Incluí una sección de "controles que funcionaron": mejora la relación con el equipo y da contexto al blue team.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

El reporte es información confidencial: cifrálo, usá el canal acordado y controlá quién lo recibe.

---

## 9. Ejercicios para dominarlo

1. Escribí un resumen ejecutivo de 200 palabras
2. Redactá una ficha técnica completa
3. Revisá un reporte ajeno y marcá 3 mejoras.

---

## 10. Relaciones

[[Auditoría]] · [[CVE, CVSS y priorización]] · [[Validación y PoC responsable]] · [[Comunicación con el cliente y seguimiento]] · [[SOFTWARE-ENGINEERING]] · [[INDICE - Entrega y carrera]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Entrega y carrera]]
