---
titulo: "Broken auth sesiones y JWT"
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
  - "[[Broken auth]]"
  - "[[MFA]]"
  - "[[Gestión de secretos]]"
  - "[[Hashing (bcrypt - Argon2)]]"
  - "[[Broken auth sesiones y JWT]]"
  - "[[APIs REST y GraphQL]]"
  - "[[INDICE - Web y API]]"
  - "[[PENETRATION-TESTER]]"
---

# Broken auth sesiones y JWT — Guía completa 🧰

> Romper la identidad: tokens débiles, sesiones mal invalidadas y MFA que no protege. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

La autenticación es una cadena: si cualquier eslabón es débil, el resto no importa. Revisá registro, login, recovery, sesión y logout como un todo.

## 2. Instalación y primeros pasos

- `jwt.io`, `burp`, `hashcat` para tokens firmados con secretos débiles
- `flask-jwt-extended` en tu lab para entender claims.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `alg: none` | token sin firma |
| `jwt -m /usr/share/wordlists/rockyou.txt token` | crackear HMAC |
| `curl -H 'Authorization: Bearer <token>' url` | uso |
| `curl -b session=...` | cookie |
| `POST /logout` | invalidación |

## 4. Flujo de trabajo / ejemplo mínimo

1. Mapee todos los endpoints de auth
2. Probá política de contraseñas
3. Verificá expiración y refresh
4. Comprobá invalidación en logout
5. Analizá JWT: algoritmo, claims, secreto
6. Probá MFA y recovery.

## 5. Profundidad: qué pasa por dentro

Los fallos típicos son: tokens que nunca expiran, `alg:none` aceptado, secreto HS256 en el repo (ver [[Gestión de secretos]]), IDOR con el `sub` del token y logout que solo borra la cookie del cliente. [[Broken auth]] y [[MFA]] en el stack cubren la teoría.

## 6. Configuración avanzada y rendimiento

Revisá también el flujo de "olvidé mi contraseña": es el más olvidado y suelefiltrar si el token de reset es predecible o reutilizable.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El token sigue vivo tras logout" | sesión no invalidada | denylist o rotación de secreto |
| "Cambié el sub y funciona" | falta de autorización | verificá cada recurso contra el usuario. |

## 8. Seguridad y buenas prácticas

No generes cuentas reales en el cliente sin autorización; usá cuentas de prueba provistas y devolvélas al finalizar.

---

## 9. Ejercicios para dominarlo

1. Decodificá un JWT en jwt.io
2. Encontrá un token sin expiración en tu lab
3. Escribí una tabla de 8 chequeos de auth.

---

## 10. Relaciones

[[Broken auth]] · [[MFA]] · [[Gestión de secretos]] · [[Hashing (bcrypt - Argon2)]] · [[Broken auth sesiones y JWT]] · [[APIs REST y GraphQL]] · [[INDICE - Web y API]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Web y API]]
