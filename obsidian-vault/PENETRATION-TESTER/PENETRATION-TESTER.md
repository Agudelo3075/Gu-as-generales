---
titulo: PENETRATION Tester — Mapa de especialización
tags:
  - pentest
  - moc
  - especialidad
  - ciberseguridad
tipo: moc
guias_base: 48
guias_detalladas: 24
guias_exhaustivas: 136
notas_implementadas: 208
actualizado: 2026-11-30
---

# Penetration Tester — Mapa de especialización 🎯

> Rama de especialización del stack. **48 guías base**, **24 guías detalladas** de SO/redes en **Kali Linux** y **136 guías exhaustivas** que cubren metodología, OSINT, red, web, AD, cloud, binarios, entrega y carrera. En total **208 guías** con el formato del [[SOFTWARE-ENGINEERING]]. Aquí no se esquematiza: se desarrolla.

## 🚀 Entradas rápidas

| Si quieres… | Abre |
|---|---|
| Entender el rol y las reglas | [[Rol del Penetration Tester]] → [[Ética, consentimiento y reglas de compromiso]] |
| Empezar a escanear | [[OSINT y reconocimiento pasivo]] → [[Enumeración de puertos y servicios con Nmap]] |
| Atacar web y APIs | [[SQLi detección y explotación]] → [[APIs REST y GraphQL]] |
| Cloud y contenedores | [[Pentest en AWS]] → [[Kubernetes RBAC y escape]] |
| Entregar el informe | [[Reporte ejecutivo y técnico]] |
| Preparar certificación | [[Certificaciones y rutas de carrera]] |
| Dominar SO y redes en Kali | [[INDICE - SO y redes profundo]] → [[Kali Linux — instalacion y configuracion profesional]] |
| Cobertura total del rol | [[INDICE - Cobertura exhaustiva]] (136 guías largas) |

## Los 8 módulos

| # | Módulo | Guías | Índice |
|---|---|---:|---|
| 01 | 🧭 Fundamentos y etica | 6 | [[INDICE - Fundamentos y etica]] |
| 02 | 🔎 Reconocimiento | 6 | [[INDICE - Reconocimiento]] |
| 03 | 🧪 Gestion de vulnerabilidades | 5 | [[INDICE - Gestion de vulnerabilidades]] |
| 04 | 🌐 Web y API | 9 | [[INDICE - Web y API]] |
| 05 | 🖥️ Sistemas y redes | 6 | [[INDICE - Sistemas y redes]] |
| 06 | ☁️ Cloud y movil | 6 | [[INDICE - Cloud y movil]] |
| 07 | 🧬 Binarios y reversing | 5 | [[INDICE - Binarios y reversing]] |
| 08 | 📄 Entrega y carrera | 5 | [[INDICE - Entrega y carrera]] |

## 🧠 Bloque profundo: SO y redes en Kali

Las 6 guías base del módulo 05 son el índice. Cuando quieras **saber todooooo** del entorno, seguí este bloque de 24 guías largas con teoría, comandos, flujo en Kali, profundidad interna, configuración avanzada, errores, legal, ejercicios y relaciones: [[INDICE - SO y redes profundo]].

| Grupo | Guías | Qué cubre |
|---|---:|---|
| A. Kali y laboratorio | 4 | Instalación profesional, herramientas por fase, red aislada, Bash/PowerShell |
| B. Linux en detalle | 5 | Usuarios/permisos/sudo, procesos/systemd, filesystem/proc/memoria, redes/nftables, escalada |
| C. Windows en detalle | 5 | Arquitectura/registry/servicios, AD/Kerberos, PowerShell/WMI, escalada, eventos y detección |
| D. Redes en detalle | 10 | OSI/TCP-IP, Ethernet/ARP/VLAN, CIDR, ruteo/NAT/ICMP, DNS, DHCP, TCP/UDP, HTTP/TLS, captura, firewalls/IDS |

**Sí, para este rol se trabaja en Kali Linux**: es el estándar de facto por compatibilidad y documentación. Podés usar Parrot o cualquier distro, pero acá los ejemplos, rutas de wordlists y comandos están pensados para Kali en VM con snapshots.

## 🧱 Bloque exhaustivo: que no se escape nada

Además de las bases y del bloque profundo, hay **136 guías largas** organizadas en 10 áreas. Cada una tiene las mismas 10 secciones y ejemplos concretos de Kali, con legal y ejercicios: [[INDICE - Cobertura exhaustiva]].

