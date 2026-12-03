---
titulo: "Kali Linux — instalacion y configuracion profesional"
categoria:
  - "13. Penetration Tester — SO y redes profundo"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "so-y-redes-profundo"
  - "guia-completa"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Laboratorio legal y entorno aislado]]"
  - "[[Laboratorio de redes aislado]]"
  - "[[Kali Linux — herramientas por fase]]"
  - "[[Enumeración de puertos y servicios con Nmap]]"
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - SO y redes profundo]]"
---

# Kali Linux — instalacion y configuracion profesional — Guía detallada 🧰

> Distro ofensiva por defecto: cómo instalarla, endurecerla y dejarla lista para un pentest real. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Kali no es un sistema de uso diario: es un entorno de trabajo desechable y especializado. Viene con cientos de herramientas, pero eso no te hace pentester: el criterio, el alcance y la documentación los ponés vos. Tratala como una herramienta de laboratorio, no como tu laptop personal.

Desde 2020 Kali usa usuario no root por defecto (`kali`) y `sudo` con contraseña. Eso es una mejora de seguridad, no un estorbo: la mayoría de los comandos de escaneo pasivo no necesitan root, y los que sí (`nmap -sS`, `tcpdump`, `arpspoof`) se ejecutan con `sudo` puntual.

Alternativas: Parrot Security OS (muy similar), BlackArch (más paquetes, más pesado), o una distro cualquiera con `apt`/`pip` y las tools instaladas. Kali es el estándar por documentación y compatibilidad, no porque sea mágicamente mejor.

## 2. Base teórica

**Qué trae:** kernel Debian-based, repositorios propios, metapaquetes (`kali-linux-large`, `kali-linux-everything`), herramientas de reconocimiento, explotación, postexplotación, reversing, forense y wireless.

**Formatos de instalación:** (1) VM VirtualBox/VMware — recomendado para empezar; (2) WSL2 en Windows — útil para CLI, limitado para raw sockets, USB y Wi-Fi; (3) bare metal — solo si tenés un equipo dedicado; (4) USB persistente — portable, más lento; (5) Docker — para herramientas concretas, no para todo el flujo.

**Requisitos mínimos reales:** 2 GB RAM (4 GB cómodo, 8 GB si levantás varias VMs), 20-40 GB de disco (80 GB si instalás `everything`), 2 núcleos (4 mejor), virtualización activada en BIOS/UEFI (VT-x/AMD-V).

**Red:** en VM usá dos adaptadores: NAT para actualizar/salir a Internet, y `Host-only` o `Internal` para el laboratorio aislado. Nunca pongas la VM atacante en modo bridge en una red que no sea tuya.

**Usuario y contraseña por defecto:** `kali` / `kali` — cambiala apenas arranques con `passwd`.

**Root:** no habilites login directo como root. Usá `sudo` y, si un script lo exige, `sudo -i` solo en el laboratorio.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `passwd` | cambiar contraseña del usuario kali |
| `sudo apt update && sudo apt full-upgrade -y` | actualizar base y herramientas |
| `apt-cache search kali-linux` | ver metapaquetes |
| `sudo apt install kali-linux-large` | instalación amplia |
| `timedatectl set-timezone America/Argentina/Buenos_Aires` | reloj correcto para evidencia |
| `hostnamectl set-hostname kali-lab` | nombre identificable |
| `ip -br a` | ver interfaces |
| `sudo apt install virtualbox-guest-x11` | integración en VirtualBox (si aplica) |
| `grep -v '^#' /etc/apt/sources.list` | revisar repositorios |
| `sudo apt autoremove` | limpiar paquetes huérfanos |

## 4. Flujo práctico en Kali

