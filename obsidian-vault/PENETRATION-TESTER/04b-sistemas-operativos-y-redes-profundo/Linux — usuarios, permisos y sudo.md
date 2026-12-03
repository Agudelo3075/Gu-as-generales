---
titulo: "Linux — usuarios, permisos y sudo"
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
  - "[[Linux y Windows para pentester]]"
  - "[[Linux — escalada de privilegios paso a paso]]"
  - "[[Linux — procesos, senales y systemd]]"
  - "[[Principio de menor privilegio]]"
  - "[[Escalada de privilegios]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Linux — usuarios, permisos y sudo — Guía detallada 🧰

> El modelo de identidad de Linux: usuarios, grupos, permisos, capabilities, sudo y PAM explicados hasta el último bit. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

En Linux todo es un archivo y todo archivo tiene dueño. Entender eso explica por qué un servicio puede leer un secreto, por qué un usuario puede escalar y por qué un binario con SUID es peligroso. La escalada de privilegios casi nunca es un exploit exótico: es una mala combinación de permisos.

No memorices comandos de escalada; aprendé a preguntar: quién soy, a qué grupos pertenezco, qué puedo ejecutar como otro usuario, qué archivos puedo escribir y qué procesos corren con más privilegios que yo.

## 2. Base teórica

**Identidades:** `/etc/passwd` guarda nombre, UID, GID, home y shell (el campo de password es `x`); `/etc/shadow` guarda hashes y expiración, solo legible por root; `/etc/group` y `/etc/gshadow` definen grupos. `id` muestra todo. UID 0 es root; UIDs < 1000 suelen ser del sistema.

**Permisos:** cada archivo tiene 3 ternas (usuario, grupo, otros) con `r` (4), `w` (2), `x` (1). `rwxr-xr--` = 754. En directorios, `x` significa poder entrar y `w` poder crear/borrar entradas, aunque el archivo sea de otro.

**SUID/SGID/sticky:** `chmod u+s` hace que el ejecutable corra con el dueño (root); `chmod g+s` con el grupo; el sticky bit (`/tmp`, 1777) impide que un usuario borre archivos de otro. `find / -perm -4000` lista SUID.

**Capabilities:** dividen los poderes de root en piezas (`CAP_NET_RAW`, `CAP_SYS_ADMIN`, `CAP_SETUID`). Un binario con `cap_net_raw+ep` puede capturar paquetes sin ser root. `getcap -r / 2>/dev/null`.

**sudo:** `/etc/sudoers` (editar con `visudo`) define quién puede ejecutar qué como quién. `sudo -l` muestra tus permisos efectivos: es el primer comando de cualquier escalada. Un `NOPASSWD` mal restringido es una puerta abierta.

**PAM:** módulos de autenticación (`/etc/pam.d/`), política de contraseñas, `faillock`.

**ACLs:** `setfacl`/`getfacl` añaden permisos finos más allá de las 3 ternas.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `id` | identidad y grupos |
| `whoami` | usuario efectivo |
| `cat /etc/passwd` | usuarios del sistema |
| `sudo cat /etc/shadow` | hashes (solo con permiso) |
| `ls -la` | permisos y dueños |
| `stat archivo` | metadatos y timestamp |
| `chmod 754 archivo` | cambiar permisos |
| `chmod u+s binario` | poner SUID (en lab) |
| `find / -perm -4000 -type f 2>/dev/null` | listar SUID |
| `getcap -r / 2>/dev/null` | capabilities |
| `sudo -l` | permisos sudo |
| `visudo -c` | validar sudoers |
| `getfacl archivo` | ACLs |
| `getent group sudo` | miembros del grupo |
| `su - usuario` | cambiar de usuario |
| `newgrp grupo` | cambiar grupo primario |
| `umask` | permisos por defecto |

## 4. Flujo práctico en Kali

1. En tu VM, creá `useradd -m -s /bin/bash prueba` y dale contraseña
2. Creá un archivo y mirá `ls -l` y `stat`
3. Probá `chmod 754`, `chmod u+s` y explicá qué cambia al ejecutarlo con otro usuario
4. Ejecutá `sudo -l` y `getcap -r /`
5. Agregá una regla `NOPASSWD` controlada en `visudo` y analizá cómo se podría abusar
6. Restaurá sudoers y borrá al usuario de prueba.

