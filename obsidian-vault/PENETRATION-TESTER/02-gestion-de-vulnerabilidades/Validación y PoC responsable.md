---
titulo: "Validación y PoC responsable"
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
  - "[[SQLi detección y explotación]]"
  - "[[Reporte ejecutivo y técnico]]"
  - "[[CVE, CVSS y priorización]]"
  - "[[OWASP Top 10]]"
  - "[[Ética, consentimiento y reglas de compromiso]]"
  - "[[INDICE - Gestion de vulnerabilidades]]"
  - "[[PENETRATION-TESTER]]"
---

# Validación y PoC responsable — Guía completa 🧰

> Demostrar que un hallazgo es real con la mínima evidencia suficiente. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Una PoC no es un exploit completo: es la prueba mínima que convence al dueño del sistema. Más impacto del necesario es riesgo innecesario.

## 2. Instalación y primeros pasos

- `curl`, `burp` o `zaproxy`, `python requests`
- entorno de grabación (logs sanitizados)
- plantilla de evidencia: fecha, URL, request, response, impacto.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `curl -i 'https://host/?id=1'` | request cruda |
| `curl -i "https://host/?id=1' OR '1'='1"` | prueba controlada |
| `python -c 'import requests; ...'` | reproducir |
| `base64` | ofuscar evidencia sensible |

## 4. Flujo de trabajo / ejemplo mínimo

1. Reproducí el hallazgo 2 veces
2. Reducí la PoC a lo mínimo
3. Redactá datos sensibles
4. Capturá request y response
5. Escribí impacto en lenguaje de negocio
6. Proponé remediación.

## 5. Profundidad: qué pasa por dentro

Una PoC responsable no altera datos ni deja persistencia. Si necesitás escribir en la base para probar, hacelo en un registro de prueba creado por vos y limpialo al terminar. La evidencia se guarda con hash para probar integridad.

## 6. Configuración avanzada y rendimiento

Publicá el hallazgo con `CVSS` y `CWE` en el ticket; vinculá el control [[OWASP Top 10]] correspondiente para que el equipo de desarrollo lo ubique.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "La PoC borró datos" | payload destructivo | usá `UNION SELECT NULL` o timers |
| "El cliente no lo reproduce" | falta de pasos | escribí comandos exactos. |

## 8. Seguridad y buenas prácticas

Si la PoC expone datos personales, mostralo con `REDACTED` y guardá el original solo en el canal seguro acordado.

---

## 9. Ejercicios para dominarlo

1. Escribí una PoC mínima de SQLi en tu lab
2. Redactá un token de la evidencia
3. Explicá por qué no hay que usar `DROP TABLE`.

---

## 10. Relaciones

[[SQLi detección y explotación]] · [[Reporte ejecutivo y técnico]] · [[CVE, CVSS y priorización]] · [[OWASP Top 10]] · [[Ética, consentimiento y reglas de compromiso]] · [[INDICE - Gestion de vulnerabilidades]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Gestion de vulnerabilidades]]
