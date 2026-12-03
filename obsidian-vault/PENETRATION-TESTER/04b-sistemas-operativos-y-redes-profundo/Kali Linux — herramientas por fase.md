---
titulo: "Kali Linux — herramientas por fase"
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
  - "[[Kali Linux — instalacion y configuracion profesional]]"
  - "[[Laboratorio de redes aislado]]"
  - "[[Enumeración de puertos y servicios con Nmap]]"
  - "[[Escaneo de vulnerabilidades]]"
  - "[[Explotación responsable con Metasploit y Exploit-DB]]"
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - SO y redes profundo]]"
---

# Kali Linux — herramientas por fase — Guía detallada 🧰

> Inventario razonado de herramientas de Kali ordenadas por fase de pentest, con el comando mínimo de cada una. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Tener 600 herramientas no es una ventaja si no sabés cuál responde qué pregunta. Agrupalas por fase y aprendé una por categoría: `nmap` para puertos, `ffuf` para web, `sqlmap` para SQLi, `msfconsole` para explotación controlada, `tcpdump` para red. El resto se aprende cuando la situación lo pide.

Nunca ejecutes una herramienta que no hayas leído antes. En Kali todo está a un `apt install` de distancia, lo que hace tentador probar "a ver qué hace". Eso es exactamente cómo se rompe un servicio en producción.

La tabla de esta guía es tu mapa; la fuente de verdad es `--help` y el home del proyecto.

## 2. Base teórica

**Fases y categorías en Kali:** information gathering (`theharvester`, `dnsenum`, `whois`), enumeration (`nmap`, `masscan`, `nbtscan`), web (`ffuf`, `nikto`, `dirsearch`, `zaproxy`, `sqlmap`, `wpscan`), exploitation (`msfconsole`, `searchsploit`, `hydra`), wireless (`aircrack-ng`, `airodump-ng`, `wifite`), passwords (`john`, `hashcat`, `crackmapexec`), post-exploitation (`linpeas`, `winpeas`, `chisel`, `proxychains`), reversing (`gdb`, `radare2`, `ghidra`, `objdump`), forensics (`binwalk`, `volatility`, `exiftool`), reporting (`dradis`, `cherrytree`, `pandoc`).

**Metapaquetes:** `kali-linux-core`, `kali-linux-default`, `kali-linux-large`, `kali-linux-everything`. Instalar `everything` ocupa espacio y aumenta superficie; para estudio, `default` + herramientas puntuales alcanza.

**Actualización de plantillas:** `nuclei -update-templates`, `wpscan --update`, `searchsploit -u`. Una herramienta sin actualizar da falsos negativos; anotá la fecha de actualización en la evidencia.

**Alias útiles:** `alias ll='ls -lah'`, `alias nmapv='nmap -sV --open'`. Guardalos en `

/.bashrc` pero no los copies a un entorno de cliente sin revisarlos.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `nmap -sV --open -oA recon/host host` | enumeración con evidencia |
| `theharvester -d dominio -b all` | OSINT |
| `ffuf -u https://host/FUZZ -w /usr/share/wordlists/dirb/common.txt -fc 404` | directorios |
| `sqlmap -u 'url?id=1' --batch --risk=1` | SQLi en laboratorio |
| `nikto -h https://host` | checks web |
| `searchsploit producto` | exploits locales |
| `msfconsole -q` | consola Metasploit |
| `hydra -L users.txt -P pass.txt host ssh` | fuerza bruta en alcance |
| `hashcat -m 0 hash.txt /usr/share/wordlists/rockyou.txt` | cracking offline |
| `airodump-ng wlan0mon` | redes Wi-Fi |
| `sudo tcpdump -i eth0 -w cap.pcap` | captura |
| `linpeas.sh` | enumeración Linux post |
| `proxychains nmap -sT 10.0.0.5` | escaneo vía proxy |
| `exiftool archivo` | metadatos |
| `pandoc reporte.md -o reporte.pdf` | entregar informe |