## 5. Profundidad: qué pasa por dentro

La diferencia entre UID real, efectivo y guardado es clave para SUID. Al ejecutar un binario SUID root, tu UID real sigue siendo `1000`, pero el efectivo pasa a `0`: el proceso puede leer `/etc/shadow` aunque tu shell no pueda. Muchos binarios SUID legítimos (`passwd`, `sudo`, `mount`) existen por esto; el riesgo aparece cuando uno permite ejecutar comandos arbitrarios o/editar archivos.

`sudo -l` puede mostrar `(ALL : ALL) NOPASSWD: /usr/bin/find`. Eso no es "poder ejecutar find": es poder ejecutar `find` como root, y `find` tiene `-exec`. GTFOBins recopila estas combinaciones. La defensa es restringir argumentos en sudoers y no usar `NOPASSWD` en perfiles interactivos.

Los archivos del sistema con `/etc/shadow`, `/etc/sudoers`, `/root/.ssh/authorized_keys` y `/proc/*/environ` son objetivos de lectura. Si los podés leer, tenés credenciales o control. En un pentest documentá la exposición, no el dato.

Las capabilities son el reemplazo moderno de SUID: en vez de dar root completo, das solo `CAP_NET_RAW` a `tcpdump`. Pero `CAP_SYS_ADMIN` equivale casi a root y `CAP_SETUID` permite cambiar de identidad.

PAM define qué pasa al login: `pam_unix`, `pam_faillock` (bloqueo por intentos), `pam_pwquality` (complejidad). En caja blanca podés revisar si la política de contraseñas aguanta un spraying.

## 6. Configuración avanzada y rendimiento

`sudo` registra cada uso en `/var/log/auth.log` (Debian) o `/var/log/secure` (RHEL): en un pentest, tus propios `sudo` dejan rastro. Anotalo y, si el objetivo es medir detección, preguntá si el equipo lo vio.

Los contenedores cambian el modelo: dentro de un pod root puede ser root del namespace pero no del host, salvo que haya `privileged`, `hostPID` o montajes sensibles. Ver [[Kubernetes RBAC y escape]].

Con `setfacl` podés dar acceso a un solo usuario sin abrir el grupo: revisá `getfacl` cuando `ls -l` no explique por qué alguien puede leer.

`umask 022` produce 644 en archivos y 755 en directorios; `umask 077` produce 600/700. En directorios de trabajo con evidencia, usá `077`.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `sudo: command not found` | sudo no instalado o PATH roto | `apt install sudo`, revisar `echo $PATH` |
| `Permission denied` en archivo | falta `x` en el directorio padre | `namei -l /ruta` |
| `SUID no aplica` | montado con `nosuid` o filesystem no compatible | `mount | grep` |
| `sudo -l pide password` | política NOPASSWD no aplica | revisar `visudo -c` y grupos |
| `getcap no muestra nada` | capabilities no soportadas | usar `find -perm -4000`. |

## 8. Seguridad, legal y alcance

Modificar permisos en un sistema del cliente es un cambio de configuración: solo hacelo si la RoE lo permite y registralo. Nunca leas `/etc/shadow` de producción ni guardes hashes reales en tu informe: basta con documentar que eran legibles.

---

## 9. Ejercicios

1. Explicá la diferencia entre UID real y efectivo con un binario SUID de tu lab
2. Encontrá 5 binarios SUID y decidí cuáles son legítimos
3. Configurá una regla sudo con argumentos restringidos y probá su bypass
4. Usá `namei -l` para explicar un `Permission denied`
5. Compará `umask 022` y `umask 077` en archivos creados.

---

## 10. Relaciones

[[Linux y Windows para pentester]] · [[Linux — escalada de privilegios paso a paso]] · [[Linux — procesos, senales y systemd]] · [[Principio de menor privilegio]] · [[Escalada de privilegios]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
