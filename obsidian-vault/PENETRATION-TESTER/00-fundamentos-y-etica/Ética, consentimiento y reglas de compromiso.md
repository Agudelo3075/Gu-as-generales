---
titulo: "Ética, consentimiento y reglas de compromiso"
categoria:
  - "13. Penetration Tester — Fundamentos y etica"
tags:
  - "mapa-tecnologico"
  - "nivel-conocer"
  - "pentest"
  - "00-fundamentos-y-etica"
  - "guia-completa"
nivel: conocer
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Principio de menor privilegio]]"
  - "[[GDPR - privacidad]]"
  - "[[Auditoría]]"
  - "[[Rol del Penetration Tester]]"
  - "[[Triaje de falsos positivos]]"
  - "[[Comunicación con el cliente y seguimiento]]"
  - "[[INDICE - Fundamentos y etica]]"
  - "[[PENETRATION-TESTER]]"
---

# Ética, consentimiento y reglas de compromiso — Guía completa 🧰

> El documento que separa un pentest legal de un delito: quién autoriza, qué se toca y cuándo parar. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Sin consentimiento escrito no hay pentest. La curiosidad no es autorización. Tus reglas de compromiso son un contrato técnico y legal a la vez.

## 2. Instalación y primeros pasos

- Plantilla de RoE en el repo
- `date -u` para horarios UTC
- `sha256sum evidencia.png` para sellar cada captura
- canal de escalado definido con el cliente.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `scope` | dominios, IPs y apps permitidas |
| `exclusiones` | sistemas prohibidos |
| `ventana` | fechas y horarios |
| `stop` | condiciones de parada |
| `contacto` | persona a llamar |

## 4. Flujo de trabajo / ejemplo mínimo

1. Identificá al autorizado
2. Escribí alcance y exclusiones
3. Acordá ventana y ventanas de mantenimiento
4. Definí qué es ruido y qué es incidente
5. Firmá
6. Revisá cada día que el scope siga vigente.

## 5. Profundidad: qué pasa por dentro

Una RoE buena responde: qué, cuándo, desde dónde, con qué técnica, quién responde y qué hacer si se encuentra información sensible. El "rule of engagement" también cubre ingeniería social y pruebas físicas; si no están autorizadas, no las hagas.

## 6. Configuración avanzada y rendimiento

Ajustá siempre la técnica al contexto real: versión del sistema, controles compensantes y alcance firmado. Una técnica que funcionó en el laboratorio no es automáticamente válida en producción. Registrá la configuración exacta en el índice [[INDICE - Fundamentos y etica]].

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "Solo era un test" | falta de autorización escrita | pará y pedí confirmación |
| "El escaneo tumbló producción" | falta de ventana | limitá ritmo y usa entorno de staging |
| "Encontré datos de clientes reales" | exposición | no los copies, reportá el hallazgo. |

## 8. Seguridad y buenas prácticas

Aplicá el principio de menor privilegio también a tus herramientas. Nunca exfiltries datos reales como prueba: bastan capturas redactadas y hashes.

---

## 9. Ejercicios para dominarlo

1. Escribí una RoE con 5 exclusiones
2. Simulá un incidente y documentá el protocolo de parada
3. Revisá una RoE de ejemplo y marcá 3 ambigüedades.

---

## 10. Relaciones

[[Principio de menor privilegio]] · [[GDPR - privacidad]] · [[Auditoría]] · [[Rol del Penetration Tester]] · [[Triaje de falsos positivos]] · [[Comunicación con el cliente y seguimiento]] · [[INDICE - Fundamentos y etica]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Fundamentos y etica]]
