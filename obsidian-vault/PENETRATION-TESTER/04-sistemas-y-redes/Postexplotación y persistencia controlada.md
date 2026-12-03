---
titulo: "Postexplotación y persistencia controlada"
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
  - "[[Logs estructurados]]"
  - "[[Trazabilidad - Tracing]]"
  - "[[MFA]]"
  - "[[Principio de menor privilegio]]"
  - "[[Escalada de privilegios]]"
  - "[[Reporte ejecutivo y técnico]]"
  - "[[INDICE - Sistemas y redes]]"
  - "[[PENETRATION-TESTER]]"
---

# Postexplotación y persistencia controlada — Guía completa 🧰

> Demostrar qué podría hacer un atacante tras entrar, sin dejar nada atrás. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

La postexplotación mide impacto, no victoria. Persistencia en un pentest se demuestra, se documenta y se retira.

## 2. Instalación y primeros pasos

- `mimikatz` y `secretsdump` solo en laboratorio
- `netstat`, `ps`, `last`, `Get-EventLog`
- plantilla de limpieza con lista de archivos creados.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `whoami /all` | identidad |
| `net user` / `net localgroup` | usuarios |
| `ps aux` | procesos |
| `last -a` | logins |
| `Get-EventLog -LogName Security` | eventos |
| `schtasks /query` | tareas |

## 4. Flujo de trabajo / ejemplo mínimo

1. Confirmá alcance para postexplotación
2. Mapee credenciales accesibles
3. Identificá datos sensibles sin copiarlos
4. Demostrá un movimiento lateral mínimo
5. Documentá impacto
6. Limpiá artifacts y verificá.

## 5. Profundidad: qué pasa por dentro

Lo más valioso no es un shell, sino entender qué datos podrían leerse y cuánto tardaría el equipo en detectarlo. Conectá esto con [[Logs estructurados]] y [[Trazabilidad - Tracing]] del stack para proponer detección, no solo remediación.

## 6. Configuración avanzada y rendimiento

Si hay [[MFA]] y [[Principio de menor privilegio]] bien implementados, el impacto cae muchísimo: documentalo como control que funcionó.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

Toda cuenta, tarea programada o archivo creado se elimina antes de entregar el informe, y se registra en el acta de cierre.

---

## 9. Ejercicios para dominarlo

1. Enumerá credenciales accesibles en tu lab
2. Simulá movimiento lateral entre dos VMs
3. Escribí una checklist de limpieza de 10 pasos.

---

## 10. Relaciones

[[Logs estructurados]] · [[Trazabilidad - Tracing]] · [[MFA]] · [[Principio de menor privilegio]] · [[Escalada de privilegios]] · [[Reporte ejecutivo y técnico]] · [[INDICE - Sistemas y redes]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Sistemas y redes]]
