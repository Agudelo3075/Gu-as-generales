---
titulo: "Footprinting y reconocimiento activo"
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
  - "[[WAF]]"
  - "[[OSINT y reconocimiento pasivo]]"
  - "[[Enumeración de puertos y servicios con Nmap]]"
  - "[[Enumeración de usuarios y directorios]]"
  - "[[HTTP]]"
  - "[[HTTPS - TLS]]"
  - "[[INDICE - Reconocimiento]]"
  - "[[PENETRATION-TESTER]]"
---

# Footprinting y reconocimiento activo — Guía completa 🧰

> Confirmar contra el objetivo lo que el OSINT sugirió, midiendo el ruido que generás. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Activo significa enviar paquetes. Cada petición deja rastro en logs. Si tu RoE permite escaneo, hacelo de forma controlada y registrada.

## 2. Instalación y primeros pasos

- `nmap`, `curl`, `whatweb`, `wafw00f`
- `nmap --stylesheet` para reportes
- reloj sincronizado con `timedatectl`.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `ping -c 3 host` | disponibilidad ICMP |
| `curl -IL url` | redirecciones y cabeceras |
| `whatweb url` | stack tecnológico |
| `wafw00f url` | WAF detectado |

## 4. Flujo de trabajo / ejemplo mínimo

1. Validá que el host está en scope
2. Comprobá disponibilidad
3. Identificá tecnología y WAF
4. Ajustá velocidad del escaneo
5. Registrá hora y IP origen
6. Correlacioná con OSINT.

## 5. Profundidad: qué pasa por dentro

El reconocimiento activo confirma lo que el pasivo no puede: puertos abiertos, versiones reales y comportamiento del WAF. Es también la primera oportunidad de medir detección: si el cliente tiene logs, preguntá si vieron tu escaneo.

## 6. Configuración avanzada y rendimiento

Usá `-T2` o `-T3` en producción y `--max-retries 1` para no saturar; pedí permiso explícito antes de `-T4`.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El WAF bloqueó el escaneo" | firma agresiva | bajá ritmo y cambiá headers |
| "Resultados distintos por zona" | CDN o balanceador | probá resolviendo IP de origen y SNI correcto. |

## 8. Seguridad y buenas prácticas

Quedate en la ventana autorizada. Si el servicio es crítico, hacé una prueba de un solo puerto antes de barrer rangos.

---

## 9. Ejercicios para dominarlo

1. Compará resultados de `whatweb` con tu OSINT
2. Medí cuánto tarda un `-T2` frente a `-T3`
3. Escribí qué señal de detección generó tu escaneo.

---

## 10. Relaciones

[[WAF]] · [[OSINT y reconocimiento pasivo]] · [[Enumeración de puertos y servicios con Nmap]] · [[Enumeración de usuarios y directorios]] · [[HTTP]] · [[HTTPS - TLS]] · [[INDICE - Reconocimiento]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Reconocimiento]]