1. Descargá la ISO oficial y verificá el checksum SHA256
2. Creá VM con 4 GB RAM, 60 GB disco y 2 adaptadores (NAT + Host-only)
3. Instalá con usuario `kali` y contraseña propia
4. Actualizá `apt` y reiniciá
5. Configurá zona horaria, teclado y `hostnamectl`
6. Instalá `kali-linux-large` si te falta alguna herramienta
7. Tomá snapshot "BASE-LIMPIA" antes de instalar nada más
8. Documentá versión con `cat /etc/os-release` y `uname -a` en tu `scope.md`.

## 5. Profundidad: qué pasa por dentro

El checksum importa más de lo que parece: una ISO modificada puede traer tools con backdoor. Verificá siempre con `sha256sum kali-linux-*.iso` contra la página oficial.

Los repositorios de Kali tienen tres ramas: `kali-rolling` (actualización continua, la que usás), `kali-last-snapshot` (congelada, útil para reproducir un ejercicio months después) y `kali-dev` (inestable, no la uses en cliente). Anotá la rama en el informe: un `nuclei` con plantillas de 2024 no da el mismo resultado que uno de 2026.

El reloj sincronizado no es cosmético: los logs del cliente, tus capturas y la firma de la evidencia deben coincidir en hora. Usá `systemd-timesyncd` o `chrony` y guardá el UTC en la evidencia.

Snapshots: tomá uno antes de cada fase (BASE, RECON, EXPLOIT, POST). Si rompés algo, volver al snapshot es más rápido que reinstalar y evita arrastrar contaminación de un intento anterior.

WSL2 es cómodo pero no sirve para todo: `nmap -sS`, `tcpdump`, monitor mode y USB requieren capabilities que WSL no da bien. Para redes y Wi-Fi, VM con adaptador host-only es superior.

## 6. Configuración avanzada y rendimiento

Cifrá el disco de la VM si guardás evidencia de clientes: LUKS al instalar o `cryptsetup` después. Un disco sin cifrar es una filtración esperando a ocurrir.

Separá perfiles: un usuario `kali` para trabajo de cliente (sin credenciales personales, sin navegador con sesiones) y otro para investigación/docencia. No mezcles cookies de Gmail con un pentest.

Usá `tmux` para sesiones persistentes y nombres de ventana por fase (`recon`, `web`, `post`): te evita perder el hilo cuando cortás la conexión.

Si trabajás con proxy corporativo, configurá `http_proxy`/`https_proxy` en el shell y en `apt` (`/etc/apt/apt.conf.d/01proxy`); si no, `apt update` y `curl` fallarán de formas confusas.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `apt update` da error de firma | reloj desincronizado o repo roto | `timedatectl`, `apt clean` y revisar `sources.list` |
| `nmap -sS` dice "permission denied" | falta root | `sudo nmap -sS` |
| la VM no ve la red del lab | adaptador en NAT en vez de Host-only | `ip -br a` y cambiar el adaptador |
| `Wi-Fi no entra en monitor mode` | chipset/VM sin passthrough | usar adapter USB compatible (Alfa AWUS036) o equipo dedicado. |

## 8. Seguridad, legal y alcance

Kali está pensada para pruebas autorizadas. Muchas herramientas pueden tumbar servicios o dejar rastro. No la conectes a una red ajena "para ver qué pasa": eso es una prueba sin RoE y puede ser delito. Guardá la evidencia cifrada y eliminá cuentas temporales al cerrar el proyecto.

---

## 9. Ejercicios

1. Instalá Kali en VM con los dos adaptadores y verificá `ip -br a`
2. Actualizá y documentá `uname -a` y versión de `nmap`
3. Tomá snapshot BASE-LIMPIA y restaurá una vez para probar
4. Cambiá contraseña y deshabilitá login root
5. Explicá por qué `kali-rolling` y `kali-last-snapshot` cambian tus resultados.

---

## 10. Relaciones

[[Laboratorio legal y entorno aislado]] · [[Laboratorio de redes aislado]] · [[Kali Linux — herramientas por fase]] · [[Enumeración de puertos y servicios con Nmap]] · [[PENETRATION-TESTER]] · [[INDICE - SO y redes profundo]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
