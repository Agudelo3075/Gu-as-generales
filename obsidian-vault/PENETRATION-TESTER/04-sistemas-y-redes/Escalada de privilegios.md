---
titulo: "Escalada de privilegios"
categoria:
  - "13. Penetration Tester — Sistemas y redes"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "04-sistemas-y-redes"
  - "guia-completa"
nivel: dominar
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Principio de menor privilegio]]"
  - "[[Linux y Windows para pentester]]"
  - "[[Gestión de secretos]]"
  - "[[Postexplotación y persistencia controlada]]"
  - "[[Kubernetes RBAC y escape]]"
  - "[[INDICE - Sistemas y redes]]"
  - "[[PENETRATION-TESTER]]"
---

# Escalada de privilegios — Guía completa 🧰

> Pasar de usuario a administrador del sistema demostrando dónde falla la separación de privilegios. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Escalar no es "ser root": es probar que el modelo de permisos no se cumple. Cada técnica apunta a un error de configuración concreto.

## 2. Instalación y primeros pasos

- `linpeas`, `winpeas`, `sudo -l`, `whoami /priv`
- `pspy` para procesos de otros usuarios
- un VM deliberadamente vulnerable.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `sudo -l` | permisos sudo |
| `find / -perm -u=s 2>/dev/null` | SUID |
| `getcap -r / 2>/dev/null` | capabilities |
| `crontab -l` | tareas |
| `whoami /priv` | privilegios |
| `systeminfo` | parches Windows |

## 4. Flujo de trabajo / ejemplo mínimo

1. Enumerá usuario, grupos y sistema
2. Buscá SUID, capabilities y sudo
3. Revisá cron y servicios
4. Probá la vía menos invasiva en lab
5. Documentá el cambio exacto
6. Revertí todo al terminar.

## 5. Profundidad: qué pasa por dentro

En Linux, un `sudo` mal restringido o un SUID con `GTFOBins` son clásicos. En Windows, servicios con `SYSTEM`, tokens delegados y DLL hijacking. Todo se apoya en [[Principio de menor privilegio]]: si se cumpliera, no habría salto.

## 6. Configuración avanzada y rendimiento

Anotá la versión exacta del kernel y del SO: muchos caminos son específicos de versión y no deben generalizarse en el informe.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

En un pentest real, no crees cuentas de administrador persistentes ni cambies contraseñas. Si escalás, usá el acceso para demostrar el hallazgo y salí.

---

## 9. Ejercicios para dominarlo

1. Enumerá SUID en tu VM
2. Encontrá un `sudo -l` explotable
3. Explicá cómo evitaría el problema un diseño de menor privilegio.

---

## 10. Relaciones

[[Principio de menor privilegio]] · [[Linux y Windows para pentester]] · [[Gestión de secretos]] · [[Postexplotación y persistencia controlada]] · [[Kubernetes RBAC y escape]] · [[INDICE - Sistemas y redes]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Sistemas y redes]]
