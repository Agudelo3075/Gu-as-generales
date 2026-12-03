---
titulo: "Active Directory: enumeración y rutas con BloodHound"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Sistemas, identidad y postexplotación"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - Sistemas y redes]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Active Directory: enumeración y rutas con BloodHound — Guía exhaustiva 🧰

> Sistemas, identidad y postexplotación. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En sistemas, identidad y postexplotación, active directory: enumeración y rutas con bloodhound es una competencia core del pentester. La mentalidad es metódica: entender el protocolo/sistema, identificar la superficie, validar hipótesis con evidencia, documentar para reproducibilidad.

Cada técnica tiene su contexto: no se aplica fuerza bruta donde basta enumeración pasiva; no se escala privilegios sin antes mapear el grafo de confianza. El pentester profesional prioriza signal over noise.

## 2. Base teórica

AD: forest, tree, domain, OU, DC, GC, SYSVOL, NETLOGON. Kerberos: AS-REQ/REP (TGT), TGS-REQ/REP (ST), PAC, SPN, encryption (RC4, AES). Attacks: Kerberoasting (TGS offline crack), AS-REP Roasting (no pre-auth), PtH (NTLM hash), PtT (Kerberos ticket), Overpass-the-Hash (hash->ticket), Golden Ticket (krbtgt), Silver Ticket (service). NTLM Relay: LLMNR/NBT-NS/WPAD -> SMB/LDAP/HTTP. DCSync: DS-Replication-Get-Changes. GPO: link, inheritance, GPP cpassword. ACLs: GenericAll, WriteDacl, WriteOwner, ForceChangePassword, AddMember. Delegation: unconstrained, constrained, RBCD. AD CS: ESC1-ESC13 templates. Lateral: PsExec (SMB), WMI (DCOM), WinRM (HTTP), RDP, Pass-the-Hash. Persistence: Run keys, services, scheduled tasks, WMI events, SSH keys, cron, systemd. Pivot: SSH -L/-R/-D, Chisel, Ligolo-ng, Proxychains. Exfil: DNS, HTTPS, ICMP, SMB. Cleanup: timestomp, log clearing, artifact removal. macOS: launchd, SIP, TCC. IoT/OT: Modbus, DNP3, OPC-UA, PLC.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `crackmapexec smb target -u user -p pass` | enum AD |
| `bloodhound-python -u user -p pass -ns IP -d domain -c all` | BloodHound |
| `Rubeus.exe kerberoast /format:hashcat` | Kerberoasting |
| `impacket-secretsdump domain/user:pass@target` | DCSync |
| `Certipy find -u user@domain -p pass -dc-ip IP` | AD CS |
| `proxychains crackmapexec smb 10.0.0.0/24` | pivot |

## 4. Flujo práctico en Kali

1. BloodHound ingesta completa lab AD
2. Kerberoasting + AS-REP Roasting + crack hashcat
3. NTLM Relay (Responder + ntlmrelayx) -> SMB/LDAP
4. DCSync (DS-Replication-Get-Changes*)
5. Golden/Silver Ticket forge + uso
6. RBCD write msDS-AllowedToAct + S4U2self
7. AD CS ESC1/ESC4 exploit (Certipy)
8. Lateral: PsExec/WMI/WinRM/RDP con creds
9. Pivot: SSH -L/-R/-D + Chisel + Ligolo-ng
10. Persistencia Linux/Windows + cleanup.

## 5. Profundidad: qué pasa por dentro