## 4. Flujo práctico en Kali

1. Abrí tu `scope.md` y escribí qué está permitido
2. Elegí la fase en la que estás
3. Tomá una herramienta de esa fase y leé `-h`
4. Probala en tu VM víctima
5. Guardá salida y versión (`tool --version`)
6. Anotá en tu diario qué respondió y qué no
7. Repetí con la siguiente herramienta solo si la anterior no respondió la pregunta.

## 5. Profundidad: qué pasa por dentro

Kali organiza herramientas en el menú por categoría, pero ese menú es un catálogo, no un flujo. El flujo real es: OSINT → superficie → enumeración → hipótesis → validación → impacto → informe. Cada herramienta debe estar ligada a una hipótesis.

Los wordlists están en `/usr/share/wordlists/`: `rockyou.txt` (contraseñas, comprimido por defecto -> `gunzip rockyou.txt.gz`), `dirb/common.txt`, `wfuzz`. No todos son aptos para todo: usar rockyou contra un login con bloqueo es una forma rápida de hacer DoS.

`searchsploit` busca en Exploit-DB local; `msfconsole` tiene módulos con `Rank`. Leé siempre el `Rank` y las opciones antes de `run`. Un módulo `average` puede tumbar el servicio.

Las herramientas de wireless requieren adaptador en monitor mode y, en VM, passthrough USB. `airodump-ng` sin monitor mode simplemente no ve beacon frames.

En postexplotación, `linpeas`/`winpeas` generan muchísima salida. No la pegues tal cual al informe: filtrá lo relevante y verificá cada suggestion manualmente.

## 6. Configuración avanzada y rendimiento

Creá un `

/tools/` con scripts propios y un `README` que diga qué hace cada uno y contra qué entorno lo probaste. Con el tiempo, tus 10 scripts valen más que los 600 de Kali.

Usá `tmux` con una ventana por herramienta y guardá el log con `script -f sesion.txt` cuando hagas una prueba delicada: tenés la transcripción exacta sin depender de la memoria.

Para reproducibilidad, congelá versiones: `dpkg -l | grep -E 'nmap|nuclei|sqlmap' > herramientas.txt` y guardalo con la evidencia.

Si una herramienta se comporta raro, revisá variables de entorno y proxy: `env | grep -i proxy` suele explicar fallos de red "inexplicables".

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `command not found` | paquete no instalado | `sudo apt install <paquete>` |
| `nuclei no encuentra plantillas` | plantillas desactualizadas | `nuclei -update-templates` |
| `rockyou.txt no existe` | comprimido | `sudo gunzip /usr/share/wordlists/rockyou.txt.gz` |
| `msfconsole no abre módulo` | nombre cambiado | `search <palabra>` |
| `sqlmap se cuelga` | demasiadas peticiones | `--delay 1 --risk 1`. |

## 8. Seguridad, legal y alcance

Cada herramienta que lanzás deja rastro. Tené la RoE a mano y respetá ventana, ritmo y exclusiones. No probés una herramienta nueva directamente en el cliente: primero en tu laboratorio, siempre.

---

## 9. Ejercicios

1. Elegí 5 herramientas por fase y escribí qué pregunta responde cada una
2. Ejecutá `nmap`, `ffuf` y `tcpdump` contra tu VM y guardá salida con versión
3. Actualizá plantillas de `nuclei` y documentá la fecha
4. Creá tu `~/tools/README` con 3 scripts propios.

---

## 10. Relaciones

[[Kali Linux — instalacion y configuracion profesional]] · [[Laboratorio de redes aislado]] · [[Enumeración de puertos y servicios con Nmap]] · [[Escaneo de vulnerabilidades]] · [[Explotación responsable con Metasploit y Exploit-DB]] · [[PENETRATION-TESTER]] · [[INDICE - SO y redes profundo]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
