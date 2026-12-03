---
titulo: "Enumeración de usuarios y directorios"
categoria:
  - "13. Penetration Tester — Reconocimiento"
tags:
  - "mapa-tecnologico"
  - "nivel-entender"
  - "pentest"
  - "01-reconocimiento"
  - "guia-completa"
nivel: entender
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Fuerza bruta y password spraying controlado]]"
  - "[[Broken auth sesiones y JWT]]"
  - "[[APIs REST y GraphQL]]"
  - "[[WAF]]"
  - "[[Rate limiting]]"
  - "[[INDICE - Reconocimiento]]"
  - "[[PENETRATION-TESTER]]"
---

# Enumeración de usuarios y directorios — Guía completa 🧰

> Descubrir qué existe detrás de la app sin lanzar ataques disruptivos. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Enumerar es hacer preguntas pequeñas y ordenadas. La diferencia entre fuzzing y ruido es la lista de palabras, el ritmo y el registro.

## 2. Instalación y primeros pasos

- `ffuf`, `feroxbuster`, `dirsearch`
- wordlists de `seclists` o `dirb`
- `ffuf -w wordlist -u URL/FUZZ -fc 404`.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `ffuf -u https://host/FUZZ -w common.txt -fc 404` | directorios |
| `ffuf -u https://host/FUZZ -w users.txt -mc 200 -H 'Content-Type: application/json'` | usuarios |
| `curl -i url` | cuerpo completo |
| `ffuf -r` | seguir redirecciones |

## 4. Flujo de trabajo / ejemplo mínimo

1. Elegí wordlist según el stack
2. Calibrá códigos de respuesta con `-fc`
3. Ejecutá a ritmo controlado
4. Verificá manualmente los hits
5. Clasificá por exposición
6. Documentá falsos positivos.

## 5. Profundidad: qué pasa por dentro

Los códigos 200, 403 y 500 cuentan historias distintas: 403 revela existencia, 500 puede revelar stack. Un 302 hacia login suele indicar recurso protegido. La enumeración de usuarios en login (respuestas distintas) alimenta [[Broken auth sesiones y JWT]].

## 6. Configuración avanzada y rendimiento

Usá `-fs` para filtrar por tamaño de respuesta y `-fr` por regex; así evitás las páginas "404 bonitas" que devuelven 200.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "Todo devuelve 200" | SPA con fallback | filtrá por tamaño o contenido |
| "El servidor bloqueó" | rate limit | bajá `-rate` y usá `-delay`. |

## 8. Seguridad y buenas prácticas

Respetá el rate limiting del objetivo. Si el endpoint tiene límite de intentos, no lo evadas durante un pentest de caja negra sin autorización expresa.

---

## 9. Ejercicios para dominarlo

1. Calibrá `ffuf` contra tu propio servidor
2. Encontrá un directorio oculto en tu lab
3. Explicá por qué un 403 es información.

---

## 10. Relaciones

[[Fuerza bruta y password spraying controlado]] · [[Broken auth sesiones y JWT]] · [[APIs REST y GraphQL]] · [[WAF]] · [[Rate limiting]] · [[INDICE - Reconocimiento]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Reconocimiento]]
