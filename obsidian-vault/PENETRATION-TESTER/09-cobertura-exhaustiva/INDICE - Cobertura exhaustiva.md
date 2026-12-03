---
titulo: INDICE - Cobertura exhaustiva
tags: [pentest, indice, cobertura-exhaustiva, kali]
tipo: indice
guias: 210
actualizado: 2026-11-30
---

# 🧱 Cobertura exhaustiva de Penetration Tester

**210 guías largas** con 10 secciones: mentalidad, teoría, comandos, flujo en Kali, profundidad, configuración, errores, legal, ejercicios y relaciones. [[PENETRATION-TESTER]] · [[SOFTWARE-ENGINEERING]] · [[INDICE - SO y redes profundo]]

## Cómo usar este bloque

1. Confirmá autorización y ventana antes de ejecutar cualquier cosa.
2. Montá el laboratorio y tomá snapshot limpio.
3. Leé la teoría, ejecutá el flujo y compará contra la tabla de errores.
4. Hacé los ejercicios sin copiar; pasá la nota a `estado: dominada` cuando la domines.

## A. Metodología, legal y gobierno (12)

| Guía |
|---|
| [[Alcance, reglas de compromiso y matriz de autorización]] |
| [[Marcos legales y cumplimiento en pentest (GDPR, PCI DSS, HIPAA, SOC 2)]] |
| [[Protocolo de comunicación y escalado con el cliente]] |
| [[Cadena de custodia y manejo de evidencia]] |
| [[Divulgación responsable y coordinada de vulnerabilidades]] |
| [[Retest y verificación de remediación]] |
| [[Modelado de amenazas con STRIDE, LINDDUN y PASTA]] |
| [[MITRE ATT&CK, CAPEC y CWE aplicados a pentest]] |
| [[Red team, blue team y purple team: diferencias y ejercicios]] |
| [[Amenazas internas y escenarios insider]] |
| [[Ingeniería social y phishing autorizado]] |
| [[Seguridad física y acceso a instalaciones autorizado]] |

## B. OSINT y reconocimiento avanzado (12)

| Guía |
|---|
| [[Google dorks avanzados y operadores de búsqueda]] |
| [[OSINT en repositorios de código y secretos expuestos]] |
| [[Certificate transparency y enumeración de subdominios]] |
| [[Shodan, Censys y FOFA para superficie expuesta]] |
| [[Fingerprinting de tecnologías web y cabeceras]] |
| [[Enumeración de usuarios, correos y contraseñas filtradas]] |
| [[WHOIS, RDAP, ASN y bloques de IP]] |
| [[Metadatos, EXIF y documentos expuestos]] |
| [[Superficie de ataque en terceros y supply chain]] |
| [[Reconocimiento pasivo de APIs y endpoints olvidados]] |
| [[Subdomain takeover: detección y validación]] |
| [[Mapa de superficie y inventario de activos]] |

## C. Escaneo y evasión de red (10)

| Guía |
|---|
| [[Técnicas de escaneo TCP: SYN, ACK, FIN, NULL y Xmas]] |
| [[Escaneo UDP y servicios sin respuesta]] |
| [[Idle zombie scan y suplantación de IP]] |
| [[Fingerprinting de SO y servicios con Nmap]] |
| [[Evasión de firewalls e IDS con fragmentación y timing]] |
| [[Nmap NSE: scripting seguro y selectivo]] |
| [[masscan y escaneos de gran escala responsables]] |
| [[IPv6: descubrimiento y escaneo eficiente]] |
| [[Load balancers, CDN y WAF: interpretación de resultados]] |
| [[Port knocking y servicios ocultos]] |

## D. Gestión de vulnerabilidades y priorización (10)

| Guía |
|---|
| [[CVSS v3.1 y v4.0: cálculo y matices]] |
| [[EPSS, KEV y VEX: priorización basada en explotación]] |
| [[CWE y raíces comunes de vulnerabilidades]] |
| [[SAST, DAST, IAST y SCA en el ciclo de pentest]] |
| [[Fuzzing con AFL++ y libFuzzer para validar hipótesis]] |
| [[Triaje avanzado de falsos positivos y falsos negativos]] |
| [[Gestión de secretos y detección de credenciales en repositorios]] |
| [[SBOM y cadena de suministro de software]] |
| [[Escaneo de vulnerabilidades con Nessus, OpenVAS y nuclei]] |
| [[Ciclo de vida del hallazgo y SLAs de remediación]] |

## E. Web y API avanzado (21)

