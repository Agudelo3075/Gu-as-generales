---
titulo: "OSINT y reconocimiento pasivo"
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
  - "[[DNS y subdominios]]"
  - "[[Footprinting y reconocimiento activo]]"
  - "[[Modelo de amenazas y superficie de ataque]]"
  - "[[GDPR - privacidad]]"
  - "[[Enumeración de puertos y servicios con Nmap]]"
  - "[[INDICE - Reconocimiento]]"
  - "[[PENETRATION-TESTER]]"
---

# OSINT y reconocimiento pasivo — Guía completa 🧰

> Recolectar información sin tocar el objetivo: la fase que más vale y menos ruido hace. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Pasivo significa cero paquetes al objetivo. Si estás leyendo datos públicos, no estás atacando, pero igual documentá la fuente y la fecha.

## 2. Instalación y primeros pasos

- `theHarvester`, `maltego` (opcional), `curl` y `jq`
- navegador con perfil aislado
- `.netrc` o variables de entorno para tokens de APIs públicas.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `theharvester -d dominio -b all` | correos y hosts |
| `whois dominio` | registro |
| `curl -s https://crt.sh/?q=%25.dominio` | certificados |
| `dig +short dominio` | IP pública |

## 4. Flujo de trabajo / ejemplo mínimo

1. Definí dominio y organización
2. Buscá certificados y DNS
3. Recolectá correos y perfiles
4. Cruzá con filtraciones públicas
5. Guardá fuente y fecha
6. Pasá a activo solo con lo encontrado.

## 5. Profundidad: qué pasa por dentro

La información útil no es la que más sorprende, sino la que reduce incertidumbre: tecnologías, correos, empleados, subdominios olvidados. Un buen OSINT alimenta el modelo de amenazas y evita escanear rangos enteros sin sentido.

## 6. Configuración avanzada y rendimiento

Automatizá con un script que escriba `osint/fecha.json` y genere un timeline; así podés repetir la búsqueda meses después y ver cambios.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "Tengo 500 correos" | datos sin contexto | filtrá por rol y dominio |
| " el subdominio no responde" | DNS obsoleto | verificá certificados y archived snapshots. |

## 8. Seguridad y buenas prácticas

No utilices datos personales más allá del alcance. Si aparece información sensible en una búsqueda pública, reportá su existencia sin copiar el contenido.

---

## 9. Ejercicios para dominarlo

1. Recolectá 5 subdominios de tu propio dominio
2. Documentá 3 fuentes con fecha
3. Explicá qué hipótesis cambió después del OSINT.

---

## 10. Relaciones

[[DNS y subdominios]] · [[Footprinting y reconocimiento activo]] · [[Modelo de amenazas y superficie de ataque]] · [[GDPR - privacidad]] · [[Enumeración de puertos y servicios con Nmap]] · [[INDICE - Reconocimiento]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Reconocimiento]]
