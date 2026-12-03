---
titulo: "APIs REST y GraphQL"
categoria:
  - "13. Penetration Tester — Web y API"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "03-web-y-api"
  - "guia-completa"
nivel: dominar
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[DTO]]"
  - "[[Middleware]]"
  - "[[HTTP]]"
  - "[[Rate limiting]]"
  - "[[Broken auth sesiones y JWT]]"
  - "[[Cabeceras CORS y CSP]]"
  - "[[INDICE - Web y API]]"
  - "[[PENETRATION-TESTER]]"
---

# APIs REST y GraphQL — Guía completa 🧰

> Donde la lógica de negocio se expone: IDOR, mass assignment y consultas sin límite. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Las APIs son el nuevo perímetro. Un 200 bien formado no significa que el usuario tenga derecho a ver ese recurso. Pensá en autorización por objeto, no solo en login.

## 2. Instalación y primeros pasos

- `burp`, `postman`, `graphql-playground` o `altair`, `sqlmap` para bodies JSON
- un token de usuario A y otro de usuario B en tu lab.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `GET /api/users/123 con token de otro usuario` | IDOR |
| `PATCH /api/users/me` con `"role":"admin"` | mass assignment |
| `{"query":"{ users { id email } }"}` | GraphQL |
| `introspection` | esquema |
| `--batch` | sqlmap en JSON |

## 4. Flujo de trabajo / ejemplo mínimo

1. Descubrí esquema y documentación
2. Probá autenticación y autorización por objeto
3. Buscá parámetros ocultos en PATCH
4. Intentá introspection en GraphQL
5. Medí profundidad y rate limit
6. Documentá hallazgos.

## 5. Profundidad: qué pasa por dentro

GraphQL añade capas: introspection expone el modelo, resolvers anidados permiten DoS por profundidad y `batching` burla rate limits. REST sufre de IDOR y verbos mal restringidos. Ver [[DTO]] y [[Middleware]] para entender cómo se valida y se autoriza en el servidor.

## 6. Configuración avanzada y rendimiento

Probá HTTP method override y cabeceras `X-Original-URL`: algunos proxies autorizan por ruta pero despachan por header.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El otro usuario ve el dato" | IDOR | reportalo con dos tokens |
| "GraphQL devuelve todo" | resolver sin filtro | limitá la query en el cliente y el servidor. |

## 8. Seguridad y buenas prácticas

Usá solo cuentas de prueba. No consultes datos de usuarios reales aunque la API lo permita.

---

## 9. Ejercicios para dominarlo

1. Encontrá un IDOR con dos cuentas en tu lab
2. Leé un esquema GraphQL con introspection
3. Explicá mass assignment con un ejemplo.

---

## 10. Relaciones

[[DTO]] · [[Middleware]] · [[HTTP]] · [[Rate limiting]] · [[Broken auth sesiones y JWT]] · [[Cabeceras CORS y CSP]] · [[INDICE - Web y API]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Web y API]]
