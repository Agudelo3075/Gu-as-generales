---
titulo: "Permisos clásicos y avanzados: rwx, chmod/chown/chgrp/umask, SUID/SGID/Sticky, capabilities (getcap/setcap), ACLs (getfacl/setfacl)"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Sistema de archivos"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Permisos clásicos y avanzados: rwx, chmod/chown/chgrp/umask, SUID/SGID/Sticky, capabilities (getcap/setcap), ACLs (getfacl/setfacl) — Guía exhaustiva 🧰

> Sistema de archivos. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En Linux ofensivo, permisos clásicos y avanzados: rwx, chmod/chown/chgrp/umask, suid/sgid/sticky, capabilities (getcap/setcap), acls (getfacl/setfacl) es la base para enumerar, escalar y persistir. El pentester entiende el kernel, el FS, los permisos y los procesos como superficies de ataque, no como abstracciones.

Cada comando en Kali revela información que el defensor no monitoriza: capabilities olvidadas, SUID legítimos abusables, cron jobs root con wildcards, LD_PRELOAD en servicios. La mentalidad es: enumerar todo, validar cada hallazgo con evidencia, documentar la cadena de explotación.

## 2. Base teórica

Fundamentos de permisos clásicos y avanzados: rwx, chmod/chown/chgrp/umask, suid/sgid/sticky, capabilities (getcap/setcap), acls (getfacl/setfacl): kernel, syscalls, FS, permisos, shells, procesos, systemd, logs.

Diferencias entre distros (Debian/Ubuntu vs RHEL/Fedora vs Arch) en paths, systemd, package managers.

Herramientas Kali: strace, ltrace, lsmod, modprobe, find, getcap/setcap, getfacl/setfacl, sudo -l, linpeas, pspy, pwncat.

Escalada: sudo NOPASSWD, SUID/SGID, capabilities, cron root, PATH hijacking, LD_PRELOAD, kernel exploits (DirtyCow, DirtyPipe, etc.).

Persistencia: SSH authorized_keys, cron, systemd, .bashrc/.profile, cuentas/grupos, PAM.

Evidencia: output comandos, timestamps, hashes, cadenas de explotación reproducibles.

Legal: solo en lab aislado o con RoE firmado; no tocar /etc/shadow real sin autorización.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `uname -a` | kernel y arch |
| `cat /proc/version` | detalles kernel |
| `lsmod` | modulos cargados |
| `strace -f -e trace=network,process,file cmd` | syscalls |
| `ltrace -f cmd` | lib calls |
| `find / -perm -4000 2>/dev/null` | SUID |
| `find / -perm -2000 2>/dev/null` | SGID |
| `getcap -r / 2>/dev/null` | capabilities |
| `sudo -l` | reglas sudo |
| `crontab -l; ls /etc/cron* /var/spool/cron/crontabs/` | cron |
| `systemctl list-unit-files --state=enabled` | services |
| `journalctl -xe` | logs |
| `ss -tuln` | puertos |
| `ip a; ip r` | red |
| `cat /etc/passwd; cat /etc/group` | usuarios/grupos |

## 4. Flujo práctico en Kali

1. Snapshot limpio de Kali/VM objetivo
2. Enumeración sistemática: kernel, usuarios, red, procesos, servicios, cron, SUID, caps, sudo
3. Priorizar vectores por facilidad/impacto (GTFOBins para SUID/sudo/caps)
4. Explotación controlada en lab
5. Validar root shell y documentar cadena
6. Probar persistencia (SSH key, systemd, cron)
7. Limpiar y restaurar snapshot
8. Reporte con comandos, output, hashes.

## 5. Profundidad: qué pasa por dentro

El kernel expone syscalls (execve, open, read, write, socket, clone, ptrace) que strace/ltrace revelan. Namespaces (PID, NET, MNT, UTS, IPC, USER) y cgroups (CPU, mem, I/O) son la base de contenedores; escapes (CVE-2022-0847 DirtyPipe, CVE-2021-3493, CVE-2019-5736 runc) rompen el aislamiento. El FS (/proc, /sys) expone estado del kernel en tiempo real. Permisos: SUID/SGID/Sticky son bits en inode; capabilities (cap_setuid, cap_dac_read_search, cap_net_raw) dividen root. ACLs extienden rwx. Systemd gestiona servicios, timers, sockets; unit files en /etc/systemd/system, /lib/systemd/system. Logs en /var/log (auth.log, syslog) y journalctl (persistente con Storage=persistent).

## 6. Configuración avanzada y rendimiento

Hardening: `chattr +i` en archivos críticos; `mount -o remount,nosuid,noexec,nodev /tmp`; `sysctl kernel.yama.ptrace_scope=1`; `systemd-analyze security` para servicios; `apparmor`/`selinux` en enforce; `auditd` reglas para execve, openat. Monitoreo: `auditbeat`, `falco`, `sysmon` para Linux. Detección de privesc: `pspy` para cron, `linpeas.sh` automatizado, `GTFOBins` actualizado. Kernel: `kptr_restrict=2`, `dmesg_restrict=1`, `modules_disabled=1` tras carga.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| SUID binary no ejecuta root | nosuid mount, capability faltante, binary parcheado | `mount \| grep nosuid`, `getcap binary`, `strings binary` |
| sudo -l sin salida | sin reglas, sudoers corrupto, LDAP sudoers | `cat /etc/sudoers`, `ldapsearch` |
| Cron root no dispara | sintaxis crontab, PATH vacío, script sin exec | `crontab -u root -l`, `cat /etc/crontab` |
| Capability no funciona | kernel < 5.8 sin ambient caps, binary sin cap_effective | `getcap binary`, `capsh --decode` |
| LD_PRELOAD ignorado | setuid binary, secure-getenv | `cat /proc/sys/kernel/yama/ptrace_scope` |
| Kernel exploit falla | versión parcheada, KPTI, SMAP/SMEP | `uname -r`, `cat /proc/cpuinfo` |
| Persistencia SSH falla | AuthorizedKeysFile distinto, PermitRootLogin no, PubkeyAuthentication no | `sshd -T \| grep -i authorized` |
| Systemd service no inicia | ExecStart path, User=, permissions | `systemctl status unit`, `journalctl -u unit`. |

## 8. Seguridad, legal y alcance

Solo lab aislado o RoE firmado. No extraer /etc/shadow real sin autorización. Evidencia: comandos, output, timestamps, hashes. Cadena reproducible. Limpieza tras prueba. Reporte con impacto y remediación.

---

## 9. Ejercicios

1. Enumerar SUID/SGID/caps/sudo/cron en lab y mapear a GTFOBins
2. Explotar sudo NOPASSWD con GTFOBin (ej. find, vim, awk)
3. Crear capability cap_setuid+ep en /bin/bash y probar
4. Escribir cron root con wildcard y explotar PATH hijacking
5. Compilar DirtyPipe (CVE-2022-0847) en kernel vulnerable y validar
6. Instalar SSH key, systemd service, cron para persistencia y verificar tras reboot
7. Ejecutar linpeas/pspy y comparar hallazgos manuales vs automatizados.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - SO y redes profundo]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
