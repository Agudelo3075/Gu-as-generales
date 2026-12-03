---
titulo: "Linux — escalada de privilegios paso a paso"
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
  - "[[Escalada de privilegios]]"
  - "[[Linux — usuarios, permisos y sudo]]"
  - "[[Linux — procesos, senales y systemd]]"
  - "[[Kubernetes RBAC y escape]]"
  - "[[Postexplotación y persistencia controlada]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Linux — escalada de privilegios paso a paso — Guía detallada 🧰

> Metodología de enumeración y escalada: de usuario limitado a root con evidencia y sin dejar rastro. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Escalar no es "tener root": es demostrar que el modelo de privilegios no se cumple. Cada técnica responde a un error concreto: un sudo mal restringido, un SUID con `-exec`, una credencial en un archivo de configuración, un servicio que escribe en una ruta controlable por vos.

Si no podés explicar por qué funcionó, no terminaste. El informe debe nombrar la causa, no solo el comando.

## 2. Base teórica

**Fases:** (1) identidad (`id`, `sudo -l`); (2) sistema (kernel, distro, arquitectura); (3) usuarios y grupos (`/etc/passwd`, `/etc/group`); (4) procesos y servicios (`ps auxf`, `systemctl`); (5) permisos (SUID, SGID, capabilities, ACLs, archivos escribibles); (6) programación (cron, timers); (7) secretos (configs, historial, `/proc/<pid>/environ`, logs); (8) red y contenedores.

**Vías clásicas:** `sudo` con binarios que permiten ejecutar comandos (GTFOBins); SUID explotable; capabilities excesivas; `cron` con script escribible; `PATH` hijacking; `LD_PRELOAD`; servicios con `root` y configuración editable; kernel exploits (último recurso, ruidoso).

**Enumeradores:** `linpeas`, `linux-smart-enumeration` aceleran, pero generan ruido y salida enorme: verificá todo manualmente antes de reportar.

**Regla de oro:** probá primero lo menos invasivo. Un `sudo -l` bien interpretado resuelve más casos que un exploit de kernel.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `id; sudo -l` | punto de partida |
| `uname -a; cat /etc/os-release` | kernel y distro |
| `cat /etc/passwd; getent group` | identidades |
| `ps auxf; systemctl list-units --type=service` | superficie |
| `find / -perm -4000 -type f 2>/dev/null` | SUID |
| `getcap -r / 2>/dev/null` | capabilities |
| `find / -xdev -writable 2>/dev/null` | escribibles |
| `crontab -l; ls -la /etc/cron*` | tareas |
| `systemctl list-timers` | timers |
| `grep -riE 'pass\|token\|secret' /etc /home 2>/dev/null \| head` | secretos (en lab) |
| `env; cat /proc/1/environ` | entorno |
| `linpeas.sh` | enumeración amplia |
| `pspy64` | procesos de otros usuarios sin root |

## 4. Flujo práctico en Kali

1. En tu VM vulnerable, entrá como usuario sin privilegios
2. Ejecutá las 8 fases de enumeración y guardá salida en `enum.txt`
3. Marcá con `***` cada dato sospechoso
4. Elegí la vía menos invasiva y ejecutala
5. Verificá con `id`
6. Escribí una ficha: causa, comando, evidencia, impacto y remediación
7. Revertí el cambio y confirmá que volviste al usuario original.

## 5. Profundidad: qué pasa por dentro

`sudo -l` con `(ALL) NOPASSWD: /usr/bin/find` es escalada porque `find` tiene `-exec`. Con `/usr/bin/nano` podés abrir `/etc/shadow` desde el editor. Con `/usr/bin/python` es directo. GTFOBins clasifica binarios por capacidades de lectura, ejecución y shell. La defensa es restringir argumentos con wildcards cuidados y nunca dar `NOPASSWD` a intérpretes.

Los SUID se explotan cuando el binario llama a `system()` con un PATH controlable, o permite escribir un archivo con contenido propio. No asumas que todo SUID es vulnerable: `passwd` y `sudo` son legítimos.

Las capabilities son más sutiles: `CAP_DAC_OVERRIDE` ignora permisos de lectura; `CAP_CHOWN` permite cambiar dueño; `CAP_SETUID` cambia identidad. `capsh --print` muestra las del proceso actual.

`cron` con un script escribible por el usuario es escalada guaranteed: el script corre como root cada minuto. Revisá `/etc/cron*`, `crontab -l` de otros usuarios (si podés) y `systemd timers`.

Los kernel exploits son la última opción: pueden tumbar la máquina y dejan rastro en logs. En un pentest profesional, un permiso mal configurado es un hallazgo mejor que un 0-day.

## 6. Configuración avanzada y rendimiento

En contenedores, "root" dentro del pod no es root del host salvo `privileged`, `hostPID`, `hostNetwork` o montajes de `/var/run/docker.sock`. Ver [[Kubernetes RBAC y escape]] y [[Docker]].

Si el sistema tiene SELinux o AppArmor activos (`getenforce`, `aa-status`), algunas vías se bloquean: documentalo como control que funcionó.

`pspy` permite observar procesos efímeros sin root: muy útil cuando un cron o un watchdog corre como root por segundos.

Llevá un diario de escalada con hora y comando: en el informe, la reproducibilidad es lo que distingue un hallazgo de una anécdota.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `linpeas muestra 50 vías` | ruido | verificá una por una y descartá con razón |
| `sudo -l pide contraseña` | politica global | buscá NOPASSWD específico o SUID |
| `kernel exploit falla` | versión incorrecta o mitigaciones | no insistas, buscá configuración |
| `escalé pero no puedo escribir` | filesystem ro o capabilities limitadas | buscá otra ruta |
| `perdí el acceso tras reiniciar` | cambio no persistente | documentalo y usá persistencia autorizada. |

## 8. Seguridad, legal y alcance

Escalar en un sistema del cliente sin permiso explícito es salirse del alcance: la RoE debe decir si se permite postexplotación. No crees usuarios admin ni cambies contraseñas para " facilitar" el trabajo. Si escalás, usá el acceso solo para demostrar el impacto y salí limpio.

---

## 9. Ejercicios

1. Enumerá tu VM con las 8 fases sin linpeas
2. Encontrá un sudo explotable y justificalo con GTFOBins
3. Encontrá un SUID y decidí si es legítimo
4. Configurá un cron escribible y demostrá la escalada
5. Escribí la ficha completa con causa, evidencia y remediación.

---

## 10. Relaciones

[[Escalada de privilegios]] · [[Linux — usuarios, permisos y sudo]] · [[Linux — procesos, senales y systemd]] · [[Kubernetes RBAC y escape]] · [[Postexplotación y persistencia controlada]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
