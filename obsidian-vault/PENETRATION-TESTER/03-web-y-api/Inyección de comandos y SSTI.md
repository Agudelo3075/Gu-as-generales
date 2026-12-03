---
titulo: "Inyección de comandos y SSTI"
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
  - "[[Principio de menor privilegio]]"
  - "[[Python]]"
  - "[[APIs REST y GraphQL]]"
  - "[[Deserialización y subida de archivos]]"
  - "[[Validación y PoC responsable]]"
  - "[[INDICE - Web y API]]"
  - "[[PENETRATION-TESTER]]"
---

# Inyección de comandos y SSTI — Guía completa 🧰

> Cuando la entrada llega al shell o a una plantilla: el servidor ejecuta lo que no debiera. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Command injection y SSTI son la misma idea en dos capas distintas. En ambos, el dato se convirtió en código. La prevención es no mezclarlos nunca.

## 2. Instalación y primeros pasos

- `burp`, `curl`, plantillas jinja2 y twig en laboratorio
- `commix` para automatizar en entorno propio.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `; id` | separador de comandos |
| `| whoami` | pipe |
| `$(sleep 5)` | sustitución |
| `{{7*7}}` | SSTI jinja |
| `${7*7}` | SSTI velocity |
| `<%= 7*7 %>` | ERB |

## 4. Flujo de trabajo / ejemplo mínimo

1. Detectá parámetros que invocan binaries
2. Probá separadores con retardo
3. Identificá motor de plantillas con `{{7*7}}`
4. Confirmá con carga inocua
5. Documentá privilegios del proceso
6. Proponé `shlex.quote` y sandboxes.

## 5. Profundidad: qué pasa por dentro

El impacto depende del usuario con el que corre el proceso (ver [[Principio de menor privilegio]]). En SSTI, llegar a `config` o a objetos del framework puede escalar a RCE. Los filtros de lista negra se burlan con codificación; no son una solución.

## 6. Configuración avanzada y rendimiento

Probá ciegos con `sleep` y `time` cuando no hay salida. En Windows usá `&` y `ping -n 10`.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

Limitá la prueba a `id`, `whoami` o un retardo. No ejecutes comandos destructivos ni instales nada en el objetivo.

---

## 9. Ejercicios para dominarlo

1. Detectá command injection en tu lab
2. Encontrá el motor de plantillas con `{{7*7}}`
3. Explicá por qué `subprocess.run(list)` es más seguro que `shell=True`.

---

## 10. Relaciones

[[Principio de menor privilegio]] · [[Python]] · [[APIs REST y GraphQL]] · [[Deserialización y subida de archivos]] · [[Validación y PoC responsable]] · [[INDICE - Web y API]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Web y API]]
