---
titulo: "Triaje de falsos positivos"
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
  - "[[CVE, CVSS y priorización]]"
  - "[[Validación y PoC responsable]]"
  - "[[SAST - DAST - SCA]]"
  - "[[Reporte ejecutivo y técnico]]"
  - "[[INDICE - Gestion de vulnerabilidades]]"
  - "[[PENETRATION-TESTER]]"
---

# Triaje de falsos positivos — Guía completa 🧰

> Separar ruido de riesgo con criterio documentado y repetible. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Descartar un hallazgo también es trabajo técnico. "Es falso positivo" sin justificación es una frase que rompe la confianza del cliente.

## 2. Instalación y primeros pasos

- Hoja de triaje con columnas: ID, evidencia, hipótesis, prueba de confirmación, resultado, razón de descarte
- `curl` y `jq` para reproducir.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `curl -I url` | verificar header |
| `jq '.matches[].template-id' out.json` | IDs |
| `grep -R 'pattern' .` | buscar en código |
| `nmap -sV --version-light` | confirmar versión |

## 4. Flujo de trabajo / ejemplo mínimo

1. Leé la evidencia original
2. Reproducí en entorno controlado
3. Buscá control compensante
4. Clasificá: real / falso / no explotable / aceptado
5. Escribí la razón
6. Archivá para auditoría.

## 5. Profundidad: qué pasa por dentro

Un falso positivo típico es una versión en banner que ya fue parcheada por backport. Otro es un scanner que confunde un 403 con protección real. Documentar el descarte evita que el próximo pentest repita el mismo ruido.

## 6. Configuración avanzada y rendimiento

Alimentá un `known-issues.md` por cliente con los descartes más frecuentes; lo agradecerán en el próximo ejercicio.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El scanner insiste" | firma superficial | probá el payload con headers reales |
| "El dueño dice que no aplica" | falta de contexto | pedí el dato del activo y registralo. |

## 8. Seguridad y buenas prácticas

Nunca descartes por presión de tiempo sin registrar la razón; un descarte mal fundamentado es un riesgo aceptado por error.

---

## 9. Ejercicios para dominarlo

1. Triaje 10 hallazgos de nuclei
2. Escribí 3 razones de descarte
3. Explicá la diferencia entre falso positivo y riesgo aceptado.

---

## 10. Relaciones

[[Escaneo de vulnerabilidades]] · [[CVE, CVSS y priorización]] · [[Validación y PoC responsable]] · [[SAST - DAST - SCA]] · [[Reporte ejecutivo y técnico]] · [[INDICE - Gestion de vulnerabilidades]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Gestion de vulnerabilidades]]
