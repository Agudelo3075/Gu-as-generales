---
titulo: "Laboratorio legal y entorno aislado"
categoria:
  - "13. Penetration Tester — Fundamentos y etica"
tags:
  - "mapa-tecnologico"
  - "nivel-conocer"
  - "pentest"
  - "00-fundamentos-y-etica"
  - "guia-completa"
nivel: conocer
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Docker]]"
  - "[[Telecomunicaciones y redes]]"
  - "[[Linux y Windows para pentester]]"
  - "[[Captura y análisis de tráfico]]"
  - "[[Laboratorio personal y plataformas de práctica]]"
  - "[[INDICE - Fundamentos y etica]]"
  - "[[PENETRATION-TESTER]]"
---

# Laboratorio legal y entorno aislado — Guía completa 🧰

> Tu espacio para equivocarte sin tocar sistemas de terceros ni contaminar tu máquina de trabajo. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Todo pentester serio tiene un laboratorio. Aprendé con VMs desechables, snapshots y una red interna: la repetibilidad es parte del oficio.

## 2. Instalación y primeros pasos

- `virtualbox` o `virt-manager`
- `vagrant up`
- `docker-compose up -d` para servicios vulnerables
- `snapper` o snapshots de VM antes de cada prueba.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `vagrant up` | levanta VM |
| `virsh snapshot-create-as <vm> limpio` | punto de restauración |
| `docker compose down -v` | limpia volúmenes |
| `tcpdump -i vboxnet0` | tráfico del lab |

## 4. Flujo de trabajo / ejemplo mínimo

1. Creá red interna aislada
2. Instalá VM atacante y víctima
3. Tomá snapshot limpio
4. Ejecutá la práctica
5. Restaurá
6. Anotá qué cambió respecto al intento anterior.

## 5. Profundidad: qué pasa por dentro

Usá imágenes de marca registrada con fines de práctica en tu propia red. Nunca expongas el laboratorio a Internet con credenciales por defecto. Separate red de gestión, red de ataque y red de víctimas cuando practiques pivoting.

## 6. Configuración avanzada y rendimiento

Automatizá el reset con un script que reconstruya el lab desde cero en menos de 5 minutos; así cada ejercicio es reproducible.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| "La VM se quedó colgada" | snapshot inexistente | tomá snapshot antes de cada cambio |
| "Mi IP real aparece en el log" | interfaz equivocada | verificá `ip a` y aislando la red. |

## 8. Seguridad y buenas prácticas

El laboratorio también se cierra: borrá tokens, desactivá servicios y no lo dejes corriendo permanentemente.

---

## 9. Ejercicios para dominarlo

1. Montá un lab con una VM atacante y una víctima
2. Documentá el comando exacto de reset
3. Practicá 3 veces el mismo escenario y compará los tiempos.

---

## 10. Relaciones

[[Docker]] · [[Telecomunicaciones y redes]] · [[Linux y Windows para pentester]] · [[Captura y análisis de tráfico]] · [[Laboratorio personal y plataformas de práctica]] · [[INDICE - Fundamentos y etica]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Fundamentos y etica]]
