---
titulo: "Enumeración de puertos y servicios con Nmap"
categoria:
  - "13. Penetration Tester — Reconocimiento"
tags:
  - "mapa-tecnologico"
  - "nivel-entender"
  - "pentest"
  - "01-reconocimiento"
  - "guia-completa"
nivel: entender
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Footprinting y reconocimiento activo]]"
  - "[[CVE, CVSS y priorización]]"
  - "[[DNS y subdominios]]"
  - "[[Enumeración de usuarios y directorios]]"
  - "[[Laboratorio legal y entorno aislado]]"
  - "[[INDICE - Reconocimiento]]"
  - "[[PENETRATION-TESTER]]"
---

# Enumeración de puertos y servicios con Nmap — Guía completa 🧰

> Convertir una lista de IPs en una lista de superficies atacables con versiones y evidencia. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Nmap no es un botón mágico: cada bandera responde una pregunta. Escanear todo con `-A` es ruidoso y a veces contraproducente.

## 2. Instalación y primeros pasos

- `sudo apt install nmap`
- `sudo nmap -sS` requiere root
- `nmap -sT` funciona sin root
- `nmap --script-help <script>` para entender scripts antes de usarlos.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `nmap -sS -p- target` | todos los puertos TCP |
| `nmap -sV -p 80,443 target` | versiones |
| `nmap -sU --top-ports 100 target` | UDP común |
| `nmap -O target` | SO |
| `nmap -Pn` | sin ping |

## 4. Flujo de trabajo / ejemplo mínimo

1. Confirmá scope
2. Descubrí hosts vivos
3. Barré puertos
4. Fingerprinteá servicios
5. Correlacioná versiones con CVEs
6. Guardá `nmap -oA` como evidencia.

## 5. Profundidad: qué pasa por dentro

`-sS` es sigiloso pero necesita root; `-sT` completa la conexión y es más visible; `-sV` cambia el banner y puede romper servicios frágiles. En UDP, asumí pérdida de paquetes y tiempos largos. Usá `--open` para filtrar ruido.

## 6. Configuración avanzada y rendimiento

Guardá siempre los tres formatos con `-oA nombre` y versioná `nmap --version` en el informe. Un escaneo sin versión de herramienta no es reproducible.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "Todos los puertos filtrados" | firewall o host muerto | probá `-Pn` y `ping` |
| "Nmap muy lento" | many closed ports | usá `--top-ports` y `-T3`. |

## 8. Seguridad y buenas prácticas

En producción, evitá scripts intrusivos (`-sC` agresivos, `http-sql-injection`) salvo permiso. Un `-sV` mal calibrado puede tumbar un servicio antiguo.

---

## 9. Ejercicios para dominarlo

1. Escaneá tu VM con `-sS -sV -oA`
2. Explicá la diferencia entre `-sS` y `-sT`
3. Correlacioná una versión con una CVE pública real.

---

## 10. Relaciones

[[Footprinting y reconocimiento activo]] · [[CVE, CVSS y priorización]] · [[DNS y subdominios]] · [[Enumeración de usuarios y directorios]] · [[Laboratorio legal y entorno aislado]] · [[INDICE - Reconocimiento]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Reconocimiento]]
