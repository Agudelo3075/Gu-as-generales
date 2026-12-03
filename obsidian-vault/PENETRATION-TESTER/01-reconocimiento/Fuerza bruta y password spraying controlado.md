---
titulo: "Fuerza bruta y password spraying controlado"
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
  - "[[Hashing (bcrypt - Argon2)]]"
  - "[[MFA]]"
  - "[[Broken auth sesiones y JWT]]"
  - "[[Enumeración de usuarios y directorios]]"
  - "[[Gestión de secretos]]"
  - "[[INDICE - Reconocimiento]]"
  - "[[PENETRATION-TESTER]]"
---

# Fuerza bruta y password spraying controlado — Guía completa 🧰

> Probar credenciales de forma disciplinada: pocos intentos, muchos usuarios y registro completo. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

La fuerza bruta clásica es ruidosa y lenta. El spraying invierte la lógica: una contraseña contra muchos usuarios para no disparar bloqueos.

## 2. Instalación y primeros pasos

- `hydra`, `ffuf`, `crackmapexec`
- lista de usuarios validada por OSINT
- `hashcat` para hashes ya obtenidos (en lab).

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `hydra -L users.txt -P passwords.txt host http-post-form` | fuerza bruta |
| `crackmapexec smb target -u users.txt -p 'Season2026!'` | spraying |
| `hashcat -m 0 hash.txt rockyou.txt` | offline |
| `--delay` | pausa entre intentos |

## 4. Flujo de trabajo / ejemplo mínimo

1. Confirmá política de bloqueo
2. Construí lista de usuarios
3. Elegí 1 a 3 contraseñas probables
4. Aplicá delay
5. Registrá aciertos y lockouts
6. Reportá el riesgo de política débil.

## 5. Profundidad: qué pasa por dentro

Offline es distinto: con un hash en la mano no hay bloqueo ni ruido, y la velocidad depende de tu GPU. `bcrypt` y `Argon2` (ver [[Hashing (bcrypt - Argon2)]]) existen precisamente para encarecer ese ataque.

## 6. Configuración avanzada y rendimiento

Si el objetivo usa [[MFA]], un password acertado no basta; documentá igual el hallazgo porque debilita la segunda capa.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "Se bloquearon cuentas" | falta de política leída | probá 1 intento por usuario y esperá |
| "many 401" | lista mal formada | validá el form del login con `--verbose`. |

## 8. Seguridad y buenas prácticas

Nunca usés credenciales reales de producción como semilla. Si un intento bloquea a un usuario real, pará y avisá de inmediato.

---

## 9. Ejercicios para dominarlo

1. Configurá un spraying de 3 passwords en tu lab
2. Medí cuándo se dispara el bloqueo
3. Explicá por qué `Argon2` frena el cracking offline.

---

## 10. Relaciones

[[Hashing (bcrypt - Argon2)]] · [[MFA]] · [[Broken auth sesiones y JWT]] · [[Enumeración de usuarios y directorios]] · [[Gestión de secretos]] · [[INDICE - Reconocimiento]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Reconocimiento]]