AD es grafo de confianza: objetos (user, computer, group, GPO), edges (MemberOf, AdminTo, HasSession, AllowedToDelegate, DCSync, WriteDacl, WriteOwner, ForceChangePassword, AddMember, GPOLink). BloodHound/SharpHound ingesta -> grafo -> rutas a DA. Kerberos: TGT (AS-REP) -> ST (TGS-REP) -> PAC (groups/SID). RC4 vulnerable a Kerberoasting (offline crack TGS); AES256 resistente. SPN = service/host:port; cuentas servicio = targets. AS-REP Roasting: cuentas sin pre-auth (UF_DONT_REQUIRE_PREAUTH). NTLM Relay: LLMNR/NBT-NS/WPAD poisoning -> desafío -> relay a SMB/LDAP/HTTP/AD CS. DCSync: replicación GetNCChanges (DS-Replication-Get-Changes*). GPO: SYSVOL scripts + GPP cpassword (AES estático descifrable). ACLs: GenericAll = control total; WriteDacl = cambiar permisos; WriteOwner = tomar ownership; ForceChangePassword = reset pwd; AddMember = agregar a grupo. Delegation: unconstrained (TrustedForDelegation) -> cualquiera; constrained (msDS-AllowedToDelegateTo) -> servicios específicos; RBCD (msDS-AllowedToActOnBehalfOfOtherIdentity) -> resource-based. AD CS: ESC1 (Enroll Agent), ESC4 (vulnerable template), ESC8 (NTLM Relay HTTP). Lateral: PsExec (ADMIN$/IPC$), WMI (DCOM/RPC), WinRM (5985/5986), RDP (3389), PtH/PtT. Persistence: Run/RunOnce, services, tasks, WMI, SSH keys, cron, systemd. Pivot: SSH (-L local, -R remote, -D SOCKS), Chisel (HTTP/WS), Ligolo-ng (TUN), Proxychains (SOCKS chain). Exfil: DNS (base32/hex), HTTPS (domain fronting), ICMP, SMB. Cleanup: timestomp (set timestamp), wevtutil cl (clear logs), artifact removal.

## 6. Configuración avanzada y rendimiento

CrackMapExec/SMBMap para enum masivo. BloodHound CE (neo4j) + custom queries (Cypher). Rubeus/Kekeo para Kerberos. Certipy/Coercer/PetitPotam para AD CS/NTLM Relay. Impacket (secretsdump, wmiexec, atexec, smbexec). Proxychains4 + SSHuttle + Ligolo-ng para pivot chains. OPSEC: no tocar LSASS directo (PPL), usar handles duplicados.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| Kerberoasting sin crack | hash inútil | hashcat -m 13100 + wordlist + rules |
| AS-REP Roasting sin cuentas | pre-auth enabled | enum UF_DONT_REQUIRE_PREAUTH |
| NTLM Relay bloqueado | SMB signing + EPA | enum signing status + target LDAP/HTTP |
| DCSync denied | permisos DS-Replication | verificar nTSecurityDescriptor |
| Golden Ticket falla | krbtgt rotado | verificar versión actual + historial |
| RBCD no funciona | msDS-AllowedToAct mal seteado | verificar SID delegado |
| AD CS ESC1 | manager approval | remover enroll agent |
| GPO cpassword | descifrado | eliminar GPP passwords + AES |
| Lateral PsExec | ADMIN$ bloqueado | WMI/WinRM/RDP alternativo |
| Persistencia detectada | AV/EDR | living off the land (LOLBins) |
| Pivot SSH falla | AllowTcpForwarding no | Chisel/Ligolo-ng |
| Exfil DNS | egress block | HTTPS/ICMP alternativo |

## 8. Seguridad, legal y alcance

AD: solo dominio de prueba/lab. Kerberoasting/AS-REP/DCSync/Golden Ticket/Silver Ticket/PtH/PtT/Overpass: solo lab. NTLM Relay: solo lab con Responder/ntlmrelayx. GPO/ACL/Delegation/AD CS: solo lab. Lateral movement: solo sistemas en alcance. Persistencia: solo lab, limpiar tras prueba. Pivot: solo red autorizada. Exfil: solo datos de prueba. Cleanup: obligatorio.

---

## 9. Ejercicios

1. BloodHound ingesta completa lab AD
2. Kerberoasting + AS-REP Roasting + crack hashcat
3. NTLM Relay (Responder + ntlmrelayx) -> SMB/LDAP
4. DCSync (DS-Replication-Get-Changes*)
5. Golden/Silver Ticket forge + uso
6. RBCD write msDS-AllowedToAct + S4U2self
7. AD CS ESC1/ESC4 exploit (Certipy)
8. Lateral: PsExec/WMI/WinRM/RDP con creds
9. Pivot: SSH -L/-R/-D + Chisel + Ligolo-ng
10. Persistencia Linux/Windows + cleanup.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - Sistemas y redes]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
