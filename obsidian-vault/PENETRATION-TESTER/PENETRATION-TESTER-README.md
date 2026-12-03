---
titulo: Penetration Tester — convención de la rama
tags: [pentest, convencion]
tipo: doc
---

# Penetration Tester — README

Esta carpeta es la **rama de especialización** del stack. No reemplaza [[SOFTWARE-ENGINEERING]]: se apoya en él.

## Estructura

- `PENETRATION-TESTER.md` — mapa principal (MOC) con los 8 módulos y la ruta recomendada.
- `NN-Modulo/INDICE - ….md` — índice de cada módulo.
- `NN-Modulo/<Guía>.md` — 48 guías base, mismas 10 secciones que las guías del stack.
- `PENETRATION-TESTER-GRAFO.md` — mapa visual en Mermaid.
- `04b-sistemas-operativos-y-redes-profundo/` — [[INDICE - SO y redes profundo]]: 24 guías detalladas en Kali Linux (A. Kali, B. Linux, C. Windows, D. Redes).
- `09-cobertura-exhaustiva/` — [[INDICE - Cobertura exhaustiva]]: 136 guías largas en 10 áreas (A-J) para cubrir todo el rol.

En total la rama tiene **208 guías**: 48 base + 24 profundas de SO/redes + 136 exhaustivas.

## Cómo completar una guía

1. Elegí una guía del índice de módulo.
2. Ejecutá los ejercicios en el laboratorio (ver [[Laboratorio personal y plataformas de práctica]]).
3. Reemplazá los ejemplos genéricos por comandos reales de tu entorno.
4. Cambiá `estado: completa` por `estado: dominada` cuando la hayas practicado 3 veces.
5. Agregá un write-up sanitizado en tu repositorio personal.

## Reglas

- Toda prueba fuera del laboratorio necesita RoE firmada ([[Ética, consentimiento y reglas de compromiso]]).
- Los temas que ya existen en el stack se enlazan, no se duplican.
- La evidencia con datos reales se redacta; se guarda el hash, no el dato.
- El entorno de referencia de las guías detalladas es **Kali Linux en VM**: NAT para actualizar, red Internal/Host-only para el laboratorio y snapshots por fase (BASE, RECON, EXPLOIT, POST). Parrot sirve, pero los ejemplos están escritos para Kali.

## Enlaces

[[PENETRATION-TESTER]] · [[SOFTWARE-ENGINEERING]] · [[PLAN-DE-GUIAS]] · [[Ingles]] · [[INGLES-PARA-SOFTWARE-ENGINEERING]]
