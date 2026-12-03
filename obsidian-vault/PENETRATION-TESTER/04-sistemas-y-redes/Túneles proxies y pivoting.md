---
titulo: "Túneles proxies y pivoting"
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
  - "[[Telecomunicaciones y redes]]"
  - "[[Security Groups]]"
  - "[[NACL]]"
  - "[[Escalada de privilegios]]"
  - "[[ARP spoofing y MitM en laboratorio]]"
  - "[[INDICE - Sistemas y redes]]"
  - "[[PENETRATION-TESTER]]"
---

# Túneles proxies y pivoting — Guía completa 🧰

> Llegar a redes internas usando la primera comprometida como punto de apoyo. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

El pivoting es la parte donde la paciencia vale más que el exploit. Cada salto aumenta el riesgo de ruido y de salir del alcance.

## 2. Instalación y primeros pasos

- `ssh -L` y `ssh -R`, `socat`, `chisel`, `proxychains`
- `ssh -N` para túnel sin shell
- un host puente en tu laboratorio.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `ssh -L 8080:interno:80 user@bastion` | túnel local |
| `ssh -R 9000:localhost:4444 user@bastion` | túnel remoto |
| `proxychains nmap -sT 10.0.0.5` | escanear vía proxy |
| `socat TCP-LISTEN:4444,fork TCP:host:80` | reenvío |

## 4. Flujo de trabajo / ejemplo mínimo

1. Confirmá qué redes están en alcance
2. Establecé túnel mínimo
3. Verificá conectividad con `curl`
4. Escaneá solo lo permitido
5. Registrá cada salto
6. Cerrá túneles al finalizar.

## 5. Profundidad: qué pasa por dentro

`-L` trae un servicio remoto a tu máquina; `-R` saca un servicio local a la red remota. `proxychains` con `-sT` funciona donde `-sS` no, porque la conexión la hace el proxy. Ver [[Security Groups]], [[NACL]] y [[Telecomunicaciones y redes]].

## 6. Configuración avanzada y rendimiento

En entornos con [[WAF]] e inspección, un túnel DNS o HTTPS puede pasar desapercibido; documentalo como técnica, no como recomendación permanente.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "El túnel no conecta" | `GatewayPorts` desactivado | usá `-R 127.0.0.1:...` |
| "Nmap no responde" | SYN vía proxy | usá `-sT` y `-Pn`. |

## 8. Seguridad y buenas prácticas

Cerrá todos los túneles y proxies al terminar una sesión. Un `ssh -R` olvidado es una puerta abierta.

---

## 9. Ejercicios para dominarlo

1. Hacé un túnel `-L` a un servicio interno del lab
2. Escaneá vía `proxychains`
3. Dibujá el diagrama de saltos.

---

## 10. Relaciones

[[Telecomunicaciones y redes]] · [[Security Groups]] · [[NACL]] · [[Escalada de privilegios]] · [[ARP spoofing y MitM en laboratorio]] · [[INDICE - Sistemas y redes]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Sistemas y redes]]
