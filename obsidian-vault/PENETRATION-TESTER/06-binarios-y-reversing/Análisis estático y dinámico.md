---
titulo: "Análisis estático y dinámico"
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
  - "[[Reversing fundamentos y ensamblador]]"
  - "[[Exploit development y mitigaciones]]"
  - "[[Análisis de malware en laboratorio aislado]]"
  - "[[Logs estructurados]]"
  - "[[Laboratorio legal y entorno aislado]]"
  - "[[INDICE - Binarios y reversing]]"
  - "[[PENETRATION-TESTER]]"
---

# Análisis estático y dinámico — Guía completa 🧰

> Dos formas de mirar lo mismo: leer el código y ejecutarlo bajo observación. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Estático responde "qué podría hacer"; dinámico responde "qué hace". Un buen análisis alterna entre ambos y compara.

## 2. Instalación y primeros pasos

- `ghidra`, `radare2`/`rizin`, `gdb`, `strace`, `ltrace`
- VM aislada con snapshot
- `ltrace` para llamadas a librerías.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `r2 -A binario` | analizar |
| `pdf @ main` | desensamblar función |
| `strace -f ./binario` | syscalls |
| `ltrace ./binario` | llamadas libc |
| `gdb -q ./binario` | depurar |
| `ghidra` | decompilador |

## 4. Flujo de trabajo / ejemplo mínimo

1. Análisis estático: cadenas, imports, funciones
2. Hipótesis sobre comportamiento
3. Ejecutar en sandbox con `strace`
4. Comparar con lo leído
5. Confirmar con breakpoints
6. Documentar conclusiones.

## 5. Profundidad: qué pasa por dentro

`strace` revela archivos, sockets y processes; es la forma más rápida de entender un binario desconocido. Los ofuscadores y packers cambian el código en memoria: ahí el análisis dinámico es obligatorio. Ver [[Reversing fundamentos y ensamblador]] y [[Proceso]].

## 6. Configuración avanzada y rendimiento

Usá `gdb` con `catch syscall` para detenerte en operaciones sensibles y `set follow-fork-mode child` cuando el binario lanza hijos.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

Todo análisis dinámico ocurre en VM sin red o con red simulada. Nunca ejecutes malware en tu máquina de trabajo.

---

## 9. Ejercicios para dominarlo

1. Analizá un binario propio con `strace`
2. Compará una función en Ghidra y en gdb
3. Explicá cuándo el estático no alcanza.

---

## 10. Relaciones

[[Reversing fundamentos y ensamblador]] · [[Exploit development y mitigaciones]] · [[Análisis de malware en laboratorio aislado]] · [[Logs estructurados]] · [[Laboratorio legal y entorno aislado]] · [[INDICE - Binarios y reversing]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Binarios y reversing]]
