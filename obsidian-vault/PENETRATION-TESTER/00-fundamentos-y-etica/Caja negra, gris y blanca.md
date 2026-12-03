---
titulo: "Caja negra, gris y blanca"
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
  - "[[OWASP Top 10]]"
  - "[[SAST - DAST - SCA]]"
  - "[[Metodologías PTES, ASVS y NIST 800-115]]"
  - "[[Modelo de amenazas y superficie de ataque]]"
  - "[[Rol del Penetration Tester]]"
  - "[[INDICE - Fundamentos y etica]]"
  - "[[PENETRATION-TESTER]]"
---

# Caja negra, gris y blanca — Guía completa 🧰

> Tres niveles de conocimiento previo que cambian el objetivo, el tiempo y el valor del ejercicio. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

El color no es dificultad, es información. Caja negra simula a un atacante externo; blanca simula un auditado interno con acceso. Elegí el modelo según la pregunta de negocio.

## 2. Instalación y primeros pasos

- Ninguna instalación especial
- prepará una matriz de conocimiento: credenciales, diagramas, código y acceso a logs según el modelo.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `negra` | solo nombre de dominio |
| `gris` | credenciales de usuario |
| `blanca` | código, diagramas y logs |
| `doble ciego` | ni el equipo de monitorea sabe |

## 4. Flujo de trabajo / ejemplo mínimo

1. Preguntá qué quiere saber el cliente
2. Elegí el modelo
3. Ajustá el tiempo
4. Registrá qué información diste por supuesta
5. Ejecutá
6. Compará resultados con el modelo anterior.

## 5. Profundidad: qué pasa por dentro

Caja blanca encuentra más, pero no mide detección. Caja negra mide detección y respuesta, pero pierde profundidad. Muchos programas combinan gris para equilibrar coste y cobertura. En caja blanca podés usar [[SAST - DAST - SCA]] y revisión de código antes de tocar producción.

## 6. Configuración avanzada y rendimiento

Pedí siempre una línea base de telemetry: sin saber qué detectaba el blue team antes, no podés afirmar que evasion funcionó.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "Hicimos caja negra en 8 horas" | alcance infinito | acotá a un dominio y un flujo |
| "El resultado no sirvió" | modelo incorrecto | reformulá la pregunta de negocio. |

## 8. Seguridad y buenas prácticas

Documentá quién tiene las credenciales de prueba y revócalas al finalizar. Nunca reutilices credenciales de un cliente en otro.

---

## 9. Ejercicios para dominarlo

1. Diseñá un ejercicio caja gris para una API
2. Compará 3 hallazgos que solo aparecen en caja blanca
3. Escribí qué mide cada modelo.

---

## 10. Relaciones

[[OWASP Top 10]] · [[SAST - DAST - SCA]] · [[Metodologías PTES, ASVS y NIST 800-115]] · [[Modelo de amenazas y superficie de ataque]] · [[Rol del Penetration Tester]] · [[INDICE - Fundamentos y etica]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Fundamentos y etica]]
