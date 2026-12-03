---
titulo: "Metodologías PTES, ASVS y NIST 800-115"
categoria:
  - "13. Penetration Tester — Fundamentos y etica"
tags:
  - "mapa-tecnologico"
  - "nivel-conocer"
  - "pentest"
  - "00-fundamentos-y-etica"
  - "guia-completa"
nivel: conocer
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Pentest]]"
  - "[[OWASP Top 10]]"
  - "[[Auditoría]]"
  - "[[Rol del Penetration Tester]]"
  - "[[Modelo de amenazas y superficie de ataque]]"
  - "[[Reporte ejecutivo y técnico]]"
  - "[[INDICE - Fundamentos y etica]]"
  - "[[PENETRATION-TESTER]]"
---

# Metodologías PTES, ASVS y NIST 800-115 — Guía completa 🧰

> Marcos que convierten una colección de técnicas en un proceso repetible y auditable. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

La metodología no es burocracia: es lo que te permite repetir el trabajo, justificar el tiempo y comparar dos ejercicios. Elige una y sé honesto con lo que no cubriste.

## 2. Instalación y primeros pasos

- Descargá PTES, OWASP ASVS y NIST SP 800-115 como PDFs de referencia
- creá un `checklist.md` por fase
- `markdownlint` para mantenerlo legible.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `PTES` | 7 fases: precompromiso, inteligencia, modelado, vulnerabilidad, explotación, postexplotación, reporte |
| `ASVS` | niveles 1, 2, 3 |
| `NIST 800-115` | planeación, descubrimiento, ataque, reporte |

## 4. Flujo de trabajo / ejemplo mínimo

1. Seleccioná marco
2. Mapeá fases a tu cronograma
3. Marcá controles ASVS aplicables
4. Ejecutá
5. Registrá evidencia por control
6. Reportá cobertura en porcentaje.

## 5. Profundidad: qué pasa por dentro

PTES ordena el ciclo de vida; ASVS mide madurez de una app web; NIST da rigor de proceso. No los mezcles al azar: usá PTES como esqueleto, ASVS como checklist técnico y NIST para el registro. En web, apoyate también en [[OWASP Top 10]].

## 6. Configuración avanzada y rendimiento

Agregá un campo `control_id` en cada hallazgo para trazar de la evidencia al control ASVS y al ticket de remediación.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "Seguimos todas las metodologías" | declaración vacía | listá la cobertura real |
| "El informe no tiene estructura" | sin plantilla | usá la misma plantilla en todos los proyectos. |

## 8. Seguridad y buenas prácticas

La metodología incluye el cierre: devolución de evidencia, borrado de cuentas temporales y acta de finalización.

---

## 9. Ejercicios para dominarlo

1. Mapear tus 47 guías a las fases de PTES
2. Elegir 10 controles ASVS para una API REST
3. Escribir un checklist de 20 pasos para tu próximo pentest.

---

## 10. Relaciones

[[Pentest]] · [[OWASP Top 10]] · [[Auditoría]] · [[Rol del Penetration Tester]] · [[Modelo de amenazas y superficie de ataque]] · [[Reporte ejecutivo y técnico]] · [[INDICE - Fundamentos y etica]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Fundamentos y etica]]
