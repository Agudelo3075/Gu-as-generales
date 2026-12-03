---
titulo: "CI-CD secretos y supply chain"
categoria:
  - "13. Penetration Tester — Cloud y movil"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "05-cloud-containers-y-mobile"
  - "guia-completa"
nivel: dominar
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[GitHub Actions]]"
  - "[[Gestión de secretos]]"
  - "[[SBOM]]"
  - "[[Snyk - Dependabot - Trivy]]"
  - "[[Imágenes y SBOM en la cadena]]"
  - "[[INDICE - Cloud y movil]]"
  - "[[PENETRATION-TESTER]]"
---

# CI-CD secretos y supply chain — Guía completa 🧰

> El código que se compila también es superficie: tokens en pipelines, dependencias y artefactos. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Un pentest que ignora el pipeline se pierde la mitad del riesgo moderno. Si el atacante controla el build, controla lo que llega a producción.

## 2. Instalación y primeros pasos

- `trufflehog`, `gitleaks`, `syft`, `cosign`
- un repo de prueba con un secreto falso
- `act` para ejecutar workflows localmente.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `gitleaks detect -v` | secretos en git |
| `trufflehog filesystem .` | secretos en archivos |
| `syft . -o json` | SBOM |
| `cosign verify image` | firma |
| `grep -R 'TOKEN' .github/` | variables |

## 4. Flujo de trabajo / ejemplo mínimo

1. Revisá repos y workflows
2. Buscá secretos con scanners
3. Verificá permisos del token de CI
4. Analizá dependencias y artefactos
5. Comprobá firmas
6. Reportá exposición y falta de rotación.

## 5. Profundidad: qué pasa por dentro

Un `GITHUB_TOKEN` con permisos de escritura, un secret en un log o una dependencia sin firma son entradas reales. Ver [[GitHub Actions]], [[Gestión de secretos]], [[SBOM]] y [[Snyk - Dependabot - Trivy]].

## 6. Configuración avanzada y rendimiento

Revisá los runners: un runner auto-hospedado con privilegios es un objetivo de alto valor dentro del pipeline.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

Si encontrás un secreto real, no lo usés: notificá al dueño y pedí rotación inmediata con el ticket priorizado.

---

## 9. Ejercicios para dominarlo

1. Encontrá un secreto falso con gitleaks
2. Generá un SBOM de tu proyecto
3. Explicá por qué firmar imágenes importa.

---

## 10. Relaciones

[[GitHub Actions]] · [[Gestión de secretos]] · [[SBOM]] · [[Snyk - Dependabot - Trivy]] · [[Imágenes y SBOM en la cadena]] · [[INDICE - Cloud y movil]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Cloud y movil]]
