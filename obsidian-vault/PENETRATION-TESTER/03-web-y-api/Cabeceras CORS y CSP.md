---
titulo: "Cabeceras CORS y CSP"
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
  - "[[Security headers (CSP, HSTS)]]"
  - "[[XSS]]"
  - "[[APIs REST y GraphQL]]"
  - "[[HTTPS - TLS]]"
  - "[[Cabeceras CORS y CSP]]"
  - "[[INDICE - Web y API]]"
  - "[[PENETRATION-TESTER]]"
---

# Cabeceras CORS y CSP — Guía completa 🧰

> Configuración del navegador que puede convertir un bug pequeño en un robo de datos. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

CORS decide quién puede leer respuestas; CSP decide qué código puede ejecutarse. Mal configurados, convierten XSS y APIs abiertas en un incidente.

## 2. Instalación y primeros pasos

- `curl -I`, `burp`, `https://securityheaders.com`, navegador con dos orígenes locales para probar CORS.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `Access-Control-Allow-Origin: *` | cualquiera lee |
| `Access-Control-Allow-Credentials: true` | con cookies |
| `Content-Security-Policy: default-src 'self'` | base |
| `Strict-Transport-Security` | HSTS |
| `X-Content-Type-Options: nosniff` | MIME |

## 4. Flujo de trabajo / ejemplo mínimo

1. Inspeccioná cabeceras de respuesta
2. Enviá `Origin` propio y mirá el reflejo
3. Verificá si hay `credentials`
4. Analizá CSP por directivas
5. Probá impacto con PoC inocua
6. Proponé configuración estricta.

## 5. Profundidad: qué pasa por dentro

CORS con `*` y credenciales es inválido por diseño, peromuchos servidores reflejan el `Origin` sin validar listas: eso abre la puerta a cualquier sitio. CSP con `'unsafe-inline'` o `unsafe-eval` pierde gran parte de su valor. Ver [[Security headers (CSP, HSTS)]] y [[HTTPS - TLS]].

## 6. Configuración avanzada y rendimiento

Un `null` origin en sandbox o `file://` a veces se refleja: verificá la lista blanca completa, no solo el dominio principal.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "CORS no aplica" | petición simple no preflight | probá con `Content-Type: application/json` |
| "CSP bloquea la PoC" | buena noticia | documentalo como control compensante. |

## 8. Seguridad y buenas prácticas

No exfiltries datos reales en la prueba de CORS: usá un endpoint propio con datos ficticios.

---

## 9. Ejercicios para dominarlo

1. Probá un `Origin` arbitrario contra tu lab
2. Escribí una CSP estricta para una SPA
3. Explicá por qué `nosniff` importa.

---

## 10. Relaciones

[[Security headers (CSP, HSTS)]] · [[XSS]] · [[APIs REST y GraphQL]] · [[HTTPS - TLS]] · [[Cabeceras CORS y CSP]] · [[INDICE - Web y API]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Web y API]]
