---
titulo: "Windows — usuarios, grupos y Active Directory"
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
  - "[[Windows — escalada y postexplotacion]]"
  - "[[Windows — eventos y deteccion]]"
  - "[[Redes — DNS en detalle]]"
  - "[[MFA]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Windows — usuarios, grupos y Active Directory — Guía detallada 🧰

> Cuentas locales, dominio, DC, LDAP, Kerberos, NTLM, GPO y cómo se encadena el movimiento lateral. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

En una empresa, la identidad no vive en la máquina: vive en Active Directory. Un pentest que solo mira el host local se pierde la mitad del riesgo. Entender cómo se autentica un usuario contra el dominio explica por qué una credencial robada abre puertas en veinte máquinas.

Pensá en términos de confianza: quién confía en quién, qué ticket permite qué y qué servidor tiene los secretos.

## 2. Base teórica

**Cuentas locales vs de dominio:** `SAM` local guarda hashes de cuentas locales; el dominio los guarda en `NTDS.dit` en los controladores de dominio (DC). Formato `DOMINIO\usuario` vs `MAQUINA\usuario`.

**Grupos:** Domain Admins, Enterprise Admins, Domain Users, Account Operators. Los grupos anidados amplían permisos de forma no obvia. `whoami /groups`.

**Autenticación:** NTLM (challenge-response, susceptible a relay y cracking offline) y Kerberos (tickets TGT/TGS con KDC en el DC, más resistente pero con paso previo de AS-REQ que puede revelar hashes para offline si el usuario tiene SPN -> Kerberoasting).

**LDAP:** protocolo para consultar y modificar el directorio; puerto 389 (636 con LDAPS). `ldapsearch`, `Get-ADUser`, `PowerView`.

**DNS:** AD depende de DNS para localizar DCs (registros SRV `_ldap._tcp.dc._msdcs`).

**GPO:** Group Policy Objects aplican configuración a usuarios y equipos; un GPO mal interpretado puede dar admin local masivo.

**DC y FSMO:** roles de operaciones maestras (PDC Emulator, RID Master, etc.). El PDC maneja cambios de contraseña y sincronización de tiempo.

**Service Principal Names (SPN):** identifican servicios en Kerberos; un usuario con SPN es candidato a Kerberoasting.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `whoami /groups` | grupos y SIDs |
| `net user /domain` | usuarios del dominio |
| `net group "Domain Admins" /domain` | administradores |
| `net accounts /domain` | política de contraseñas |
| `nltest /dclist:dominio` | controladores |
| `echo %LOGONSERVER%` | DC de sesión |
| `Get-ADDomain` | información del dominio |
| `Get-ADUser -Filter * -Properties SPN` | usuarios con SPN |
| `Get-ADComputer -Filter *` | equipos |
| `ldapsearch -H ldap://dc -b "DC=dominio,DC=local"` | consulta LDAP |
| `setspn -Q */*` | SPNs |
| `klist` | tickets Kerberos en caché |
| `nslookup -type=SRV _ldap._tcp.dc._msdcs.dominio.local` | SRV de DC |
| `gpresult /h gpo.html` | GPO aplicadas |
| `net use \\host\c$` | acceso administrativo (si autorizado) |

## 4. Flujo práctico en Kali

1. Armá un dominio de prueba con un Windows Server como DC y dos clientes
2. Identificá el DC con `nltest` y DNS SRV
3. Listá usuarios con SPN y explicá Kerberoasting
4. Mirá `klist` en un cliente y explicá TGT vs TGS
5. Aplicá una GPO de prueba y verificá con `gpresult`
6. Documentá el flujo de autenticación en un diagrama.

## 5. Profundidad: qué pasa por dentro

Kerberos funciona así: el cliente pide un TGT al AS (con su contraseña derivada en la request), recibe el TGT cifrado con la clave del DC, y luego pide un TGS para un servicio específico. El TGS se cifra con la clave de la cuenta del servicio. Si esa cuenta es un usuario normal con un SPN y contraseña débil, podés capturar el TGS y crackearlo offline: Kerberoasting.

NTLM es challenge-response: el cliente responde a un challenge con un hash derivado de su contraseña. No envía la contraseña, pero el servidor que recibe el hash puede reenviarlo a otro servidor (NTLM relay). Por eso importan SMB signing y EPA.

`NTDS.dit` contiene los hashes de todas las cuentas del dominio. Volcarlo requiere acceso a DC (o a un backup). Con `secretsdump.py` se extrae, pero en un pentest real eso se hace solo con autorización explícita y se maneja como información crítica.

Los grupos anidados son la pesadilla de la auditoría: un usuario pertenece a `GrupoA`, que pertenece a `GrupoB`, que tiene acceso a un servidor. `whoami /groups` muestra la expansión efectiva.

El tiempo importa: Kerberos tolera desviaciones de

5 minutos. Un DC con hora incorrecta rompe la autenticación; por eso `w32tm /query /status` es un comando de diagnóstico real.

## 6. Configuración avanzada y rendimiento

BloodHound convierte la relación usuario-grupo-equipo-sesión en un grafo y calcula rutas de ataque hasta Domain Admin. Es la forma más eficiente de entender un dominio grande.

Las cuentas con `Password never expires` y SPN son objetivos prioritarios; las cuentas de servicio con contraseñas simples suelen ser el camino más corto.

En entornos híbridos, Azure AD/Entra ID añade otro plano: tokens, Conditional Access y device identity. No asumas que el modelo on-prem se replica igual.

`Responder` explotaLLMNR/NBT-NS y WPAD para capturar credenciales NTLM en la red local: es ruidoso y debe estar autorizado. Es la demostración práctica de por qué desactivar LLMNR.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `net user /domain falla` | no hay DC o DNS mal | `nltest /dclist` y `nslookup SRV` |
| `klist no muestra tickets` | sesión NTLM | iniciar sesión con Kerberos |
| `Kerberoasting no obtiene TGS` | cuenta sin SPN o preauth | `setspn -Q` |
| `ldapsearch anonymous rechazado` | binding requerido | usar credenciales de prueba |
| `gpresult vacío` | GPO no aplicada o sin permisos | `gpupdate /force` en lab. |

## 8. Seguridad, legal y alcance

Consultar el dominio con credenciales de prueba está bien; volcar NTDS.dit o usar hashes obtenidos de terceros requiere autorización explícita y canal seguro. Nunca guardes hashes de producción en tu informe: documentá la exposición y la ruta de ataque, no el secreto.

---

## 9. Ejercicios

1. Dibujá el flujo Kerberos con TGT y TGS
2. Encontrá usuarios con SPN en tu dominio de prueba
3. Explicá la diferencia entre NTLM relay y Kerberoasting
4. Consultá GPO con `gpresult`
5. Usá BloodHound en el lab y explicá un camino hacia Domain Admin.

---

## 10. Relaciones

[[Windows — arquitectura, registry y servicios]] · [[Windows — escalada y postexplotacion]] · [[Windows — eventos y deteccion]] · [[Redes — DNS en detalle]] · [[MFA]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
