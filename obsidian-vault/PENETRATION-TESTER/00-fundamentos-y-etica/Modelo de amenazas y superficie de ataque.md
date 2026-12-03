---
titulo: "Modelo de amenazas y superficie de ataque"
categoria:
  - "13. Penetration Tester — Fundamentos y etica"
tags:
  - "mapa-tecnologico"
  - "nivel-conocer"
  - "pentest"
  - "00-fundamentos-y-etica"
  - "guia-completa"
nivel: conocer
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Principio de menor privilegio]]"
  - "[[GDPR - privacidad]]"
  - "[[Caja negra, gris y blanca]]"
  - "[[DNS y subdominios]]"
  - "[[SOFTWARE-ENGINEERING]]"
  - "[[INDICE - Fundamentos y etica]]"
  - "[[PENETRATION-TESTER]]"
---

# Modelo de amenazas y superficie de ataque — Guía completa 🧰

> Preguntar quién te ataca, por qué y por dónde antes de escanear nada. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Un pentest sin modelo de amenazas es una lista de escaneos. Pensar como atacante empieza por motivación y activos, no por herramientas.

## 2. Instalación y primeros pasos

- Plantilla de STRIDE y de matriz de activos
- `draw.io` o Mermaid para el diagrama de flujo de datos
- inventario de endpoints en CSV.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `STRIDE` | Suplantación, Tampering, Repudio, Info leak, DoS, Elevación |
| `activo` | qué vale |
| `entrada` | dónde entra |
| `actor` | quién |
| `control` | qué lo protege |

## 4. Flujo de trabajo / ejemplo mínimo

1. Listá activos
2. Dibujá flujo de datos
3. Identificá actores
4. Aplicá STRIDE por componente
5. Priorizá por impacto
6. Convertí cada amenaza en una prueba.

## 5. Profundidad: qué pasa por dentro

La superficie incluye lo visible y lo olvidado: subdominios antiguos, staging, APIs sin documentar, webhooks, buckets y credenciales en repos. Un modelo de amenazas bien hecho reduce el tiempo de escaneo a la mitad porque te dice dónde mirar.

## 6. Configuración avanzada y rendimiento

Sumá LINDDUN para privacidad cuando el sistema maneje datos personales; vinculá cada amenaza con [[GDPR - privacidad]] si aplica.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El escaneo no encontró nada" | modelo ausente | entrevistá al dueño del sistema |
| "Demasiados hallazgos" | superficie sin acotar | segmentá por activo crítico. |

## 8. Seguridad y buenas prácticas

El modelo es documentation interna; si contiene secretos reales, guardsálo con el mismo nivel que las credenciales.

---

## 9. Ejercicios para dominarlo

1. Hacé un STRIDE de un login
2. Listá 10 activos de tu proyecto y su superficie
3. Priorizá 3 amenazas y justificá el orden.

---

## 10. Relaciones

[[Principio de menor privilegio]] · [[GDPR - privacidad]] · [[Caja negra, gris y blanca]] · [[DNS y subdominios]] · [[SOFTWARE-ENGINEERING]] · [[INDICE - Fundamentos y etica]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Fundamentos y etica]]