| Guía |
|---|
| [[Inyección SQL avanzada: blind, time-based y out-of-band]] |
| [[Inyección NoSQL, LDAP, XPath y ORM]] |
| [[Server-side template injection (SSTI)]] |
| [[XML External Entity (XXE) y entidades externas]] |
| [[Deserialización insegura en Java, Python y .NET]] |
| [[Subida de archivos y webshells controlados]] |
| [[Path traversal, LFI y RFI]] |
| [[XSS DOM y mutation XSS]] |
| [[CSP, HSTS y cabeceras de seguridad: burla y defensa]] |
| [[Broken access control: IDOR, BOLA y BFLA]] |
| [[JWT: algoritmos, claves y confusion attacks]] |
| [[OAuth 2.0 y OpenID Connect: flujos y abusos]] |
| [[SAML y XML signature wrapping]] |
| [[SSRF a metadata y servicios internos]] |
| [[CSRF y SameSite en aplicaciones modernas]] |
| [[CORS mal configurado y consumo cross-origin]] |
| [[HTTP request smuggling y desync]] |
| [[Race conditions y fallos de lógica de negocio]] |
| [[GraphQL: introspección, batching y depth attacks]] |
| [[WebSockets y canales en tiempo real]] |
| [[Prototype pollution y ataques client-side]] |

## F. Sistemas, identidad y postexplotación (19)

| Guía |
|---|
| [[Active Directory: enumeración y rutas con BloodHound]] |
| [[Kerberoasting y AS-REP roasting]] |
| [[Golden, silver y diamond tickets]] |
| [[Pass-the-Hash, Pass-the-Ticket y Overpass-the-Hash]] |
| [[DCSync y volcado de NTDS.dit]] |
| [[NTLM relay y firmado SMB]] |
| [[LLMNR, NBT-NS y WPAD: captura y defensa]] |
| [[Abuso de GPO, ACLs y delegación en AD]] |
| [[AD CS: certificados y plantillas vulnerables]] |
| [[Movimiento lateral con PsExec, WMI y WinRM]] |
| [[Persistencia en Windows sin destruir evidencia]] |
| [[Persistencia en Linux y rootkits de usuario]] |
| [[Credenciales en memoria, LSASS y Credential Guard]] |
| [[Túneles, proxies y pivoting avanzado]] |
| [[Exfiltración controlada de datos y DLP]] |
| [[Limpieza, desinstalación y acta de cierre]] |
| [[macOS y entornos mixtos: pentest básico]] |
| [[Dispositivos de red y SNMP]] |
| [[IoT, OT y SCADA: consideraciones de pentest]] |

## G. Inalámbrico, VoIP y VPN (8)

| Guía |
|---|
| [[Wi-Fi WPA2 y WPA3: PMKID, handshake y WPS]] |
| [[Evil twin, deauth y redes corporativas EAP]] |
| [[Bluetooth y BLE: reconocimiento y abuso]] |
| [[RFID, NFC y cerraduras electrónicas]] |
| [[VoIP: SIP, extensiones y eavesdropping]] |
| [[VPN: IPsec, WireGuard y OpenVPN]] |
| [[DNS tunneling y canales encubiertos]] |
| [[BGP y enrutamiento: riesgos y validación]] |

## H. Cloud, contenedores y CI/CD (16)

| Guía |
|---|
| [[AWS IAM: enumeración y escalada de privilegios]] |
| [[AWS S3, EC2 metadata y SSRF]] |
| [[AWS Lambda, CloudFormation y Secrets Manager]] |
| [[Azure Entra ID, RBAC y managed identities]] |
| [[Azure Storage, Key Vault y Azure AD Connect]] |
| [[GCP IAM, service accounts y metadata server]] |
| [[GKE, Cloud Storage y carga de workloads]] |
| [[Kubernetes avanzado: API server, etcd y admisión]] |
| [[Escape de contenedores y privileged pods]] |
| [[Docker socket, imágenes y supply chain]] |
| [[CI-CD: GitHub Actions, GitLab CI y Jenkins]] |
| [[Secretos en pipelines y OIDC]] |
| [[Infrastructure as Code: Terraform y CloudFormation]] |
| [[Serverless y event-driven: superficie de ataque]] |
| [[Cloud detection: CloudTrail, GuardDuty y SIEM]] |
| [[Multi-cloud y confusión de identidades]] |

## I. Binarios, reversing y exploit (15)

