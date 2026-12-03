---
titulo: "Windows — arquitectura, registry y servicios"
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
  - "[[Windows — PowerShell y WMI para pentester]]"
  - "[[Windows — escalada y postexplotacion]]"
  - "[[Windows — usuarios, grupos y Active Directory]]"
  - "[[Linux y Windows para pentester]]"
  - "[[Principio de menor privilegio]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Windows — arquitectura, registry y servicios — Guía detallada 🧰

> Modo usuario/kernel, registry, servicios, tareas programadas, tokens y UAC desde la mirada de un pentester. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Windows no es Linux con otro icono: su modelo de seguridad gira alrededor de tokens, SID y ACLs en el registry. Si no entendés quién posee un proceso y qué token usa, vas a interpretar mal cada hallazgo.

La mayoría de las escaladas en Windows son abuso de configuración: un servicio que corre como `SYSTEM` con un binario escribible, una tarea programada con permisos flojos o un token delegado que se puede suplantar.

## 2. Base teórica

**Arquitectura:** modo usuario (procesos, DLLs, subsistema Win32) y modo kernel (ejecutivo, drivers, hardware). Un proceso tiene un token primario; cada hilo puede tener un token de suplantación.

**Identidad:** SID (`S-1-5-21-...-500` es Administrator), tokens de acceso, grupos, privilegios (`SeDebugPrivilege`, `SeImpersonatePrivilege`). `whoami /all` lo muestra todo.

**Registry:** base de datos jerárquica con hives `HKLM`, `HKCU`, `HKCR`, `HKU`, `HKCC`. Claves y valores con tipos (REG_SZ, REG_DWORD, REG_BINARY). `reg query`, `reg add`.

**Servicios:** controlados por Service Control Manager (`services.msc`, `sc.exe`, `Get-Service`). Cada servicio tiene `StartMode` (Auto/Manual/Disabled), `ServiceAccount` (LocalSystem, NetworkService, un usuario) y un `BinaryPathName`.

**Tareas programadas:** Task Scheduler reemplazó a `at`; `schtasks /query /fo LIST /v`.

**UAC:** pide consentimiento para elevar un token de administrador; no es una barrera de seguridad frente a un usuario ya comprometido, pero sí frena algunas acciones silenciosas.

**Sistemas de archivos:** NTFS con ACLs (DACL/SACL), ADS (Alternate Data Streams), junction points y symlinks.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `whoami /all` | usuario, SID, grupos y privilegios |
| `systeminfo` | versión, hotfixes y dominio |
| `tasklist /svc` | procesos con servicios |
| `tasklist /fi "USERNAME eq SYSTEM"` | procesos SYSTEM |
| `sc query` | servicios |
| `sc qc nombre` | configuración de un servicio |
| `schtasks /query /fo LIST /v` | tareas |
| `reg query HKLM\SOFTWARE /s /f password` | buscar secretos (lab) |
| `reg query "HKLM\SYSTEM\CurrentControlSet\Services" /s /f ImagePath` | binarios de servicios |
| `Get-Service \| Where StartType -eq Automatic` | servicios automáticos |
| `icacls "C:\Program Files\app"` | ACLs |
| `wmic service get name,pathname,startmode` | inventario WMI |
| `fsutil fsinfo drives` | unidades |
| `dir /r` | ver ADS |
| `netstat -ano` | conexiones con PID |

## 4. Flujo práctico en Kali

1. En tu VM Windows, ejecutá `whoami /all` y explicá cada privilegio
2. Listá servicios con `sc query` y encontrá uno que corra como `LocalSystem`
3. Mirá su `BinaryPathName` con `sc qc` y sus ACLs con `icacls`
4. Consultá tareas programadas y registry por rutas escribibles
5. Documentá qué pasaría si pudieras reemplazar el binario
6. Restaurá cualquier cambio y cerrá el laboratorio.

## 5. Profundidad: qué pasa por dentro

Un token de acceso contiene el SID del usuario, los SIDs de grupos y los privilegios habilitados. `SeImpersonatePrivilege` está habilitado en muchos servicios (IIS, SQL Server): permite suplantar al cliente que se conecta. De ahí salen técnicas como RottenPotato: provocar una conexión con un token de privilegio y suplantarlo para llegar a `SYSTEM`. Es abuso de configuración, no un bug del kernel.

`HKLM\SYSTEM\CurrentControlSet\Services\<nombre>` guarda `ImagePath`. Si el binario está en una ruta donde tu usuario tiene `WRITE`, podés reemplazarlo y, al reiniciar el servicio, ejecutar código como el account del servicio. `accesschk.exe -uwcqv` (Sysinternals) y `icacls` te lo dicen.

Los ADS permiten esconder datos dentro de un archivo sin cambiar su tamaño visible (`archivo.txt:stream`). Es una técnica de persistencia y de evasión; `dir /r` y ` streams.exe` los muestran.

UAC separa el token "filtrado" del "elevado". Un proceso elevado tiene el grupo `S-1-16-12288` (High integrity). Pasar de Medium a High requiere consentimiento o abuso de un componente auto-elevado.

Los servicios con `LocalSystem` tienen privilegios extensos en el host; los `NetworkService` se presentan como la máquina ante la red (SERVICE$ en el dominio). Esa diferencia importa en movimiento lateral.

## 6. Configuración avanzada y rendimiento

Revisá `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` y `RunOnce` para persistencia por registry; también `Winlogon\Userinit` y `Shell`.

Los controladores de dispositivo viven en modo kernel: un driver vulnerable es escalada directa, pero también es ruidoso y propenso a BSOD. Último recurso.

En sistemas con Credential Guard y LSA Protection, volcar LSASS está bloqueado: documentalo como control que funcionó en vez de insistir.

Las junction points permiten redirigir una ruta a otra. Un directorio `C:\Program Files\App` con junction a una ruta escribible puede convertir una instalación segura en explotable.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `whoami no muestra privilegios` | token filtrado por UAC | ejecutar desde terminal elevada (en lab) |
| `sc qc access denied` | permisos insuficientes | revisar con `icacls` |
| `tasklist no muestra SYSTEM` | filtro mal escrito | `tasklist /fi "USERNAME eq NT AUTHORITY\SYSTEM"` |
| `reg query no encuentra` | hive o ruta incorrecta | `reg query HKLM /f texto /s` |
| `BSOD tras cargar driver` | driver incompatible | no usar en cliente. |

## 8. Seguridad, legal y alcance

Modificar servicios, registry o tareas en un sistema ajeno es un cambio de configuración: requiere autorización explícita en la RoE. No instales drivers ni herramientas de postexplotación en producción sin permiso. Todo cambio se revierte y se registra en el acta de cierre.

---

## 9. Ejercicios

1. Explicá con `whoami /all` la diferencia entre usuario, grupo y privilegio
2. Encontrá un servicio `LocalSystem` con binario en ruta escribible en tu lab
3. Listá 3 claves de persistencia en registry
4. Mostrá un ADS con `dir /r`
5. Explicá por qué UAC no es una defensa absoluta.

---

## 10. Relaciones

[[Windows — PowerShell y WMI para pentester]] · [[Windows — escalada y postexplotacion]] · [[Windows — usuarios, grupos y Active Directory]] · [[Linux y Windows para pentester]] · [[Principio de menor privilegio]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
