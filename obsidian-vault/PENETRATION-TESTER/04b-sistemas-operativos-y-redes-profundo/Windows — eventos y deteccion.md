---
titulo: "Windows — eventos y deteccion"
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
  - "[[Logs estructurados]]"
  - "[[Windows — escalada y postexplotacion]]"
  - "[[Windows — PowerShell y WMI para pentester]]"
  - "[[Trazabilidad - Tracing]]"
  - "[[Auditoría]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Windows — eventos y deteccion — Guía detallada 🧰

> Event logs, Sysmon, ETW y cómo saber qué dejó tu prueba: la mitad olvidada del pentest. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Un pentest que no pregunta "¿qué vio el equipo de seguridad?" está incompleto. Windows registra muchísimo; saber leerlo te permite medir detección, ajustar tu herramaje y dar recomendaciones concretas al cliente.

No se trata de evadir por evadir: se trata de entender qué rastro es inevitable y cuál es evitable con controles reales.

## 2. Base teórica

**Canales:** Application, Security, System (clásicos), y canales de aplicaciones y servicios (`Microsoft-Windows-PowerShell/Operational`, `Microsoft-Windows-WinRM/Operational`, `Microsoft-Windows-TerminalServices-LocalSessionManager/Operational`, Defender, Sysmon).

**Event IDs clave:** 4624 (logon, con `Logon Type`: 2 interactivo, 3 red, 10 RDP), 4625 (fallo), 4634 (logoff), 4672 (privilegios especiales), 4688 (creación de proceso, requiere auditing), 4697 (servicio instalado), 4720 (usuario creado), 4732 (miembro añadido a grupo), 7045 (servicio instalado por SCM), 1102 (log borrado), 1116 (Defender detectó malware).

**Sysmon:** eventos 1 (proceso), 3 (conexión de red), 7 (DLL cargada), 11 (archivo creado), 12/13/14 (registry), 22 (DNS).

**ETW:** Event Tracing for Windows, fuente de telemetría de bajo nivel usada por EDR.

**WeVTUtil y Get-WinEvent:** consulta por `FilterHashtable`, XPath o `wevtutil qe`.

**Forwarding:** Windows Event Forwarding (WEF) y SIEM (Splunk, Sentinel, ELK) centralizan los eventos.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `Get-WinEvent -LogName Security -MaxEvents 20` | últimos eventos |
| `Get-WinEvent -FilterHashtable @{LogName='Security';ID=4624;StartTime=(Get-Date).AddHours(-2)}` | logons recientes |
| `wevtutil qe Security /f:text /c:10 /rd:true` | consulta clásica |
| `Get-WinEvent -LogName Microsoft-Windows-PowerShell/Operational -MaxEvents 20` | actividad PS |
| `Get-WinEvent -FilterHashtable @{LogName='System';ID=7045}` | servicios instalados |
| `wevtutil el` | lista de logs |
| `wevtutil gli Security` | información del log |
| `Get-WinEvent -FilterXPath "*[System[EventID=4688]]" -LogName Security` | crear procesos |
| `sysmon64.exe -i sysmonconfig.xml` | instalar Sysmon (lab) |
| `Get-ChildItem C:\Windows\System32\winevt\Logs` | archivos EVTX |
| `python3 -m evtx.evtx archivo.evtx` | parsear con python-evtx (Kali) |

## 4. Flujo práctico en Kali

1. En tu VM con Sysmon instalado, ejecutá `whoami`, un `curl` y un `schtasks /create`
2. Consultá eventos 1, 3 y 11 de Sysmon
3. Mirá eventos 4624 y 4688 en Security
4. Explicá qué vería un analista
5. Habilitá Command Line auditing y repetí
6. Escribí una recomendación de detección de 3 reglas.

## 5. Profundidad: qué pasa por dentro

El Logon Type 3 (red) en un equipo que normalmente solo recibe logons interactivos es una señal de movimiento lateral. El 7045 (servicio instalado) junto con un 4624 type 3 es la firma clásica de PsExec.

La auditoría de procesos (4688) no viene habilitada por defecto con línea de comandos: hay que activarla en `Local Security Policy -> Advanced Audit Policy`. Sin ella, un analista ve "cmd.exe" pero no qué ejecutó.

PowerShell Operational solo registra bloques con Script Block Logging; sin eso, verás muy poco. Los atacantes ofuscan, pero la telemetría de Sysmon (evento 1 con `CommandLine`) suele sobrevivir.

Borrar el log dispara 1102: es una señal ruidosa. En un pentest, no borres logs; si querés medir detección, dejá que se registren y pedí al cliente el reporte.

ETW es la fuente que muchos EDR usan: por eso algunas técnicas "fileless" siguen siendo detectadas aunque no escriban disco.

El reloj sincronizado es crítico para correlacionar eventos entre hosts: si el DC y los clientes están desfasados, la cadena se rompe.

## 6. Configuración avanzada y rendimiento

Usá `wevtutil epl Security backup.evtx` para exportar un log antes de cualquier prueba y trabajar sobre la copia.

En Kali, `python-evtx` y `evtx_dump` permiten analizar EVTX fuera de Windows: útil para forense de laboratorio.

Configurá Sysmon con una plantilla known-good (SwiftOnSecurity) y observá cuánto ruido genera; esa es la base para proponer tuning.

Un SIEM con correlación 4624+7045+3 de Sysmon detecta movimiento lateral con latencia baja: podés proponerlo como remediación de detección.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `Get-WinEvent devuelve vacío` | logging deshabilitado | revisar `wevtutil gli` y audit policy |
| `evento 4688 sin CommandLine` | auditoría incompleta | habilitar "Include command line" |
| `Sysmon no instala` | falta admin o firmware | `sysmon64.exe -i` desde elevada |
| `timestamps no coinciden` | reloj desfasado | `w32tm /resync` |
| `evtx_parser falla` | versión de EVTX | actualizar librería. |

## 8. Seguridad, legal y alcance

Borrar o desactivar logs durante un pentest destruye evidencia y suele estar fuera de alcance. Pedí permiso explícito si vas a probar evasion, y hacelo en laboratorio. Informá al cliente qué eventos generó tu prueba: es parte del valor entregado.

---

## 9. Ejercicios

1. Instalá Sysmon en tu lab con una plantilla
2. Generá un logon type 3 y un servicio temporal
3. Encontrá los eventos 4624, 7045 y 1
4. Explicá qué revela el evento 3 de Sysmon
5. Escribí 3 reglas de detección concretas con IDs y condiciones.

---

## 10. Relaciones

[[Logs estructurados]] · [[Windows — escalada y postexplotacion]] · [[Windows — PowerShell y WMI para pentester]] · [[Trazabilidad - Tracing]] · [[Auditoría]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
