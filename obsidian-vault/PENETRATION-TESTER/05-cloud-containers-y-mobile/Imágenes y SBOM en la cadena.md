---
titulo: "Imágenes y SBOM en la cadena"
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
  - "[[Docker]]"
  - "[[Dockerfile multi-stage]]"
  - "[[Container scanning]]"
  - "[[SBOM]]"
  - "[[CI-CD secretos y supply chain]]"
  - "[[Snyk - Dependabot - Trivy]]"
  - "[[INDICE - Cloud y movil]]"
  - "[[PENETRATION-TESTER]]"
---

# Imágenes y SBOM en la cadena — Guía completa 🧰

> Saber qué contiene una imagen y de dónde viene antes de desplegarla. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Una imagen es un sistema de archivos con historia. Si no sabés qué hay dentro, no podés decir que es seguro.

## 2. Instalación y primeros pasos

- `docker`, `syft`, `trivy`, `grype`, `cosign`
- `docker compose` para levantar la imagen en laboratorio
- `jq` para procesar el SBOM.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `trivy image nombre:tag` | vulnerabilidades |
| `syft nombre:tag -o spdx-json` | SBOM |
| `cosign verify nombre:tag` | firma |
| `docker inspect nombre` | capas y variables |
| `docker history` | comandos de build |

## 4. Flujo de trabajo / ejemplo mínimo

1. Identificá imagen y tag exactos
2. Generá SBOM
3. Escané vulnerabilities
4. Revisá variables y capas
5. Verificá firma
6. Reportá dependencias críticas y base sin parchear.

## 5. Profundidad: qué pasa por dentro

Un `FROM ubuntu:latest` sin pin, un `curl | bash` en el Dockerfile y secretos copiados en una capa son errores clásicos. Ver [[Docker]], [[Dockerfile multi-stage]], [[Container scanning]] y [[SBOM]] del stack.

## 6. Configuración avanzada y rendimiento

La superficie crece con imágenes base grandes: una imagen multi-stage reduce dependencias y por tanto CVEs. Documentalo como recomendación de hardening.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

No subás el SBOM a un lugar público si revela dependencias internas; tratalo como documentación sensible.

---

## 9. Ejercicios para dominarlo

1. Generá un SBOM de una imagen tuya
2. Encontrá una CVE con trivy
3. Explicá qué reduce un multi-stage build.

---

## 10. Relaciones

[[Docker]] · [[Dockerfile multi-stage]] · [[Container scanning]] · [[SBOM]] · [[CI-CD secretos y supply chain]] · [[Snyk - Dependabot - Trivy]] · [[INDICE - Cloud y movil]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Cloud y movil]]
