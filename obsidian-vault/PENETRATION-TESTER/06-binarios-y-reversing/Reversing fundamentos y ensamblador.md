---
titulo: "Reversing fundamentos y ensamblador"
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
  - "[[Análisis estático y dinámico]]"
  - "[[Exploit development y mitigaciones]]"
  - "[[Análisis de malware en laboratorio aislado]]"
  - "[[Proceso]]"
  - "[[Laboratorio legal y entorno aislado]]"
  - "[[INDICE - Binarios y reversing]]"
  - "[[PENETRATION-TESTER]]"
---

# Reversing fundamentos y ensamblador — Guía completa 🧰

> Leer un binario para entender qué hace, sin ejecutarlo primero. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

El reversing es lectura, no adivinación. Empezá por el comportamiento observable y bajá al código solo cuando lo necesites.

## 2. Instalación y primeros pasos

- `objdump`, `readelf`, `strings`, `gdb`, `ghidra`
- un binario propio compilado con `gcc -g -O0`
- `file` para identificar formato.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `file binario` | formato y arquitectura |
| `strings -n 6 binario` | cadenas |
| `readelf -h binario` | cabecera ELF |
| `objdump -d binario` | desensamblado |
| `nm -C binario` | símbolos |
| `gdb ./binario` | depuración |

## 4. Flujo de trabajo / ejemplo mínimo

1. Identificá formato y arquitectura
2. Extraé cadenas y símbolos
3. Localizá `main` y funciones
4. Seguí el flujo de datos
5. Anotá hipótesis
6. Verificá en depurador.

## 5. Profundidad: qué pasa por dentro

Entender registros, stack y calling convention te permite leer cualquier código sin importar el lenguaje. En x86_64, `rax`, `rdi`, `rsi`, `rsp` y `rip` son el mínimo. Compilá con `-O0` para practicar: con optimizaciones el código se vuelve ajeno.

## 6. Configuración avanzada y rendimiento

En Windows, PE y `dumpbin`; en firmware, estrategias distintas. No generalices una técnica de ELF a todos los formatos.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

Analizá solo binarios propios o autorizados. Si es malware, hacelo en VM sin red y con snapshot.

---

## 9. Ejercicios para dominarlo

1. Compilá un `hello.c` con `-g -O0`
2. Encontrá `main` en `objdump`
3. Explicá qué hace `rsp`.

---

## 10. Relaciones

[[Análisis estático y dinámico]] · [[Exploit development y mitigaciones]] · [[Análisis de malware en laboratorio aislado]] · [[Proceso]] · [[Laboratorio legal y entorno aislado]] · [[INDICE - Binarios y reversing]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Binarios y reversing]]