| Guía |
|---|
| [[Ensamblador x86-x64 y calling conventions]] |
| [[Formatos ELF y PE: secciones, carga y símbolos]] |
| [[Depuración con gdb, radare2 y Ghidra]] |
| [[Análisis dinámico y anti-debug]] |
| [[Stack overflow y ROP]] |
| [[Heap exploitation: use-after-free y tcache]] |
| [[Format string y desbordamientos de entero]] |
| [[Mitigaciones modernas: ASLR, NX, canarios, PIE y CFG]] |
| [[Shellcoding y carga útil responsable]] |
| [[Fuzzing avanzado y crash triage]] |
| [[Firmware y hardware: binwalk, UART y JTAG]] |
| [[Análisis de malware en laboratorio aislado avanzado]] |
| [[Kernel exploits y BYOVD]] |
| [[Errores criptográficos en pentest y revisión]] |
| [[Ofuscación, empaquetado y unpacking]] |

## J. Entrega, carrera y operación (13)

| Guía |
|---|
| [[Reporte ejecutivo: estructura y métricas]] |
| [[Reporte técnico: ficha de hallazgo y evidencia]] |
| [[Redacción de PoC y reproducibilidad]] |
| [[Comunicación durante la prueba y aftercare]] |
| [[Propuestas, alcance y presupuesto]] |
| [[Bug bounty: plataformas y estrategia]] |
| [[CTFs y laboratorios recomendados]] |
| [[Certificaciones y rutas de carrera avanzadas]] |
| [[Portafolio y write-ups sanitizados]] |
| [[Purple team y detección engineering]] |
| [[Threat hunting e incident response para pentester]] |
| [[Preparación de entrevistas técnicas]] |
| [[IA y LLM en pentest: prompt injection y abuso]] |

## NET. Fundamentos y encapsulación (5)

| Guía |
|---|
| [[Topologías y medios de transmisión: estrella, malla, bus, anillo, lomo-hoja; cable UTP Cat5e-6-6a, fibra monomodo-multimodo, inalámbrico 802.11]] |
| [[Modelo OSI 7 capas: función, puntos de fallo y ataque por capa]] |
| [[Modelo TCP-IP 4 capas: equivalencia con OSI y encapsulación PDU]] |
| [[Encapsulación y desencapsulación: bits, tramas, paquetes, segmentos TCP, datagramas UDP, payload]] |
| [[MTU y fragmentación: 1500 B, DF, fragmentación IPv4, PMTUD, evasión por fragmentación]] |

## NET. Direccionamiento y subredes (3)

| Guía |
|---|
| [[Sistemas numéricos y operaciones bitwise para máscaras y banderas]] |
| [[IPv4: estructura, clases históricas, CIDR, VLSM, rangos especiales (RFC1918, loopback, APIPA, CGNAT, multicast, broadcast)]] |
| [[IPv6: estructura 128 bits, tipos (GUA, ULA, Link-Local, Multicast, loopback), SLAAC, NDP, RA-DHCPv6 spoofing, mitm6]] |

## NET. Enrutamiento y conmutación (4)

| Guía |
|---|
| [[Capa 2: MAC, OUI, tabla CAM, unicast-broadcast-multicast, STP-RSTP, port security]] |
| [[Capa 3: tablas de enrutamiento, distancia administrativa, longest prefix match, estáticas, default, RIP-OSPF-EIGRP-BGP, hijacking y RPKI]] |
| [[NAT, PAT y port forwarding: estático, dinámico, sobrecarga, limitación de entrantes, exposición de servicios]] |
| [[VLANs y segmentación: 802.1Q, trunk vs access, native VLAN, inter-VLAN routing, contención de movimiento lateral]] |

## NET. Protocolos capa enlace/red (3)

| Guía |
|---|
| [[ARP: resolución, caché, spoofing-poisoning para MitM y DoS local]] |
| [[DHCP: DORA, concesiones, starvation, rogue server, option 121-3 para inyección de rutas-DNS]] |
| [[ICMP: tipos-códigos, ping sweep, túnel ICMP, filtrado y evasión]] |

## NET. Protocolos capa transporte (3)

| Guía |
|---|
| [[TCP: cabecera, flags, 3-way handshake, cierre, estados, SYN flood, window scaling]] |
| [[UDP: sin conexión, ambigüedad en escaneo, amplificación-reflexión (DNS, NTP, SNMP)]] |
| [[Puertos: well-known, registrados, efímeros; IANA y uso ofensivo]] |

## NET. Protocolos capa aplicación (7)

