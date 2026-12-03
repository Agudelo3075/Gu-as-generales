---
titulo: "SQLi detección y explotación"
categoria:
  - "13. Penetration Tester — Web y API"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "03-web-y-api"
  - "guia-completa"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Inyección SQL]]"
  - "[[SQL]]"
  - "[[PostgreSQL]]"
  - "[[APIs REST y GraphQL]]"
  - "[[Validación y PoC responsable]]"
  - "[[SAST - DAST - SCA]]"
  - "[[INDICE - Web y API]]"
  - "[[PENETRATION-TESTER]]"
---

# SQLi detección y explotación — Guía completa 🧰

> La inyección sigue siendo el rey: entrar en la base sin permiso y demostrarlo sin destruir nada. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

SQLi no es "poner comillas". Es que la app construye consultas con datos del usuario. Tu objetivo es probar la hipótesis con una petición controlada.

## 2. Instalación y primeros pasos

- `sqlmap` en laboratorio, `burp`, `sqlite3`
- un DVWA o Juice Shop local
- leer primero la query del código si estás en caja blanca.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `'` | ver error |
| `1' OR '1'='1` | condición siempre true |
| `1' AND SLEEP(5)--` | ciego por tiempo |
| `sqlmap -u 'url?id=1' --batch --risk=1` | automatizado |
| `sqlmap -u URL -D db -T users --dump` | solo en lab |

## 4. Flujo de trabajo / ejemplo mínimo

1. Identificá parámetros y método
2. Probá comillas y comentarios
3. Clasificá: error, union, ciego
4. Confirmá con carga mínima
5. Documentá tipo de dato filtrado
6. Proponé consultas parametrizadas.

## 5. Profundidad: qué pasa por dentro

En ciego, `SLEEP` y respuestas booleanas son tu único canal. UNION requiere conocer el número de columnas con `ORDER BY`. Los ORMs protegen si se usan bien, pero `raw()` y concatenaciones siguen apareciendo. Ver [[SQL]], [[PostgreSQL]] y [[Inyección SQL]].

## 6. Configuración avanzada y rendimiento

Probá también parámetros en headers, cookies y JSON: no solo la query string. Según el motor, el payload cambia (MySQL, PostgreSQL, MSSQL).

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El error desaparece" | WAF o prepared statement | probá codificación y verificá en lab |
| "sqlmap no detecta" | parámetro no inyectable | probá manualmente con `burp repeater`. |

## 8. Seguridad y buenas prácticas

Nunca `--dump` de una tabla real de producción. Con una columna de ejemplo y `REDACTED` basta para demostrar impacto.

---

## 9. Ejercicios para dominarlo

1. Detectá SQLi en un DVWA local
2. Explotalo en modo ciego sin sqlmap
3. Explicá cómo una query parametrizada lo evita.

---

## 10. Relaciones

[[Inyección SQL]] · [[SQL]] · [[PostgreSQL]] · [[APIs REST y GraphQL]] · [[Validación y PoC responsable]] · [[SAST - DAST - SCA]] · [[INDICE - Web y API]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Web y API]]
