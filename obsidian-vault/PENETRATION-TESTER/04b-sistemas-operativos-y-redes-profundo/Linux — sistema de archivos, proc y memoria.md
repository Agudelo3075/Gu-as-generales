---
titulo: "Linux — sistema de archivos, proc y memoria"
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
  - "[[Linux — procesos, senales y systemd]]"
  - "[[Linux — redes y firewall nativo]]"
  - "[[Docker]]"
  - "[[Volúmenes]]"
  - "[[Reversing fundamentos y ensamblador]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Linux — sistema de archivos, proc y memoria — Guía detallada 🧰

> Inodos, montajes, ext4, /proc, /sys, swap, memoria virtual y bibliotecas compartidas. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

"Todo es archivo" en Linux es literal: dispositivos, sockets y memoria se exponen como rutas. Cuando sabés navegar `/proc`, `/sys` y `/dev`, el sistema deja de ser una caja negra. Y cuando entendés cómo se organiza la memoria, entendés por qué un desbordamiento cambia el flujo de un programa.

En pentest, el sistema de archivos es superficie: rutas escribibles, montajes con `noexec`, secretos en configuración y archivos temporales predecibles.

## 2. Base teórica

**Estructura:** `/` raíz; `/bin`, `/sbin` binarios; `/etc` configuración; `/home` usuarios; `/var` datos y logs; `/tmp` temporales (sticky, a veces `noexec`); `/dev` dispositivos; `/proc` y `/sys` pseudo-filesystems; `/usr` programas; `/opt` software de terceros.

**Inodos:** cada archivo es un inodo con metadatos; el nombre es solo una entrada de directorio. `ls -i`, `stat`, `df -i` (agotar inodos también rompe el sistema). Los enlaces duros comparten inodo; los simbólicos apuntan a otra ruta.

**Montajes:** `mount` muestra opciones: `ro`, `rw`, `nosuid`, `nodev`, `noexec`. Un `/tmp` con `noexec` y `nosuid` frena muchas cadenas de escalada. `findmnt` y `/proc/mounts`.

**Memoria:** cada proceso tiene espacio de usuario (texto, datos, heap, stack) y espacio de kernel. La MMU traduce direcciones virtuales a físicas con page tables. `free -h`, `vmstat`, `/proc/meminfo`, `/proc/<pid>/maps`.

**Swap:** extensión de RAM en disco; `swapon`, `/proc/swaps`.

**Bibliotecas:** `ldd binario` muestra dependencias; `LD_LIBRARY_PATH` puede redirigir la carga (riesgo si es escribible); `ldconfig -p` lista caché.

**OverlayFS:** base deDocker y contenedores; una capa superior oculta la inferior, explicando por qué un archivo "desaparece" al montar un volumen.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `df -h` / `df -i` | espacio e inodos |
| `du -sh dir` | tamaño de directorio |
| `ls -i` | inodo |
| `stat archivo` | metadatos completos |
| `findmnt` | montajes y opciones |
| `mount \| grep noexec` | montajes restringidos |
| `cat /proc/mounts` | montajes del kernel |
| `cat /proc/meminfo` | memoria |
| `free -h` | resumen |
| `pmap <pid>` | mapas de memoria |
| `cat /proc/<pid>/maps` | regiones |
| `ldd binario` | librerías |
| `ldconfig -p \| grep libc` | caché de librerías |
| `readlink -f ruta` | ruta real |
| `find / -xdev -writable 2>/dev/null` | rutas escribibles |
| `debugfs` | inspeccionar ext4 (lab) |

## 4. Flujo práctico en Kali

1. Creá un archivo, mirá su inodo con `stat` y hacé un hardlink
2. verificá que comparten inodo
3. Montá un tmpfs en `/tmp/lab` con `-o noexec,nosuid` y probá ejecutar un script
4. Inspeccioná `/proc/self/maps` y explicá cada región
5. Usá `ldd` sobre `ls` y `curl`
6. Buscá archivos escribibles con `find -writable` y clasificalos por riesgo
7. Restaurá el montaje y limpiá.

## 5. Profundidad: qué pasa por dentro

Un hardlink no se puede crear entre filesystems distintos y no apunta a directorios; un symlink sí puede estar roto. En escalada, un symlink en `/tmp` puede redirigir un archivo que un proceso root escribe (ataque de symlink). Por eso `/tmp` lleva sticky bit y muchas distros lo montan con `nosuid,noexec`.

Los montajes con `noexec` frenan scripts directos, pero no frenan `bash script.sh` ni intérpretes (`python`, `perl`): no es una barrera absoluta. Documentalo como defensa en profundidad, no como solución.

`/proc/<pid>/maps` muestra regiones con permisos `r-xp`, `rw-p` y la librería asociada. En exploit development, buscar segmentos ejecutables y escribibles es el primer paso; las mitigaciones NX/ASLR existen para eso.

`LD_PRELOAD` permite inyectar una librería en un proceso; es legítimo para debugging y peligroso si un servicio root respeta variables de entorno controladas por el usuario.

OverlayFS explica el comportamiento de Docker: los cambios de una capa no tocan la imagen base. En forense de contenedores, mirar la capa correcta importa.

## 6. Configuración avanzada y rendimiento

Usá `debugfs` y `e2fsck -n` para inspeccionar un filesystem sin montarlo si vas a hacer forense: montarlo puede cambiar timestamps.

En memoria, `vm.swappiness` controla cuánto se usa swap; en servidores con secretos en memoria, swap es un riesgo (por eso se cifra o se desactiva).

Los archivos eliminados siguen en `/proc/<pid>/fd` mientras algún proceso los tenga abiertos: `lsof +L1` los encuentra. Es una técnica forense clásica.

`stat` muestra `Birth time` si el filesystem lo soporta: útil en investigación, no siempre disponible en ext4 antiguo.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `df` dice lleno pero `du` no | inodos agotados o archivos borrados abiertos | `df -i` y `lsof +L1` |
| `noexec no deja ejecutar` | montaje restrictivo | invocar intérprete (`bash script.sh`) |
| `ldd muestra "not found"` | librería faltante o LD_LIBRARY_PATH | `ldconfig -p` |
| `Permission denied al escribir` | directorio sin `w` o filesystem ro | `mount | grep ro` |
| `pmap no disponible` | paquete procps incompleto | `apt install procps`. |

## 8. Seguridad, legal y alcance

Montar filesystems o cambiar montajes en un sistema del cliente modifica su configuración: evitalo salvo autorización. Leer `/proc/<pid>/fd` de procesos ajenos puede exponer secretos; documentá la exposición sin copiar contenido.

---

## 9. Ejercicios

1. Explicá la diferencia entre hardlink y symlink con `stat`
2. Montá un tmpfs con `noexec` y probá dos formas de ejecutar un script
3. Interpretá 4 regiones de `/proc/self/maps`
4. Encontrá un archivo borrado aún abierto con `lsof +L1`
5. Explicá por qué OverlayFS importa en contenedores.

---

## 10. Relaciones

[[Linux — procesos, senales y systemd]] · [[Linux — redes y firewall nativo]] · [[Docker]] · [[Volúmenes]] · [[Reversing fundamentos y ensamblador]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
