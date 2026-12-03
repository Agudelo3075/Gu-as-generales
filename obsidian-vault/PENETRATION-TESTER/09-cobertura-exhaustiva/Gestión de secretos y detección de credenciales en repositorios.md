---
titulo: "Gestión de secretos y detección de credenciales en repositorios"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Gestión de vulnerabilidades y priorización"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - Gestion de vulnerabilidades]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Gestión de secretos y detección de credenciales en repositorios — Guía exhaustiva 🧰

> Gestión de vulnerabilidades y priorización. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En gestión de vulnerabilidades y priorización, gestión de secretos y detección de credenciales en repositorios es una competencia core del pentester. La mentalidad es metódica: entender el protocolo/sistema, identificar la superficie, validar hipótesis con evidencia, documentar para reproducibilidad.

Cada técnica tiene su contexto: no se aplica fuerza bruta donde basta enumeración pasiva; no se escala privilegios sin antes mapear el grafo de confianza. El pentester profesional prioriza signal over noise.

## 2. Base teórica

CVSS v3.1: AV/AC/PR/UI/S/C/I/A, temporal, environmental. v4.0: AT/AC/AT/PR/UI/VC/VI/VA/SC/SI/SA. EPSS: probabilidad explotación 30 días. KEV: CISA known exploited. VEX: vulnerability exploitability exchange. CWE: top 25, view-1000. SAST/DAST/IAST/SCA: static, dynamic, interactive, composition. Fuzzing: AFL++ (coverage-guided), libFuzzer (in-process). Triaje: false positive/negative rate, confidence scoring. Secretos: trufflehog, gitleaks, detect-secrets, git-secrets. SBOM: SPDX, CycloneDX, syft. Scanners: Nessus (propietario), OpenVAS (open), nuclei (template-based). SLAs: crítico 24-48h, alto 1-2 sem, medio 30-60d, bajo 90-180d.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `nuclei -t cves/ -u target` | escaneo vulns |
| `cvss-calculator --vector AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` | CVSS |
| `trivy fs .` | secretos/SBOM |
| `afl-fuzz -i in -o out -- ./target @@` | fuzzing |
| `ghidra` | analisis binario |
| `semgrep --config=auto .` | SAST |

## 4. Flujo práctico en Kali

1. Calcular CVSS v3.1/v4.0 para 5 CVE recientes
2. Consultar EPSS/KEV para mismos CVE
3. Mapear CWE top 10 a hallazgos propios
4. Ejecutar SAST (semgrep) + DAST (nuclei) en app lab
5. Fuzzing AFL++ en binario simple (crash triage)
6. Triaje: clasificar 20 hallazgos nuclei por severidad/confianza
7. Generar SBOM + grype scan.

## 5. Profundidad: qué pasa por dentro

CVSS mide severidad intrínseca, no riesgo. v3.1/v4.0 añaden contexto (environmental, threat). EPSS predice explotación real (0-1); KEV confirma explotación activa. CWE categoriza causa raíz. SAST/DAST/IAST/SCA cubren SDLC: código, running, interactivo, dependencias. Fuzzing encuentra bugs que escáneres no: AFL++ muta inputs guiado por coverage; libFuzzer in-process para libraries. Triaje reduce ruido: false positive rate alto quema tiempo; scoring confidence prioriza. Secretos en git: historia + working tree + artifacts + caches; trufflehog verifica validez (API calls). SBOM lista componentes (SPDX/CycloneDX); syft genera, grype escanea. Scanners: Nessus (plugins propietarios, compliance), OpenVAS (NVTs open), nuclei (YAML templates, extensible). SLAs basados en riesgo: crítico (RCE, auth bypass) = horas; alto (SQLi, SSRF) = días; medio (XSS reflected, IDOR) = semanas; bajo (info disclosure) = meses.

## 6. Configuración avanzada y rendimiento

CI/CD integration: nuclei en PR, trivy en build, semgrep en commit. Policy as code (OPA/Rego) para CVSS/EPSS thresholds. Dashboard unificado (DefectDojo, Faraday, Dradis). SLA tracking con alertas (Prometheus/Grafana). False positive database para triaje futuro.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| CVSS alto pero riesgo bajo | contexto faltante | Environmental score + asset value |
| EPSS bajo pero explotado | 0-day | KEV + threat intel |
| CWE genérico | remediación vaga | CWE específico + código ejemplo |
| SAST falsos positivos | ruido | rule tuning + baseline |
| Fuzzing sin crashes | coverage bajo | corpus + dict + sanitizers |
| Triaje lento | backlog | scoring automático + ML |
| Secretos en git history | rotación incompleta | git filter-repo + rotate |
| SBOM incompleto | dependencias transitorias | syft --recursive |
| SLA incumplido | riesgo residual | escalado automático + reporte ejecutivo. |

## 8. Seguridad, legal y alcance

Vulnerabilidades: reporte responsable (coordinated disclosure). CVSS/EPSS/KEV para priorización, no para decisiones legales. Fuzzing solo en lab/entorno controlado. Secretos: rotar inmediatamente, no usar. SBOM: generar para transparencia. Scanners: licencia válida (Nessus) o open source (OpenVAS, nuclei). SLAs: contractuales, documentados.

---

## 9. Ejercicios

1. Calcular CVSS v3.1/v4.0 para 5 CVE recientes
2. Consultar EPSS/KEV para mismos CVE
3. Mapear CWE top 10 a hallazgos propios
4. Ejecutar SAST (semgrep) + DAST (nuclei) en app lab
5. Fuzzing AFL++ en binario simple (crash triage)
6. Triaje: clasificar 20 hallazgos nuclei por severidad/confianza
7. Generar SBOM + grype scan.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - Gestion de vulnerabilidades]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
