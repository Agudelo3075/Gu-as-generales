---
titulo: "Redes — enrutamiento, NAT e ICMP"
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
  - "[[Laboratorio de redes aislado]]"
  - "[[Linux — redes y firewall nativo]]"
  - "[[Redes — IP, subredes y CIDR]]"
  - "[[Redes — firewalls, IDS y segmentacion]]"
  - "[[Redes — captura con Wireshark y tcpdump]]"
  - "[[Túneles proxies y pivoting]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Redes — enrutamiento, NAT e ICMP — Guía detallada 🧰

> Cómo los paquetes cruzan redes: tablas de rutas, métricas, NAT, TTL y mensajes ICMP. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Enrutar es elegir la próxima salida. Si tu máquina no sabe dónde enviar un paquete, no hay aplicación que lo salve. NAT, por su parte, es la razón por la que tu laboratorio tiene Internet con una sola IP pública.

ICMP es el protocolo de "avisos": no transporta datos de aplicación, pero explica por qué algo falla (unreachable, time exceeded, fragmentation needed).

En pentest, `ip route get`, `ping` y `traceroute` son tus primeros tres comandos antes de culpar al servicio.

## 2. Base teórica

**Tabla de rutas:** destino, gateway (via), interfaz (dev), métrica. Selección por longest prefix match y menor métrica; ruta por defecto `0.0.0.0/0`.

**Tipos:** conectada (directa), estática, dinámica (RIP, OSPF, EIGRP, BGP). Distancia administrativa decide entre protocolos (conectada 0, estática 1, OSPF 110, RIP 120).

**TTL/Hop limit:** 64 en Linux, 128 en Windows; cada router resta 1; al llegar a 0 → ICMP Time Exceeded. `traceroute` usa eso.

**NAT:** SNAT (source, salida a Internet, también llamado masquerade), DNAT (destination, publicar un servicio), PAT/overload (muchos privados → una IP pública con puertos), NAT estático (1:1).

**ICMP tipos clave:** 0 Echo Reply, 3 Destination Unreachable (códigos: 0 red, 1 host, 3 puerto, 4 fragmentation needed), 8 Echo Request, 11 Time Exceeded, 5 Redirect.

**PMTUD:** DF bit + ICMP `frag needed` ajusta el MTU del camino. Si se bloquea ICMP, aparece el "black hole" de MTU.

**Policy routing:** `ip rule` + tablas multiples para salir por interfaces distintas según origen/destino.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `ip route` | tabla |
| `ip route get 8.8.8.8` | salida real |
| `ip route add 10.20.0.0/16 via 10.10.10.1` | ruta estática |
| `sudo sysctl -w net.ipv4.ip_forward=1` | habilitar forwarding |
| `sudo nft add rule inet nat postrouting oifname eth0 masquerade` | NAT de salida |
| `sudo nft add rule inet nat prerouting tcp dport 8080 dnat to 10.10.10.20:80` | publicar servicio |
| `ping -M do -s 1472 host` | probar MTU sin fragmentar |
| `traceroute -n host` | saltos sin DNS |
| `mtr host` | pérdida por salto |
| `sudo tcpdump -i eth0 icmp` | ver ICMP |
| `conntrack -L` | conexiones NAT |
| `ip rule show` | reglas de policy routing |

## 4. Flujo práctico en Kali

1. En tu lab con Kali de doble interfaz, mirá `ip route get` hacia la víctima y hacia Internet
2. Activá forwarding y MASQUERADE para que la víctima navegue
3. Agregá una ruta estática a una red inexistente y comprobá con `traceroute`
4. Publicá un `python3 -m http.server` de la víctima con DNAT desde Kali y accedé desde el host
5. Probá `ping -M do -s 1472` y bajá el tamaño hasta encontrar el MTU del camino
6. Guardá un backup con `nft list ruleset > backup.nft` y restaurá.

## 5. Profundidad: qué pasa por dentro

NAT no es seguridad, aunque cambie la topología: un puerto publicado vía DNAT es alcanzable igual. Muchos routers domesticos tienen UPnP que abre puertos automáticamente; en un pentest de red interna vale la pena enumerarlo.

`masquerade` es SNAT dinámico: usa la IP de la interfaz de salida y reescribe puertos. Si la IP cambia (DHCP), no hay que actualizar reglas.

El ICMP Redirect avisa "hay mejor ruta por otro router"; un atacante puede falsificarlo para redirigir tráfico (MitM). Muchos sistemas lo ignoran por eso.

Con dos rutas por defecto (NAT + Internal en Kali), el kernel elige una y el escaneo al laboratorio puede salir por la interfaz equivocada. `ip route get` lo revela en un segundo; `ip rule` lo resuelve limpio.

Los firewalls stateful permiten respuestas porque conntrack reconoce `established,related`. Si agregás un `drop` sin esa regla, cortás tus propias conexiones salientes: es el error más frecuente al configurar nftables.

## 6. Configuración avanzada y rendimiento

`nft monitor` muestra cambios de reglas en vivo: con Docker, verás cómo se crean cadenas al publicar puertos.

`conntrack -L` y `conntrack -E` explican por qué una respuesta no vuelve: si la entrada expiró, el paquete se descarta.

En entornos con túneles (WireGuard, OpenVPN, GRE), el MTU efectivo baja. Sumá `ip link set dev tun0 mtu 1420` y activá MSS clamp si hace falta.

Para BGP/OSPF reales, usá GNS3 con VyOS o FRRouting: ver cómo cambia la tabla al caer un link es la mejor escuela.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `la víctima no tiene Internet` | falta forwarding o NAT | `sysctl` + `nft masquerade` |
| `ruta elegida incorrecta` | dos default routes | `ip route get` y policy routing |
| `DNAT no funciona` | falta forward chain accept | revisar `nft list ruleset` |
| `traceroute muestra * * *` | ICMP bloqueado o ruta muerta | probing con TCP (`tcptraceroute`) |
| `página a medias tras VPN` | MTU/PMTUD roto | reducir MTU y clamp MSS. |

## 8. Seguridad, legal y alcance

Activar forwarding y NAT en una máquina conectada a una red ajena puede convertirte en un router no autorizado. Solo en tu laboratorio. Antes de tocar reglas en cliente, guardá backup y confirmá la ventana de cambio en la RoE.

---

## 9. Ejercicios

1. Explicá con `ip route get` por qué una IP sale por NAT y otra por Internal
2. Habilitá NAT para una VM del lab
3. Publicá un servicio con DNAT y verificá desde fuera
4. Determiná el MTU del camino con `ping -M do`
5. Capturá un ICMP Time Exceeded y un Destination Unreachable y explicá la diferencia.

---

## 10. Relaciones

[[Laboratorio de redes aislado]] · [[Linux — redes y firewall nativo]] · [[Redes — IP, subredes y CIDR]] · [[Redes — firewalls, IDS y segmentacion]] · [[Redes — captura con Wireshark y tcpdump]] · [[Túneles proxies y pivoting]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
