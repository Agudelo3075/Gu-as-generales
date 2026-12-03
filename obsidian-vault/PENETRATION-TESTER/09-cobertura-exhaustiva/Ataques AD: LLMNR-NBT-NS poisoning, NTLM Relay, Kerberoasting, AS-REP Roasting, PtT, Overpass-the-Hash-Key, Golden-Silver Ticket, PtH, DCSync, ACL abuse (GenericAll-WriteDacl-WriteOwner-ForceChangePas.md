---
titulo: "Ataques AD: LLMNR/NBT-NS poisoning, NTLM Relay, Kerberoasting, AS-REP Roasting, PtT, Overpass-the-Hash/Key, Golden/Silver Ticket, PtH, DCSync, ACL abuse (GenericAll/WriteDacl/WriteOwner/ForceChangePassword/AddMember), GPO abuse, Delegación (unconstrained/constrained/RBCD), AD CS plantillas vulnerables"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Active Directory"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[INDICE - Sistemas y redes]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Ataques AD: LLMNR/NBT-NS poisoning, NTLM Relay, Kerberoasting, AS-REP Roasting, PtT, Overpass-the-Hash/Key, Golden/Silver Ticket, PtH, DCSync, ACL abuse (GenericAll/WriteDacl/WriteOwner/ForceChangePassword/AddMember), GPO abuse, Delegación (unconstrained/constrained/RBCD), AD CS plantillas vulnerables — Guía exhaustiva 🧰

> Active Directory. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En Windows/AD ofensivo, ataques ad: llmnr/nbt-ns poisoning, ntlm relay, kerberoasting, as-rep roasting, ptt, overpass-the-hash/key, golden/silver ticket, pth, dcsync, acl abuse (genericall/writedacl/writeowner/forcechangepassword/addmember), gpo abuse, delegación (unconstrained/constrained/rbcd), ad cs plantillas vulnerables es el camino a Domain Admin. El pentester entiende tokens, privilegios, Kerberos, LDAP, ACLs y GPOs como grafo de ataque, no como infraestructura.

Cada misconfig (unquoted service path, delegation, GPP password, cert template) es un edge en BloodHound. La mentalidad: enumerar con PowerView/SharpHound, mapear rutas a DA/EA, explotar la de menor ruido, limpiar tickets/handles, documentar con evidencia.

## 2. Base teórica

Fundamentos de ataques ad: llmnr/nbt-ns poisoning, ntlm relay, kerberoasting, as-rep roasting, ptt, overpass-the-hash/key, golden/silver ticket, pth, dcsync, acl abuse (genericall/writedacl/writeowner/forcechangepassword/addmember), gpo abuse, delegación (unconstrained/constrained/rbcd), ad cs plantillas vulnerables: arquitectura Windows (user/kernel, LSASS, SAM, Registry), PowerShell/WMI, tokens/privilegios (SeImpersonate, SeDebug, SeBackup, SeTakeOwnership), credenciales (NTLM, Kerberos, DPAPI, DCC2, Credential Guard).

AD: estructura (OU, dominio, árbol, bosque, DC, SYSVOL, NETLOGON), GPO (enlace, herencia, GPP), Trusts, Protocolos (LDAP/LDAPS, NTLM v1/v2, Kerberos AS/TGS/TGT/PAC/SPN/RC4/AES).

Enumeración: BloodHound/SharpHound (nodos, aristas, rutas a DA), PowerView, ADFind, ldapsearch, kerbrute.

Ataques: LLMNR/NBT-NS poisoning, NTLM Relay, Kerberoasting, AS-REP Roasting, PtH, PtT, Overpass-the-Hash/Key, Golden/Silver Ticket, DCSync, ACL abuse (GenericAll, WriteDacl, WriteOwner, ForceChangePassword, AddMember), GPO abuse, Delegation (unconstrained/constrained/RBCD), AD CS (ESC1-ESC13).

Movimiento lateral: SMB/WinRM/WMI/PSRemoting/RDP con creds/tickets.

Herramientas: impacket, crackmapexec, Rubeus, Mimikatz (solo lab/RoE), Certipy, PetitPotam, Coercer, BloodHound.

Evidencia: tickets, hashes, screenshots, comandos, timestamps.

Legal: solo lab/RoE; no DCSync en prod sin autorización; no persistencia real.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `whoami /priv /groups` | privilegios y grupos |
| `systeminfo` | parches |
| `net user /domain` | usuarios dominio |
| `net group "Domain Admins" /domain` | DA |
| `setspn -T domain -Q */*` | SPNs |
| `nltest /domain_trusts` | trusts |
| `Get-ADUser -Filter * -Properties *` | usuarios (RSAT) |
| `Get-ADComputer -Filter *` | equipos |
| `Get-GPO -All` | GPOs |
| `gpresult /h report.html` | GPO aplicadas |
| `klist` | tickets Kerberos |
| `Rubeus.exe asreproast /format:hashcat` | AS-REP |
| `Rubeus.exe kerberoast /format:hashcat` | Kerberoasting |
| ``sekurlsa::logonpasswords` (Mimikatz)` | creds LSASS |
| `lsadump::dcsync /domain:domain /user:krbtgt` | DCSync |
| `Certipy find -u user@domain -p pass -dc-ip IP` | plantillas AD CS |
| `bloodhound-python -u user -p pass -ns IP -d domain -c all` | ingesta BH |
| `crackmapexec smb target -u user -p pass --local-auth` | enum SMB |

## 4. Flujo práctico en Kali

1. Confirmar RoE y cuenta de prueba en dominio lab
2. Enumeración: whoami, systeminfo, net commands, PowerView, SharpHound
3. Ingesta BloodHound y análisis rutas a DA/EA
4. Priorizar vector: Kerberoasting, AS-REP, NTLM Relay, Delegation, AD CS, ACL abuse
5. Explotación controlada (Rubeus, Certipy, impacket, Mimikatz en lab)
6. Validar acceso (DA shell, DCSync, Golden Ticket)
7. Movimiento lateral si en alcance (PSRemoting, WMI, SMB)
8. Limpiar tickets (klist purge), handles, restaurar snapshot
9. Reporte con cadena, evidencia, remediación.

## 5. Profundidad: qué pasa por dentro

Windows usa access tokens (primary/impersonation) con privilegios (SeImpersonate, SeAssignPrimaryToken, SeDebug, SeBackup, SeRestore, SeTakeOwnership, SeLoadDriver). LSASS guarda credenciales: NTLM hash, Kerberos tickets, DPAPI master keys, DCC2. Kerberos: AS-REQ/AS-REP (TGT), TGS-REQ/TGS-REP (Service Ticket), PAC con grupos/SID. RC4 (arcfour-hmac) vulnerable a Kerberoasting; AES256 preferido. SPN = servicio/host:port. Delegación: unconstrained (TrustedForDelegation), constrained (msDS-AllowedToDelegateTo), RBCD (msDS-AllowedToActOnBehalfOfOtherIdentity). AD CS: plantillas ESC1 (enroll agent), ESC4 (vulnerable template), ESC8 (NTLM Relay to HTTP). GPO: SYSVOL scripts, GPP cpassword (AES-256 estático, descifrable). BloodHound mapea: Contains, MemberOf, HasSession, AdminTo, AllowedToDelegate, DCSync, WriteDacl, WriteOwner, ForceChangePassword, AddMember, GPOLink.

## 6. Configuración avanzada y rendimiento

Hardening: Protected Users group (no NTLM, no RC4, no delegation); Tiered administration (Tier 0 DC, Tier 1 servers, Tier 2 workstations); LAPS para admin local; Credential Guard (VBS/HVCI); SMB signing requerido; LDAP signing + channel binding; Kerberos AES only; AD CS: ESC1-ESC13 remediación (remove Enroll Agent, require manager approval, remove dangerous EKUs); GPO: no cpassword, restrict script execution; BloodHound: tiered, monitor AdminSDHolder, SDProp. Detección: Sysmon (Event ID 1, 8, 10, 11, 12, 13), Security 4624/4625/4672/4768/4769/4770/4771/4776/5136/5145. Defender for Identity / AATP para Kerberos/NTLM anomalies.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| Kerberoasting sin hashes | sin SPNs, cuentas con AES only, pre-auth required | `setspn -Q */*`, `Get-ADUser -Filter {ServicePrincipalName -like "*"} -Properties ServicePrincipalName,msDS-SupportedEncryptionTypes` |
| AS-REP Roasting falla | todas las cuentas tienen pre-auth | `Get-ADUser -Filter {DoesNotRequirePreAuth -eq $true}` |
| NTLM Relay bloqueado | SMB signing, EPA, LDAP signing | `Get-SmbServerConfiguration \| Select EnableSecuritySignature`, `Get-ADDomainController -Filter * \| Select LdapServerIntegrity` |
| DCSync denied | sin DS-Replication-Get-Changes | `Get-ADObject -Identity "CN=Domain,DC=domain,DC=com" -Properties nTSecurityDescriptor \| Select -Expand nTSecurityDescriptor \| Format-List` |
| Golden Ticket falla | krbtgt rotado, AES key cambiada | `lsadump::krbtgt` (Mimikatz) verificar versiones |
| RBCD no funciona | msDS-AllowedToActOnBehalfOfOtherIdentity mal seteado | `Get-ADComputer target -Properties msDS-AllowedToActOnBehalfOfOtherIdentity` |
| Certipy ESC1 falla | plantilla no vulnerable, manager approval | `Certipy find -vulnerable` |
| BloodHound sin rutas | ingesta incompleta, edges faltantes | `bloodhound-python -c All -d domain` |
| PSRemoting falla | WinRM no config, firewall, trusted hosts | `winrm quickconfig`, `Set-Item WSMan:\localhost\Client\TrustedHosts -Value *`. |

## 8. Seguridad, legal y alcance

Solo lab aislado o RoE firmado con cuenta de prueba. No DCSync, no Golden Ticket, no persistencia en prod. Evidencia: tickets, hashes (parciales), screenshots, comandos, timestamps. Limpieza: klist purge, cerrar handles, revertir cambios AD. Reporte: cadena, impacto, remediación (Protected Users, Tiering, LAPS, Credential Guard, SMB signing, LDAP signing, AD CS remediation).

---

## 9. Ejercicios

1. Montar lab AD (DC + 2 workstations) y hacer ingesta BloodHound completa
2. Kerberoasting: request TGS para SPN, crack offline con hashcat mode 13100
3. AS-REP Roasting: identificar cuentas sin pre-auth, request AS-REP, crack
4. NTLM Relay: Responder + ntlmrelayx.py -> SMB/LDAP/HTTP en lab
5. DCSync: replicar krbtgt hash con permisos DS-Replication-Get-Changes*
6. AD CS: Certipy find vulnerable templates, explotar ESC1/ESC4
7. RBCD: escribir msDS-AllowedToActOnBehalfOfOtherIdentity, S4U2self/S4U2proxy
8. Golden Ticket: forjar TGT con krbtgt hash, acceder a recurso
9. Movimiento lateral: PSRemoting/WMI/SMB con creds/tickets válidos.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - SO y redes profundo]] · [[INDICE - Sistemas y redes]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
