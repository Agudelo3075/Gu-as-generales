---
titulo: "Criptografía aplicada y errores comunes"
categoria:
  - "13. Penetration Tester — Binarios y reversing"
tags:
  - "mapa-tecnologico"
  - "nivel-conocer"
  - "pentest"
  - "06-binarios-y-reversing"
  - "guia-completa"
nivel: conocer
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Cifrado (AES - RSA)]]"
  - "[[Hashing (bcrypt - Argon2)]]"
  - "[[KMS]]"
  - "[[Gestión de secretos]]"
  - "[[Broken auth sesiones y JWT]]"
  - "[[HTTPS - TLS]]"
  - "[[INDICE - Binarios y reversing]]"
  - "[[PENETRATION-TESTER]]"
---

# Criptografía aplicada y errores comunes — Guía completa 🧰

> Elegir primitivas correctas y detectar cuándo la implementación rompe la promesa. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Casi nunca se rompe AES; se rompe el modo, la llave o el almacenamiento. Revisá el sistema completo, no solo el algoritmo.

## 2. Instalación y primeros pasos

- `openssl`, `python cryptography`, `hashcat` en laboratorio
- `jwt.io` para tokens
- `NIST` como referencia de parámetros.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `openssl enc -aes-256-gcm` | cifrado autenticado |
| `openssl rand -hex 32` | llave |
| `sha256sum archivo` | hash |
| `hashid hash` | identificar |
| `openssl x509 -in cert -text` | certificado |
| `bcrypt` / `argon2` | passwords |

## 4. Flujo de trabajo / ejemplo mínimo

1. Identificá qué se protege
2. Revisá algoritmo y modo
3. Verificá gestión de llaves
4. Comprobá IVs y nonce
5. Mirá el almacenamiento de secrets
6. Reportá uso inseguro con alternativa concreta.

## 5. Profundidad: qué pasa por dentro

ECB revela patrones, CBC sin MAC es malleable, un nonce reutilizado en GCM destruye la seguridad y MD5/SHA1 no sirven para contraseñas. Ver [[Cifrado (AES - RSA)]], [[Hashing (bcrypt - Argon2)]], [[KMS]] y [[Gestión de secretos]].

## 6. Configuración avanzada y rendimiento

En JWT, `HS256` con secreto débil se crackea offline; `RS256` con clave privada filtrada es peor. Verificá siempre el algoritmo permitido.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

No guardes llaves privadas en el repo ni las imprima en logs. Un secreto en un log es un secreto filtrado.

---

## 9. Ejercicios para dominarlo

1. Cifrá un archivo con AES-GCM
2. Explicá por qué ECB es inseguro
3. Encontrá un secreto en logs de tu lab.

---

## 10. Relaciones

[[Cifrado (AES - RSA)]] · [[Hashing (bcrypt - Argon2)]] · [[KMS]] · [[Gestión de secretos]] · [[Broken auth sesiones y JWT]] · [[HTTPS - TLS]] · [[INDICE - Binarios y reversing]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Binarios y reversing]]
