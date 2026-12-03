---
titulo: "XSS reflejado, almacenado y DOM"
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
  - "[[XSS]]"
  - "[[Security headers (CSP, HSTS)]]"
  - "[[CSRF y SSRF en la práctica]]"
  - "[[APIs REST y GraphQL]]"
  - "[[Cabeceras CORS y CSP]]"
  - "[[INDICE - Web y API]]"
  - "[[PENETRATION-TESTER]]"
---

# XSS reflejado, almacenado y DOM — Guía completa 🧰

> Inyectar JavaScript en el navegador de otro usuario para probar confianza en la entrada. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

XSS es un problema de confianza, no de sintaxis. Reflejado necesita que la víctima haga clic; almacenado espera en el servidor; DOM ocurre enteramente en el cliente.

## 2. Instalación y primeros pasos

- `burp suite` o `zaproxy`, navegador de pruebas con perfil aislado, `xsstrik` o `dalfox`
- `console.log` como PoC inocua.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `<script>alert(1)</script>` | prueba básica |
| `<img src=x onerror=alert(1)>` | cuando filtran script |
| `"><svg/onload=alert(1)>` | salir de atributo |
| `javascript:alert(1)` | en href |
| `dalfox url <url>` | automatizado |

## 4. Flujo de trabajo / ejemplo mínimo

1. Encontrá dónde se refleja la entrada
2. Probá contexto HTML, atributo y JS
3. Verificá CSP con `curl -I`
4. Probá PoC inocua
5. Documentá tipo y alcance
6. Proponé escaping y [[Security headers (CSP, HSTS)]].

## 5. Profundidad: qué pasa por dentro

El contexto manda: en HTML necesitás `&lt;`, en atributo necesitás comillas, dentro de `<script>` necesitás romper la cadena. DOM XSS se descubre leyendo el JS y buscando `innerHTML`, `document.write` o `eval`. Ver [[XSS]].

## 6. Configuración avanzada y rendimiento

Una CSP bien configurada mitiga la ejecución pero no corrige la causa. Probá con `Content-Security-Policy: script-src 'self'` para medir cuánto reduce.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El payload no ejecuta" | CSP o escape | mirá la consola y el header |
| "Se guardó pero no corre" | sanitizado al guardar | probá contexto de render distinto. |

## 8. Seguridad y buenas prácticas

Usá `alert(document.domain)` o `console.log` como PoC. No robes cookies reales ni redirijas a usuarios durante el pentest.

---

## 9. Ejercicios para dominarlo

1. Encontrá XSS reflejado en Juice Shop
2. Explicá por qué `innerHTML` es peligroso
3. Medí el efecto de una CSP estricta.

---

## 10. Relaciones

[[XSS]] · [[Security headers (CSP, HSTS)]] · [[CSRF y SSRF en la práctica]] · [[APIs REST y GraphQL]] · [[Cabeceras CORS y CSP]] · [[INDICE - Web y API]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Web y API]]
