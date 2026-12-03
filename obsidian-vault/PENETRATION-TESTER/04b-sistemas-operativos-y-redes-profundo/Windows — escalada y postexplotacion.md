---
titulo: "Windows — escalada y postexplotacion"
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
  - "[[Windows — arquitectura, registry y servicios]]"
  - "[[Windows — usuarios, grupos y Active Directory]]"
  - "[[Windows — eventos y deteccion]]"
  - "[[Escalada de privilegios]]"
  - "[[Postexplotación y persistencia controlada]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Windows — escalada y postexplotacion — Guía detallada 🧰

> De usuario a SYSTEM: servicios, tareas, tokens, registry, DLL hijacking y credenciales, con foco en impacto demostrable. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

En Windows, escalar es casi siempre abusar de una confianza mal configurada: un servicio que corre como SYSTEM y carga un DLL desde una ruta que podés escribir, un token que podés suplantar o una credencial guardada en claro. El trabajo es enumerar esas confianzas y elegir la menos invasiva.

La postexplotación no es coleccionar shells: es responder qué datos podría leer un atacante, cuánto tardaría en detectarlo y qué controles frenaron.

## 2. Base teórica

**Enumeración inicial:** `whoami /all`, `systeminfo`, `net user`, `net localgroup`, `tasklist /svc`, `sc query`, `schtasks /query`, `reg query`, `icacls`, `netstat -ano`.

**Vías de escalada:** (1) servicio con `BinaryPathName` en ruta escribible; (2) `SeImpersonatePrivilege` + suplantación de token; (3) DLL hijacking en un proceso privilegiado; (4) tareas programadas con ejecutable escribible; (5) registry `Run` / `Userinit` modificables; (6) credenciales en archivos de configuración, historial o registry; (7) `AlwaysInstallElevated`; (8) drivers vulnerables (último recurso); (9) Active Directory: Kerberoasting y relay.

**Herramientas:** `winpeas`, `PowerUp`, `Seatbelt`, `accesschk`, `Rubeus`, `Mimikatz` (solo en laboratorio o con autorización explícita).

**Movimiento lateral:** `psexec`, WinRM, WMI, RDP, SMB con credenciales o hashes.

**Persistencia:** registry Run, servicios, tareas, DLL de startup, cuenta nueva (solo si autorizado).

**Limpieza:** borrar cuentas, tareas, archivos y tickets creados; verificar con event logs.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `whoami /priv` | privilegios habilitados |
| `systeminfo \| findstr /B /C:"OS"` | versión y parches |
| `net localgroup administrators` | admins locales |
| `tasklist /svc` | servicios por proceso |
| `sc qc nombre` | binario y cuenta |
| `icacls "ruta"` | ACLs |
| `accesschk.exe -uwcqv nombre` | escribibilidad de servicios |
| `schtasks /query /fo LIST /v` | tareas |
| `reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | persistencia |
| `findstr /si /c:"password" *.config` | secretos en configs (lab) |
| `cmdkey /list` | credenciales guardadas |
| `Rubeus.exe kerberoast` | tickets TGS (autorizado) |
| `mimikatz.exe` | solo en lab |
| `psexec.py dominio/usuario@host` | lateral con credenciales |
| `net use \\host\c$ /user:dominio\usuario` | acceso SMB |

## 4. Flujo práctico en Kali

1. Entrá como usuario estándar en tu VM Windows
2. Ejecutá enumeración y guardá salida
3. Identificá un servicio con binario en ruta escribible
4. Demostrá el abuso en el laboratorio
5. Verificá `whoami /groups` y el nivel de integridad
6. Enumerá credenciales accesibles sin copiarlas
7. Limpiá todo lo creado y documentá el impacto y la detección generada.

## 5. Profundidad: qué pasa por dentro

`SeImpersonatePrivilege` permite a un proceso suplantar el token de otro usuario. Muchos servicios web y de base de datos lo tienen. La cadena clásica provoca una conexión autenticada contra un endpoint controlado por el atacante, captura ese token y lo suplanta para ejecutar como SYSTEM. Es abuso de un privilegio legítimo, por eso funciona incluso en sistemas parcheados: la defensa es reducir privilegios y usar cuentas de servicio dedicadas.

DLL hijacking ocurre cuando un proceso carga una librería buscando en directorios controlables antes que en `System32`. Si el proceso corre como SYSTEM, tu DLL corre como SYSTEM. `Procmon` con filtro `NAME NOT FOUND` lo detecta en el laboratorio.

Las credenciales en claro aparecen en archivos `.config`, scripts, registry (`Winlogon`), historial de PowerShell y `cmdkey`. Un pentester reporta dónde estaban y cuánto tardaría un atacante en encontrarlas, no el valor.

LSASS contiene credenciales en memoria. Volcarlo es ruidoso y suele ser bloqueado por Credential Guard o PPL. Si hay Protección de Credenciales activa, documentalo como control efectivo.

El movimiento lateral con `psexec` crea un servicio temporal y deja eventos 7045 (service installed) y 4624 (logon type 3). Eso es material para detectar, no solo para atacar.

## 6. Configuración avanzada y rendimiento

`Rubeus` y `Kerberos` permiten solicitar y renovar tickets; `klist purge` limpia la caché. En cliente, cualquier manipulación de tickets se registra: incluilo en el acta.

Las tareas programadas con `SYSTEM` y triggers de logon son persistencia silenciosa; `schtasks /query /v` las lista.

Los servicios fantasma (creados y borrados rápido) dejan rastro en el event log: revisá 7045 aunque el servicio ya no exista.

En entornos con EDR, `winpeas` suele disparar alertas. Es esperable: si querés medir detección, ejecutalo y mirá; si no, usá enumeración manual.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `winpeas no corre` | AMSI/EDR | usar enumeración manual o lab |
| `SeImpersonate no da SYSTEM` | token de baja integridad o sistema parcheado | buscar otra vía |
| `psexec access denied` | falta admin o UAC remoto | usar WinRM o credenciales correctas |
| `DLL hijack no funciona` | orden de búsqueda seguro | usar Procmon |
| `limpieza incompleta` | servicios/tareas olvidados | checklist de cierre. |

## 8. Seguridad, legal y alcance

Escalar y moverse lateralmente requiere autorización explícita en la RoE. No volques LSASS ni uses Mimikatz en producción sin permiso y contención. Toda cuenta, tarea, servicio o archivo creado se elimina antes de entregar; registrá los eventos generados para que el cliente sepa qué buscar.

---

## 9. Ejercicios

1. Enumerá tu VM sin winpeas
2. Encontrá un servicio explotable justificando con `icacls`
3. Demostrá el abuso de `SeImpersonate` en el lab
4. Enumerá credenciales accesibles sin copiarlas
5. Escribí una checklist de limpieza y verificá los eventos generados.

---

## 10. Relaciones

[[Windows — arquitectura, registry y servicios]] · [[Windows — usuarios, grupos y Active Directory]] · [[Windows — eventos y deteccion]] · [[Escalada de privilegios]] · [[Postexplotación y persistencia controlada]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
