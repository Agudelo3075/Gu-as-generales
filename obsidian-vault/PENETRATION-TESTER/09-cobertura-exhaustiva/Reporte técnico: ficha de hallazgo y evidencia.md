---
titulo: "Reporte técnico: ficha de hallazgo y evidencia"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Entrega, carrera y operación"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - Entrega y carrera]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Reporte técnico: ficha de hallazgo y evidencia — Guía exhaustiva 🧰

> Entrega, carrera y operación. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En entrega, carrera y operación, reporte técnico: ficha de hallazgo y evidencia es una competencia core del pentester. La mentalidad es metódica: entender el protocolo/sistema, identificar la superficie, validar hipótesis con evidencia, documentar para reproducibilidad.

Cada técnica tiene su contexto: no se aplica fuerza bruta donde basta enumeración pasiva; no se escala privilegios sin antes mapear el grafo de confianza. El pentester profesional prioriza signal over noise.

## 2. Base teórica

Executive report: risk rating, business impact, summary, recommendations. Technical report: finding (title, severity, CVSS, description, impact, evidence, reproduction, remediation, references). PoC: minimal, reproducible, safe, documented. Communication: kickoff, daily standup, critical findings immediate, debrief, aftercare. Proposals: scope, methodology, timeline, team, pricing, deliverables. Bug bounty: HackerOne, Bugcrowd, Intigriti, scope, duplication, triage. CTFs: Hack The Box, TryHackMe, PicoCTF, categories (web, pwn, crypto, rev, forensics). Certs: OSCP, OSEP, OSWE, OSED, CRTO, PNPT, eCPPT, CEH, CISSP. Portfolio: GitHub, blog, writeups (sanitized), tools. Purple team: detection engineering, MITRE ATT&CK mapping, Sigma rules, unit tests. Threat hunting: hypothesis, data collection, analytics, enrichment. IR: preparation, identification, containment, eradication, recovery, lessons learned. Interviews: technical (networking, OS, web, crypto, coding), behavioral, case studies. AI/LLM: prompt injection, jailbreak, data exfiltration, plugin abuse, RAG poisoning.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `dradis` | reporte |
| `cherrytree` | notas |
| `pandoc report.md -o report.pdf` | export |
| `jira-cli create --type Bug` | ticket |
| `gh issue create --title "Bug"` | GitHub |
| `obsidian` | vault |
| `k6 run script.js` | load test |
| `sigma convert -t splunk rule.yml` | detection |

## 4. Flujo práctico en Kali

1. Redactar reporte ejecutivo + técnico para hallazgo lab
2. Escribir PoC reproducible (Python/Bash) + cleanup
3. Simular comunicación: kickoff, daily, critical, debrief
4. Preparar propuesta comercial (scope, timeline, pricing)
5. Reportar bug bounty ficticio (scope, severity, PoC)
6. CTF: resolver 5 retos (web, pwn, crypto, rev, forensics)
7. Portfolio: sanitizar writeup + publicar
8. Purple team: Sigma rule para TTP lab + unit test
9. Threat hunting: hypothesis -> query -> enrichment
10. IR tabletop: containment -> eradication -> recovery.

## 5. Profundidad: qué pasa por dentro