| Área | Guías | Qué cubre |
|---|---:|---|
| A. Metodología, legal y gobierno | 12 | RoE, evidencia, divulgación, STRIDE/PASTA, ATT&CK, red/purple team, ingeniería social |
| B. OSINT y reconocimiento avanzado | 12 | dorks, GitHub, CT logs, Shodan/Censys, fingerprints, metadatos, takeover, inventario |
| C. Escaneo y evasión de red | 10 | SYN/ACK/FIN/NULL/Xmas, UDP, idle scan, NSE, masscan, IPv6, WAF/CDN |
| D. Gestión de vulnerabilidades | 10 | CVSS v3.1/v4, EPSS/KEV/VEX, SAST/DAST/IAST/SCA, fuzzing, SBOM, SLAs |
| E. Web y API avanzado | 21 | SQLi OOB, NoSQL, SSTI, XXE, deserialización, JWT/OAuth/SAML, SSRF, smuggling, GraphQL |
| F. Sistemas, identidad y post | 19 | AD profundo, Kerberos, tickets, DCSync, lateral, persistencia, túneles, macOS, IoT/OT |
| G. Inalámbrico, VoIP y VPN | 8 | WPA2/3, EAP, Bluetooth, RFID, SIP, IPsec/WireGuard, DNS tunneling, BGP |
| H. Cloud, contenedores y CI/CD | 16 | AWS/Azure/GCP, Kubernetes, Docker, pipelines, IaC, serverless, detección cloud |
| I. Binarios, reversing y exploit | 15 | x86/x64, ELF/PE, gdb/r2/Ghidra, ROP, heap, mitigaciones, fuzzing, firmware, BYOVD |
| J. Entrega, carrera y operación | 13 | reportes, PoC, propuestas, bug bounty, CTFs, certificaciones, purple team, IA/LLM |

## 🧭 Ruta recomendada

1. **[[Rol del Penetration Tester]]** y **[[Ética, consentimiento y reglas de compromiso]]**: sin permiso no hay prueba.
2. **[[Metodologías PTES, ASVS y NIST 800-115]]** y **[[Modelo de amenazas y superficie de ataque]]**: proceso antes que herramientas.
3. **[[OSINT y reconocimiento pasivo]]** → **[[Enumeración de puertos y servicios con Nmap]]**: superficie y evidencia.
4. **[[Escaneo de vulnerabilidades]]** → **[[CVE, CVSS y priorización]]**: del ruido a la prioridad.
5. Módulos **Web y API**, **Sistemas y redes**, **Cloud**: profundidad técnica; para SO y redes, entrá por [[INDICE - SO y redes profundo]] y armá el laboratorio en [[Kali Linux — instalacion y configuracion profesional]].
6. Para cubrir el rol completo, seguí [[INDICE - Cobertura exhaustiva]]: 136 guías largas por área.
7. **[[Reporte ejecutivo y técnico]]** y **[[Comunicación con el cliente y seguimiento]]**: el valor se entrega.

## 🔗 Relación con el resto del vault

- [[SOFTWARE-ENGINEERING]] — índice maestro del stack (el pentest se apoya en redes, Docker, SQL, IA y observabilidad).
- [[Ingles]] — mapa de inglés; el vocabulario técnico está en [[INGLES-PARA-SOFTWARE-ENGINEERING]].
- [[PLAN-DE-GUIAS]] — convención para convertir guías base en guías completas.

## Temas que ya existían y se reutilizan

Los 24 nodos de seguridad del stack no se duplican: se enlazan desde las guías nuevas. Ejemplos: [[OWASP Top 10]], [[Inyección SQL]], [[XSS]], [[SSRF]], [[CSRF]], [[Broken auth]], [[Sensitive data exposure]], [[Security headers (CSP, HSTS)]], [[Hashing (bcrypt - Argon2)]], [[Cifrado (AES - RSA)]], [[KMS]], [[Gestión de secretos]], [[Principio de menor privilegio]], [[MFA]], [[WAF]], [[Rate limiting]], [[SAST - DAST - SCA]], [[Snyk - Dependabot - Trivy]], [[SBOM]], [[Container scanning]], [[Pentest]], [[GDPR - privacidad]], [[Auditoría]] y [[Deserialización insegura → OWASP A08]].

## Convención

- Cada guía lleva `tipo: guia`, `estado: completa` y las 10 secciones estándar del stack.
- `nivel`: conocer / entender / dominar. `estrella: true` marca los núcleos imprescindibles.
- Las 24 guías detalladas y las 136 exhaustivas usan las mismas 10 secciones y añaden tabla de errores y ejercicios; `nivel: dominar` y `estrella: true`.
- Los wikilinks funcionan por nombre de nota: las guías nuevas conviven con todo el vault (ver [[SOFTWARE-ENGINEERING]]).
