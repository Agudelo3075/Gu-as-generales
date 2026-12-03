---
titulo: "Rol del Penetration Tester"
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
  - "[[Auditoría]]"
  - "[[Ética, consentimiento y reglas de compromiso]]"
  - "[[Metodologías PTES, ASVS y NIST 800-115]]"
  - "[[Reporte ejecutivo y técnico]]"
  - "[[SOFTWARE-ENGINEERING]]"
  - "[[INDICE - Fundamentos y etica]]"
  - "[[PENETRATION-TESTER]]"
---

# Rol del Penetration Tester — Guía completa 🧰

> Simula un ataque con autorización para descubrir riesgo real antes de que lo haga un adversario. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

No es hackear por hobbie: es un servicio profesional con alcance, permiso y responsabilidad. Tu entregable no es un exploit, es una decisión de negocio informada.

## 2. Instalación y primeros pasos

- `sudo apt install nmap` para reconocimiento
- `pip install requests` para scripts
- `git clone` de herramientas solo desde fuentes verificadas y con hash revisado.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `whoami` | identidad actual |
| `ip a` | interfaces y red |
| `nmap -sV <ip>` | servicios |
| `curl -I <url>` | cabeceras HTTP |

## 4. Flujo de trabajo / ejemplo mínimo

1. Recibí alcance y RoE firmadas
2. Mapeé la superficie
3. Enumeré
4. Validé hallazgos con una PoC mínima
5. Prioricé por impacto
6. Entregué reporte y remediación.

## 5. Profundidad: qué pasa por dentro

El valor está en el criterio: un hallazgo crítico mal explicado no se arregla. Separá vulnerabilidad, explotabilidad e impacto de negocio. Un pentest es una foto del riesgo en un momento, no un certificado de seguridad.

## 6. Configuración avanzada y rendimiento

Trabajá con un `scope.md` versionado en el repo del cliente y registrá timestamps y hashes de la evidencia para que el informe sea reproducible.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "Encontré muchas CVEs" | escaneo sin contexto | correlacioná versión real, exposición y controles compensantes |
| "El cliente ya lo sabía" | falta de impacto | traducí a dato, dinero y disponibilidad. |

## 8. Seguridad y buenas prácticas

Nunca salgas del alcance. Si aparece un sistema fuera de él, documentalo y detente. Guardá la evidencia cifrada y destrúyela según el acuerdo.

---

## 9. Ejercicios para dominarlo

1. Redactá una RoE de una página para tu laboratorio
2. Explicá vulnerabilidad vs riesgo con dos ejemplos
3. Escribí un resumen ejecutivo de 150 palabras sobre un hallazgo.

---

## 10. Relaciones

[[Pentest]] · [[Auditoría]] · [[Ética, consentimiento y reglas de compromiso]] · [[Metodologías PTES, ASVS y NIST 800-115]] · [[Reporte ejecutivo y técnico]] · [[SOFTWARE-ENGINEERING]] · [[INDICE - Fundamentos y etica]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Fundamentos y etica]]
