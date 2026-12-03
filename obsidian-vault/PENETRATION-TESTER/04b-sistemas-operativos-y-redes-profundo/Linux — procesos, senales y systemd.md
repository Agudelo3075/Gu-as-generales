---
titulo: "Linux — procesos, senales y systemd"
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
  - "[[Linux — usuarios, permisos y sudo]]"
  - "[[Linux — escalada de privilegios paso a paso]]"
  - "[[Reversing fundamentos y ensamblador]]"
  - "[[Proceso]]"
  - "[[Hilo]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Linux — procesos, senales y systemd — Guía detallada 🧰

> Cómo piensa el kernel: PID 1, fork/exec, hilos, señales, systemd, cgroups y namespaces. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Un proceso no es solo "un programa corriendo": es un contenedor de memoria, permisos, descriptores de archivo y una identidad. Cuando entendés eso, `ps`, `strace` y `systemctl` dejan de ser comandos y empiezan a ser una radiografía del sistema.

En postexplotación, saber qué corre, con qué usuario y desde dónde vale más que cualquier herramienta automática.

## 2. Base teórica

**Ciclo de vida:** `fork()` crea un hijo copiando la tabla de procesos; `exec()` reemplaza la imagen con otro programa; el padre recoge el estado con `wait()`. PID 1 es el init (`systemd` en la mayoría de las distros) y adopta huérfanos.

**Estados:** R (running), S (sleeping interrumpible), D (sleeping ininterrumpible, típico en I/O), T (detenido), Z (zombie, terminado pero no recolectado).

**Hilos:** `clone()` comparte memoria; `ps -eLf` los muestra; `/proc/<pid>/task/`.

**Señales:** `SIGTERM` (15) pide terminar, `SIGKILL` (9) no se puede capturar, `SIGHUP` (1) recarga configuración, `SIGINT` (2) es Ctrl+C, `SIGSTOP`/`SIGCONT` pausan y reanudan. `kill -l` lista todas.

**systemd:** unidades `.service`, `.timer`, `.socket`, `.target`. `systemctl status`, `systemctl list-units`, `journalctl -u`. Los timers reemplazan cron en muchas distros.

**/proc:** pseudo-filesystem con información del kernel: `/proc/<pid>/cmdline`, `/proc/<pid>/environ`, `/proc/<pid>/fd`, `/proc/<pid>/maps`, `/proc/net/tcp`.

**cgroups y namespaces:** son la base de los contenedores: limitan recursos y aíslan vistas (PID, mount, network, user, IPC, UTS).

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `ps auxf` | árbol de procesos con usuario |
| `ps -eLf` | hilos |
| `top` / `htop` | uso en vivo |
| `pstree -p` | jerarquía |
| `kill -l` | lista de señales |
| `kill -TERM <pid>` | terminar limpio |
| `kill -9 <pid>` | forzar |
| `systemctl status servicio` | estado |
| `systemctl list-timers` | tareas programadas |
| `journalctl -u servicio -f` | logs en vivo |
| `cat /proc/<pid>/cmdline` | línea de comandos |
| `cat /proc/<pid>/environ` | entorno (puede tener secretos) |
| `ls -l /proc/<pid>/fd` | archivos abiertos |
| `strace -f -p <pid>` | syscalls en vivo |
| `lsof -p <pid>` | descriptores abiertos |
| `pgrep -a python` | buscar por nombre |

## 4. Flujo práctico en Kali

1. Levantá `python3 -m http.server 8000 &` en tu lab
2. Encontrá el PID con `pgrep -a python` y mirá `/proc/<pid>/`
3. Enviá `SIGSTOP`, verificá estado `T`, y luego `SIGCONT`
4. Usá `strace -f -e trace=network` contra un `curl`
5. Creá un servicio systemd de prueba con un script que escriba en `/tmp` y mirá `journalctl`
6. Matá el proceso con `SIGTERM` y explicá por qué `SIGKILL` es último recurso.

## 5. Profundidad: qué pasa por dentro

`/proc/<pid>/environ` es oro en pentest: muchos servicios reciben secretos por variables de entorno (`DATABASE_URL`, `AWS_SECRET_ACCESS_KEY`). Leerlo requiere el mismo UID o root. Documentá la exposición sin copiar el secreto.

Los procesos en estado `D` no responden ni a `SIGKILL`: están esperando I/O del kernel. Si ves muchos, hay un problema de disco o NFS.

`systemd` tiene `ProtectSystem`, `NoNewPrivileges`, `PrivateTmp` y `ProtectHome`: directivas que reducen el impacto de un servicio comprometido. Revisarlas en caja blanca es parte del hardening.

Los timers y los `cron` son caminos de persistencia: un atacante con escritura en `/etc/systemd/system/` puede añadir un servicio que arranque en cada boot. En postexplotación, enumerá `systemctl list-unit-files --state=enabled`.

`strace` muestra syscalls, no intenciones: saber interpretar `openat`, `connect`, `execve` te permite entender un binario desconocido sin reversearlo por completo.

## 6. Configuración avanzada y rendimiento

`cgroups v2` limita CPU, memoria e I/O por servicio: `systemd-run --scope -p MemoryMax=100M`. En contenedores, esos límites son los que evitan que un proceso mate al host.

Los namespaces explican por qué `ps` dentro de un contenedor solo ve los procesos del contenedor: `unshare -p -f --mount-proc bash` te deja experimentar.

En modo `NoNewPrivileges=yes`, un binario SUID dentro del servicio no puede escalar: es una defensa concreta contra los trucos de SUID.

Para forense, `/proc/<pid>/maps` y `/proc/<pid>/fd` capturan el estado en el momento; guardalos antes de matar un proceso sospechoso.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `ps no muestra el proceso` | otro usuario o namespace | `sudo ps auxf` o entrar al namespace |
| `SIGKILL no funciona` | estado D o zombie | revisá `ps -o stat` |
| `systemctl status dice failed` | dependencia rota | `journalctl -xe` |
| `strace: ptrace operation not permitted` | ptrace restringido | `sudo` o `sysctl kernel.yama.ptrace_scope=0` en lab |
| `journalctl vacío` | servicio sin logging | revisar `StandardOutput`. |

## 8. Seguridad, legal y alcance

Enviar señales a procesos del cliente puede tumbar servicios. `SIGKILL` sobre una base de datos puede corromperla: siempre `SIGTERM` primero y con ventana acordada. Leer `/proc/<pid>/environ` de un proceso ajeno es acceso a secretos: documentalo, no lo explotes.

---

## 9. Ejercicios

1. Explicá con `ps` la diferencia entre `S` y `D`
2. Detené y reanudá un proceso con señales
3. Encontrá una variable sensible en `/proc/<pid>/environ` de tu lab
4. Creá un servicio systemd con `NoNewPrivileges=yes` y comprobá el efecto
5. Usá `strace` para ver qué archivos abre `curl`.

---

## 10. Relaciones

[[Linux — usuarios, permisos y sudo]] · [[Linux — escalada de privilegios paso a paso]] · [[Reversing fundamentos y ensamblador]] · [[Proceso]] · [[Hilo]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