| Guía |
|---|
| [[DNS: jerarquía, resolvers, caché-TTL, registros (A,AAAA,CNAME,MX,TXT,NS,PTR,SOA,SRV), AXFR, takeover, spoofing, túnel DNS]] |
| [[HTTP-HTTPS-TLS: métodos, códigos, cabeceras, cookies, keep-alive, handshake, X.509, SNI, versiones débiles, cipher suites]] |
| [[SMB-NetBIOS: puertos 445-137-139, shares, permisos, null sessions, LLMNR-NBT-NS poisoning, NTLM relay, SMB signing]] |
| [[LDAP-LDAPS: 389-636, consultas, anonymous bind, channel binding, LDAP signing]] |
| [[Kerberos: 88, KDC AS-TGS, TGT, TGS, PAC, SPN, RC4 vs AES, Kerberoasting, AS-REP Roasting]] |
| [[SNMP: 161-162, community strings public-private v1-v2c, enumeración de dispositivos]] |
| [[Acceso remoto y transferencia: SSH 22 (keys, port forwarding), RDP 3389 (NLA, BlueKeep), FTP-SFTP-FTPS, SMTP-IMAP-POP3, Telnet]] |

## NET. Dispositivos y perímetro (6)

| Guía |
|---|
| [[Switches y routers: conmutación vs enrutamiento, ACLs, hardening de gestión (SSH, RBAC, logs)]] |
| [[Firewalls: stateless, stateful, NGFW, default deny, implicit deny, orden de reglas]] |
| [[WAF: inspección HTTP-HTTPS, firmas, inyección-XSS, rate limiting, evasión-ofuscación]] |
| [[IDS-IPS: firmas vs anomalías, alertas, bloqueo inline, evasión de firmas]] |
| [[Proxies y balanceadores: forward (TLS inspection, PAC), reverse (terminación TLS, X-Forwarded-For), L4-L7, health checks, session persistence]] |
| [[VPN: IPsec IKEv1-v2 AH-ESP transport-tunnel, WireGuard, SSL-TLS VPN (OpenVPN), vulnerabilidades en appliances]] |

## NET. Escaneo y análisis (4)

| Guía |
|---|
| [[Descubrimiento de host: ARP, ICMP echo-timestamp, TCP SYN-ACK]] |
| [[Escaneo TCP-UDP: SYN stealth, connect, UDP, ACK (firewall mapping), FIN-NULL-Xmas, idle-zombie]] |
| [[Banner grabbing, detección de versiones, OS fingerprinting]] |
| [[Captura y análisis: Wireshark-tcpdump, display vs capture filters, TCP-HTTP stream, handshakes, retransmisiones, RST, cleartext]] |

## NET. Pivoteo y túneles (3)

| Guía |
|---|
| [[Concepto de pivoteo: host con doble NIC (DMZ-interna) para alcanzar segmentos no accesibles]] |
| [[Port forwarding SSH: local (-L), remoto (-R), dinámico-SOCKS (-D)]] |
| [[Herramientas de túnel: SSH, Chisel (HTTP-WS), Ligolo-ng (TUN), Proxychains (encadenamiento SOCKS-HTTP)]] |

## LINUX. Arquitectura kernel (3)

| Guía |
|---|
| [[User space vs Kernel space: rings CPU, memoria aislada, syscalls (execve, open, read, write, socket, clone, ptrace), strace-ltrace]] |
| [[Módulos del kernel: lsmod, modprobe, insmod, rmmod, kernel panics, vulns a nivel kernel]] |
| [[Aislamiento y virtualización: namespaces (PID,NET,MNT,UTS,IPC,USER), cgroups (CPU,mem,I-O), contenedores y escapes]] |

## LINUX. Sistema de archivos (3)

| Guía |
|---|
| [[FHS: -etc,-var,-tmp,-dev,-proc,-sys,-root,-home,-opt,-usr,-bin,-sbin,-lib,-mnt,-media]] |
| [[FS: ext4,xfs,btrfs,tmpfs,procfs,sysfs; inodos, hard-symlinks, xattr (chattr-lsattr), montajes nosuid-noexec-nodev]] |
| [[Permisos clásicos y avanzados: rwx, chmod-chown-chgrp-umask, SUID-SGID-Sticky, capabilities (getcap-setcap), ACLs (getfacl-setfacl)]] |

## LINUX. Shell y scripting (4)

| Guía |
|---|
| [[Shells: bash-sh-zsh; variables (PATH,HOME,USER,IFS,LD_PRELOAD,LD_LIBRARY_PATH), .bashrc-.bash_profile-etc-profile]] |
| [[Redirección, pipes, control de procesos: >,>>,2>&1,&>,-,tee,&,jobs,fg,bg,nohup,screen-tmux]] |
| [[Procesamiento de texto: grep,egrep,awk,sed,cut,sort,uniq,tr,xargs,find,locate]] |
| [[Scripting Bash: variables, condicionales, bucles, funciones, args-exit codes, scripts de enumeración-automatización]] |

