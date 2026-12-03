---
titulo: "CSRF y SSRF en la práctica"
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
  - "[[CSRF]]"
  - "[[SSRF]]"
  - "[[Pentest en AWS]]"
  - "[[Broken auth sesiones y JWT]]"
  - "[[Cabeceras CORS y CSP]]"
  - "[[HTTP]]"
  - "[[INDICE - Web y API]]"
  - "[[PENETRATION-TESTER]]"
---

# CSRF y SSRF en la práctica — Guía completa 🧰

> Dos fallos de confianza: uno actúa en nombre del usuario, el otro en nombre del servidor. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

CSRF abusa de la sesión de la víctima; SSRF abusa de la ubicación privilegiada del servidor. Ambos se previenen con intención y listas de confianza, no con ofuscación.

## 2. Instalación y primeros pasos

- `burp`, `curl`, un servidor propio con `python -m http.server` para capturar callbacks
- `ssrfmap` en laboratorio
- lista de IPs internas y metadata endpoints.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `<form action=... method=POST>` | CSRF clásico |
| `curl -H 'Host: 169.254.169.254' url` | metadata |
| `http://127.0.0.1:6379` | servicio interno |
| `gopher://` | protocolo smuggling |
| `curl -X POST url -d 'csrf=token'` | con token |

## 4. Flujo de trabajo / ejemplo mínimo

1. Identificá acciones que cambian estado
2. Verificá tokens y `SameSite`
3. Para SSRF, buscá parámetros que acepten URLs
4. Probá con tu propio dominio de callback
5. Documentá qué red alcanza
6. Proponé allowlist.

## 5. Profundidad: qué pasa por dentro

En SSRF, el impacto crece con los protocolos permitidos y con los metadatos de cloud: ver [[Pentest en AWS]] y [[Imágenes y SBOM en la cadena]]. Los tokens anti-CSRF deben ser imprevisibles por sesión y verificarse en el servidor; `SameSite=Lax` es defensa en profundidad, no sustituto.

## 6. Configuración avanzada y rendimiento

Probá bypasses de allowlist controlados: decimal IP, IPv6, DNS rebinding en laboratorio. Cada intento se registra en la RoE.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El form funciona sin token" | CSRF real | confirmá con cuenta de prueba |
| "El servidor no hace la petición" | validación de esquema | probá `http`, `https` y redirects. |

## 8. Seguridad y buenas prácticas

No accedas a metadatos reales de producción. Un callback a tu dominio propio demuestra la conexión sin exponer credenciales.

---

## 9. Ejercicios para dominarlo

1. Montá un form CSRF en tu lab
2. Configurá un callback de SSRF
3. Explicá por qué `169.254.169.254` es sensible.

---

## 10. Relaciones

[[CSRF]] · [[SSRF]] · [[Pentest en AWS]] · [[Broken auth sesiones y JWT]] · [[Cabeceras CORS y CSP]] · [[HTTP]] · [[INDICE - Web y API]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Web y API]]
