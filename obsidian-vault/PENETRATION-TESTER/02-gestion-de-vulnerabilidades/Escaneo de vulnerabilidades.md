---
titulo: "Escaneo de vulnerabilidades"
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
  - "[[SAST - DAST - SCA]]"
  - "[[CVE, CVSS y priorización]]"
  - "[[Triaje de falsos positivos]]"
  - "[[Snyk - Dependabot - Trivy]]"
  - "[[Pentest]]"
  - "[[INDICE - Gestion de vulnerabilidades]]"
  - "[[PENETRATION-TESTER]]"
---

# Escaneo de vulnerabilidades — Guía completa 🧰

> Usar scanners para encontrar candidatos, no para redactar el informe directamente. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Un scanner produce hipótesis. Tu trabajo es confirmarlas. Nunca copies un output de `nuclei` como hallazgo final sin validarlo.

## 2. Instalación y primeros pasos

- `nuclei`, `openvas` o `nessus` (según licencia), `nikto`
- plantillas oficiales de nuclei
- `jq` para parsear JSON.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `nuclei -u https://host -t http/cves` | CVEs |
| `nuclei -u host -severity high,critical` | filtro |
| `nikto -h host` | checks web |
| `openvas` | escaneo completo |
| `jq '.info.name' salida.json` | nombres |

## 4. Flujo de trabajo / ejemplo mínimo

1. Definí alcance y ventana
2. Ejecutá scanner con plantillas confiables
3. Exportá JSON
4. Validá cada hallazgo manualmente
5. Descartá falsos positivos con evidencia
6. Priorizá.

## 5. Profundidad: qué pasa por dentro

Los scanners son excelentes en superficie amplia y pobres en lógica de negocio. Un scanner no detecta Broken auth ni un IDOR sin parámetros obvios. Complementalo con [[SAST - DAST - SCA]] en caja blanca y con pruebas manuales.

## 6. Configuración avanzada y rendimiento

Versioná las plantillas (`nuclei -update-templates` y fecha) en el informe. Un "no encontrado" solo significa "no encontrado con esas plantillas en esa fecha".

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El scanner dice crítico" | CVSS sin contexto | verificá exposición real |
| "many falsos positivos" | plantillas genéricas | afiná `-tags` y validá headers. |

## 8. Seguridad y buenas prácticas

Algunos checks son DoS. Usá `-severity` y revisá la plantilla antes de correrla en producción.

---

## 9. Ejercicios para dominarlo

1. Corré nuclei contra tu lab y validá 3 hallazgos
2. Documentá un falso positivo
3. Compará cobertura de scanner vs revisión manual.

---

## 10. Relaciones

[[SAST - DAST - SCA]] · [[CVE, CVSS y priorización]] · [[Triaje de falsos positivos]] · [[Snyk - Dependabot - Trivy]] · [[Pentest]] · [[INDICE - Gestion de vulnerabilidades]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Gestion de vulnerabilidades]]