Reporting: executive (business risk, $ impact, strategic recs), technical (finding: ID, title, severity, CVSS, description, impact, evidence, reproduction steps, remediation, references). PoC: minimal reproducible, no weaponization, safe defaults, cleanup. Communication: kickoff (scope, rules, contacts), daily (progress, blockers, critical findings), immediate (critical/vuln active), debrief (summary, metrics, lessons), aftercare (retest, support). Proposals: scope (assets, exclusions, depth), methodology (OSSTMM, PTES, NIST), timeline, team (lead, senior, junior), pricing (fixed, T&M, retainer), deliverables (report, presentation, evidence, retest). Bug bounty: scope (in/out), severity (P1-P5), duplication (first valid), triage (SLA), payment (bounty + bonus). CTFs: web (SQLi, XSS, SSRF, SSTI), pwn (buffer, heap, format, ROP), crypto (RSA, AES, hash, side-channel), rev (unpack, anti-debug, algorithm), forensics (disk, memory, network, malware). Certs: OSCP (24h exam, AD lab), OSEP (evasion), OSWE (web), OSED (exploit dev), CRTO (AD), PNPT (network), eCPPT (comprehensive), CEH (theory), CISSP (management). Portfolio: GitHub (tools, scripts), blog (writeups, sanitized), conference talks. Purple team: detection engineering (Sigma, KQL, Splunk, Elastic), MITRE ATT&CK mapping, unit tests (atomic red team), CI/CD for detections. Threat hunting: hypothesis-driven (TTP), data collection (logs, EDR, network), analytics (frequency, stacking, outliers), enrichment (TI, GeoIP, WHOIS). IR: NIST 800-61 (preparation, detection/analysis, containment/eradication/recovery, post-incident). Interviews: technical depth (network: TCP/IP, DNS, BGP; OS: Linux/Windows internals; web: OWASP, auth; crypto: TLS, PKI, symmetric; coding: Python/Go/C), behavioral (STAR), case studies (walkthrough). AI/LLM: prompt injection (ignore previous, system prompt leak), jailbreak (DAN, roleplay), data exfil (RAG, plugins), plugin abuse (code exec, SSRF), supply chain (model poisoning, dataset contamination).

## 6. Configuración avanzada y rendimiento

Dradis/Faraday/DefectDojo para report management. Cherrytree/Obsidian/Notion para notas. Pandoc (md->pdf/docx), Mermaid (diagrams). Jira/GitHub/Linear para tracking. K6/Locust para load testing. Sigma (detection as code) -> CI -> SIEM. Atomic Red Team (TTPs) -> unit tests. Interview prep: system design (scalable, reliable), coding (LeetCode medium), domain (AD, cloud, web, crypto). AI safety: prompt injection testing (Garak, PromptFoo), red teaming LLMs.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| Reporte ejecutivo muy técnico | negocio no entiende | KPIs + $ impact + strategic recs |
| PoC weaponizable | riesgo cliente | minimal + safe + cleanup |
| Comunicación tardía | pánico | SLA 1h crítico + canal seguro |
| Propuesta sin exclusiones | scope creep | lista explícita out-of-scope |
| Bug bounty duplicado | no pago | ver duplicados antes de reportar |
| CTF writeup con exploit | responsable | sanitized + vendor notified |
| Cert estudio pasivo | hands-on | labs + practice exams |
| Portfolio con datos reales | NDA breach | sanitized + hashes only |
| Purple team sin detection | solo ataque | Sigma rules + unit tests |
| Threat hunting sin hipótesis | fishing | TTP-driven + MITRE mapping |
| IR sin plan | caos | NIST 800-61 playbooks + tabletop |

## 8. Seguridad, legal y alcance

Reportes: solo datos de prueba, sanitizados. PoC: no weaponizable. Comunicación: canal seguro. Propuestas: confidenciales. Bug bounty: reglas de la plataforma. CTFs: entornos autorizados. Certs: estudio personal. Portfolio: sanitizado. Purple team: lab. Threat hunting: logs de prueba. IR: ejercicio. Entrevistas: preparación personal. AI: prompts de prueba, no producción.

---

## 9. Ejercicios

1. Redactar reporte ejecutivo + técnico para hallazgo lab
2. Escribir PoC reproducible (Python/Bash) + cleanup
3. Simular comunicación: kickoff, daily, critical, debrief
4. Preparar propuesta comercial (scope, timeline, pricing)
5. Reportar bug bounty ficticio (scope, severity, PoC)
6. CTF: resolver 5 retos (web, pwn, crypto, rev, forensics)
7. Portfolio: sanitizar writeup + publicar
8. Purple team: Sigma rule para TTP lab + unit test
9. Threat hunting: hypothesis -> query -> enrichment
10. IR tabletop: containment -> eradication -> recovery.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - Entrega y carrera]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