## LINUX. Procesos y logs (5)

| Guía |
|---|
| [[Ciclo de vida: PID,PPID,UID-EUID-SUID,GID-EGID, estados, señales (15,9,2,1), ps-top-htop-pgrep-pkill-lsof]] |
| [[Systemd: systemctl, unidades .service-.timer-.socket, SysVinit, demonios]] |
| [[Tareas programadas: cron (-etc-crontab,-etc-cron.d,-var-spool-cron), anacron, systemd timers]] |
| [[Red local: ss,netstat,ip,arp,-etc-hosts,-etc-resolv.conf,iptables-nftables,ufw]] |
| [[Logs: -var-log-auth.log-secure, syslog-messages, cron, journalctl, rastro de intrusión]] |

## LINUX. Privesc y persistencia Linux (3)

| Guía |
|---|
| [[Enumeración local: usuario, grupos, kernel, red, procesos, cron, permisos débiles, env, credenciales]] |
| [[Vectores clásicos: sudo NOPASSWD, SUID-SGID, capabilities, cron root, PATH hijacking, LD_PRELOAD, kernel exploits]] |
| [[Persistencia básica: SSH authorized_keys, cron, systemd, .bashrc-.profile, cuentas-grupos]] |

## WIN. Arquitectura Windows (5)

| Guía |
|---|
| [[User-Kernel mode, Win32, procesos clave (csrss,winlogon,services,lsass,svchost), árbol de procesos]] |
| [[Consola, PowerShell, WMI: cmd.exe (net,sc,tasklist,whoami,icacls), PS cmdlets-objetos-execution policy-AMSI-transcription, WMI-CIM]] |
| [[Registro: HKLM,HKCU,HKU,HKCR,HKCC; Run-RunOnce, Services, políticas, credenciales almacenadas]] |
| [[Identidad, tokens, privilegios: SID, grupos, integrity levels, access tokens, SeImpersonate,SeDebug,SeBackup,SeTakeOwnership]] |
| [[Credenciales locales: SAM, DPAPI, DCC2, LSASS, Credential Guard]] |

## WIN. Servicios y red Windows (3)

| Guía |
|---|
| [[Servicios y tareas: sc.exe-Get-Service, permisos débiles, schtasks-Register-ScheduledTask]] |
| [[Red y compartición: netsh advfirewall-Get-NetFirewallRule, ipconfig-route-netstat-Get-NetTCPConnection, SMB shares, NTFS vs share perms]] |
| [[Logs y telemetría: Event Viewer (Security,System,Application), PowerShell, Sysmon-Operational]] |

## WIN. Privesc y persistencia Windows (3)

| Guía |
|---|
| [[Enumeración local: whoami -priv -groups, servicios, tareas, registry, parches, archivos, variables]] |
| [[Vectores clásicos: unquoted service paths, permisos débiles servicio-binario, service DLL hijacking, token impersonation, SeDebug, SeBackup-SeRestore, AlwaysInstallElevated, DLL hijacking, kernel expl]] |
| [[Persistencia: Run-RunOnce, servicios maliciosos, tareas, WMI event subscriptions, DLL hijacking, cuentas locales]] |

## AD. Active Directory (7)

| Guía |
|---|
| [[Estructura: objetos, atributos, OU, dominios, árboles, bosques, DCs, SYSVOL, NETLOGON]] |
| [[GPO: enlace, herencia, aplicación, scripts inicio-cierre, GPP]] |
| [[Trusts: parent-child, tree-root, external, forest, dirección, transitividad]] |
| [[Protocolos AD: LDAP-LDAPS 389-636 (anonymous bind, signing, channel binding), NTLM (challenge-response, v1-v2, NetNTLM, SMB signing), Kerberos 88 (KDC AS-TGS, TGT, TGS, PAC, SPN, RC4-AES)]] |
| [[Enumeración y grafos: usuarios, grupos privilegiados (DA,EA,Schema,Account-Backup Operators), equipos, SPNs, ACLs, sesiones, BloodHound-SharpHound (nodos, aristas, rutas a DA)]] |
| [[Ataques AD: LLMNR-NBT-NS poisoning, NTLM Relay, Kerberoasting, AS-REP Roasting, PtT, Overpass-the-Hash-Key, Golden-Silver Ticket, PtH, DCSync, ACL abuse (GenericAll-WriteDacl-WriteOwner-ForceChangePas]] |
| [[Movimiento lateral: SMB-WinRM-WMI-PSRemoting-RDP con creds-tickets válidos, salto entre segmentos]] |
