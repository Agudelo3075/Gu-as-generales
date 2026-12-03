---
titulo: "Linux — redes y firewall nativo"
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
  - "[[Redes — enrutamiento, NAT e ICMP]]"
  - "[[Redes — firewalls, IDS y segmentacion]]"
  - "[[Linux — sistema de archivos, proc y memoria]]"
  - "[[Security Groups]]"
  - "[[NACL]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Linux — redes y firewall nativo — Guía detallada 🧰

> iproute2, resolución de nombres, netfilter/nftables y herramientas de red desde la terminal. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Linux es un router accidental: casi cualquier equipo con dos interfaces puede enrutar, filtrar y traducir direcciones. Saber `ip`, `ss` y `nft` te permite entender la red desde el propio host y armar túneles en el laboratorio sin dependencias externas.

El viejo `ifconfig`, `netstat` e `iptables` siguen existiendo en muchos sistemas, pero `iproute2` y `nftables` son el presente. Un pentester debe manejar ambos porque se va a encontrar con los dos en cliente.

## 2. Base teórica

**iproute2:** `ip addr` (direcciones), `ip link` (interfaces), `ip route` (rutas), `ip neigh` (ARP/ND), `ip rule` (policy routing), `ip netns` (namespaces de red).

**nftables:** tablas (`filter`, `nat`, `route`), cadenas con hooks (`input`, `forward`, `output`, `prerouting`, `postrouting`), prioridades y políticas (`accept`/`drop`). Reglas por familia `inet` (IPv4+IPv6).

**iptables legado:** cadenas INPUT/FORWARD/OUTPUT, tablas filter/nat/mangle, `-j ACCEPT/DROP/REJECT/LOG`.

**Resolución:** `/etc/resolv.conf`, `/etc/hosts`, `/etc/nsswitch.conf`, `getent hosts`, `systemd-resolved`, `resolvectl`.

**Herramientas:** `ss -tulpn` (sockets), `curl`, `wget`, `nc`, `socat`, `ethtool`, `mtr`, `traceroute`, `arping`.

**Netfilter y contenedores:** Docker inserta reglas iptables/nftables para NAT y publicación de puertos; entenderlas evita confundir "el puerto no responde" con "el firewall lo bloquea".

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `ip -br a` | interfaces y direcciones |
| `ip route get 8.8.8.8` | qué ruta se usa |
| `ip neigh show` | caché ARP |
| `ip netns add lab` | crear namespace |
| `ip link set eth0 up` | levantar interfaz |
| `ss -tulpn` | puertos en escucha y proceso |
| `ss -tan state established` | conexiones establecidas |
| `resolvectl status` | DNS del sistema |
| `getent hosts dominio` | resolver con NSS |
| `cat /etc/hosts` | resolución local |
| `sudo nft list ruleset` | reglas actuales |
| `sudo nft add rule inet filter input tcp dport 22 accept` | permitir SSH |
| `sudo nft add rule inet filter input drop` | política drop |
| `sudo iptables -L -n -v` | reglas legadas |
| `sudo tcpdump -i any port 53` | DNS en vivo |
| `ethtool eth0` | velocidad y duplex |

## 4. Flujo práctico en Kali

1. En tu Kali con dos interfaces, mirá `ip -br a` y `ip route`
2. Creá `ip netns add lab` y mové una interfaz virtual
3. Verificá que el namespace no tiene Internet hasta que hagas MASQUERADE
4. Levantá un `python3 -m http.server` y confírmalo con `ss -tulpn`
5. Escribí una regla `nft` que bloquee ICMP y comprobá con `ping`
6. Borrá la regla y documentá el cambio.

## 5. Profundidad: qué pasa por dentro

`ip route get <IP>` responde por qué interfaz sale un paquete: es el primer comando ante "no conecta". Muchos fallos son rutas por defecto duplicadas (Kali con NAT + Internal).

Policy routing (`ip rule`) permite tener dos tablas de rutas: por ejemplo, salir por la interfaz de laboratorio solo para `10.10.0.0/16` y por NAT para el resto. Es la forma limpia de evitar el problema anterior.

`nftables` evalúa reglas en orden y las cadenas tienen política por defecto. Un `drop` al final sin `ct state established,related accept` corta las respuestas de conexiones salientes: es el error más común al endurecer.

Netfilter tiene cuatro puntos de interceptación relevantes: prerouting (antes de enrutar), input (al host), forward (atravesando), output (saliendo). Saber dónde aplicar una regla evita reglas inútiles.

Docker y Kubernetes programan estas tablas por vos. Si haces `nft flush ruleset` en un host con contenedores, rompés su red: documentá siempre el estado previo con `nft list ruleset > backup.nft`.

## 6. Configuración avanzada y rendimiento

Usá `nft monitor` para ver cambios de reglas en vivo: en un entorno con Docker, observás cómo se crean cadenas al publicar puertos.

`conntrack -L` muestra el state table: útil para entender NAT y para diagnosticar por qué una respuesta no llega.

En IPv6, `ip -6` y `nft` familia `ip6`; no asumas que las reglas IPv4 cubren IPv6: es un error de segmentación frecuente.

Para pruebas de firewall, combiná `nmap -sS`, `nmap -sA` (ACK) y `nmap -sF` (FIN) para inferir `drop` vs `reject` vs `filter`.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `ping falla` | ruta o firewall | `ip route get`, `nft list ruleset` |
| `ss no muestra el puerto` | proceso en otro namespace o IPv6 | `ss -tulpn46` |
| `nft dice "command failed"` | sintaxis o familia incorrecta | `nft list ruleset` y probar con `nft -c` |
| `DNS no resuelve` | resolv.conf o systemd-resolved | `resolvectl status`, `getent hosts` |
| `perdí la red de Docker` | flush de reglas | restaurar con `nft -f backup.nft`. |

## 8. Seguridad, legal y alcance

Modificar reglas de firewall en un cliente cambia su superficie: solo con autorización y con backup previo. Un `flush` sin backup puede dejar un servidor inaccesible. En laboratorio, practicá hasta que sepas restaurar sin pensar.

---

## 9. Ejercicios

1. Explicá con `ip route get` por qué tu VM elige una interfaz
2. Creá un netns y aislá su red
3. Escribí reglas nft que permitan SSH y bloqueen ICMP
4. Diferenciá `drop` de `reject` con `nmap`
5. Guardá y restaurá un ruleset con `nft -f`.

---

## 10. Relaciones

[[Redes — enrutamiento, NAT e ICMP]] · [[Redes — firewalls, IDS y segmentacion]] · [[Linux — sistema de archivos, proc y memoria]] · [[Security Groups]] · [[NACL]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
