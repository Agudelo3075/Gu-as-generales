---
titulo: "Redes — IP, subredes y CIDR"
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
  - "[[Redes — modelo OSI y TCP-IP]]"
  - "[[Redes — enrutamiento, NAT e ICMP]]"
  - "[[Redes — DNS en detalle]]"
  - "[[Enumeración de puertos y servicios con Nmap]]"
  - "[[Laboratorio de redes aislado]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Redes — IP, subredes y CIDR — Guía detallada 🧰

> Calcular redes sin errores: bits, máscara, prefijo, broadcast, VLSM e IPv6. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Saber subnetear no es para exámenes: es para saber si un host es local o remoto, si una IP está en el alcance y por qué un /24 se parte en /26. Un error de máscara explica la mitad de los "no conecta".

Pensá en bits, no en números decimales. La máscara no es un dato decorativo: define qué bits son de red y cuáles de host.

En pentest, el CIDR delimita el alcance. Si el scope dice `10.10.10.0/24`, vos decidís cómo barrerlo y cómo agrupar resultados.

## 2. Base teórica

**IPv4:** 32 bits en 4 octetos. Dirección = red + host. Máscara `255.255.255.0` = `/24`. Broadcast es el último address de la subred (todos los bits de host en 1). Red es el primero (todos en 0).

**CIDR:** prefijo `/n` indica bits de red. `/24` = 256 direcciones (254 usables en redes tradicionales), `/25` = 128, `/26` = 64, `/30` = 4 (2 usables, típico en point-to-point), `/32` = host único.

**Rangos privados RFC1918:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Link-local `169.254.0.0/16`, loopback `127.0.0.0/8`, multicast `224.0.0.0/4`.

**VLSM:** subredes de distinto tamaño dentro de un bloque; ahorra direcciones.

**Sumarización/agregación:** agrupar varias redes en una sola ruta (ej. cuatro /24 → /22).

**IPv6:** 128 bits, notación hexadecimal, `/64` por red típica, direcciones globales `2000::/3`, link-local `fe80::/10`, multicast `ff00::/8`, anycast integrado. No hay broadcast; se usa multicast.

**Longest prefix match:** el router elige la ruta más específica, no la primera.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `ipcalc 10.10.10.0/26` | red, broadcast, hosts |
| `sipcalc 192.168.1.0/24` | cálculo detallado |
| `python3 -c "import ipaddress; print(list(ipaddress.ip_network('10.10.10.0/28').hosts()))"` | hosts en Python |
| `ip -4 addr show` | IP y prefijo |
| `ip route get 10.10.10.5` | ruta elegida |
| `ping -c 1 10.10.10.255` | broadcast (en lab) |
| `nmap -sn 10.10.10.0/24` | descubrimiento por ICMP/ARP |
| `ip -6 addr` | IPv6 |
| `ip -6 route` | rutas IPv6 |
| `whois IP` | propiedad de rango público |

## 4. Flujo práctico en Kali

1. Partí `10.10.10.0/24` en cuatro `/26` y anotá red, broadcast y primer/último host
2. Comprobá con `ipcalc`
3. Asigná un `/26` a cada VM de tu lab
4. Hacé que dos `/26` se comuniquen vía un router con `/30` entre ambos
5. Agregá las cuatro redes en una sola ruta sumarizada y verificá con `ip route get`
6. Repetí el ejercicio en IPv6 con `/64` y `fe80::`.

## 5. Profundidad: qué pasa por dentro

La operación clave es AND bit a bit entre IP y máscara. `10.10.10.130/26`: el último octeto 130 = `10000010`, máscara `/26` = `11111111.11111111.11111111.11000000`; el AND da `10000000` = 128 → red `10.10.10.128/26`, broadcast `.191`, hosts `.129-.190`.

`/31` y `/32` son casos especiales: `/31` se usa en point-to-point ( RFC 3021, sin broadcast) y `/32` es un host.

En redes antiguas se reservaban red y broadcast; en IPv6 no hay broadcast y una interfaz puede usar la dirección `::1` o cualquier address global.

El gateway suele ser el primer host usable, pero es convención, no obligación. Confundirlo es un error clásico.

La sumarización solo funciona cuando las redes son contiguas y alineadas: `10.10.10.0/24` + `10.10.11.0/24` se agrupan en `10.10.10.0/23`, pero `10.10.11.0/24` + `10.10.12.0/24` no.

En escaneos, un `/24` con 254 hosts es manejable; un `/16` genera 65.536 destinos y ruido. Ajustá ritmo y alcance según la RoE.

## 6. Configuración avanzada y rendimiento

Usá `ipaddress` de Python para generar listas de targets y archivos de salida por subred: `python3 -c "print('\n'.join(map(str, ipaddress.ip_network('10.10.10.0/24').hosts())))"`.

En grandes rangos, partí en bloques `/24` y paralelizá con calma: `nmap` con `--max-rate` evita inundar y disparar IDS.

IPv6 no se escanea como IPv4: un `/64` es enorme. Usá DNS, DHCP logs, neighbour discovery (`ip -6 neigh`) y certificados para encontrar hosts.

Documentá siempre el prefijo en el informe: "afectado `10.10.10.0/24`" es más preciso que "la red interna".

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `ping a broadcast falla` | muchos sistemas ignoran ICMP broadcast | es normal, no error de red |
| `IP parece fuera de red` | máscara distinta | `ipcalc` en ambos hosts |
| `gateway no responde` | IP de gateway mal asignada | revisar configuración del router |
| `nmap no encuentra hosts` | firewall local o ICMP bloqueado | combinar `-Pn` y ARP discovery |
| `IPv6 no conecta` | falta prefijo o router advertisement | `ip -6 route`, `radvd`. |

## 8. Seguridad, legal y alcance

El escaneo de un rango solo está permitido dentro del scope. Un `/24` "vecino" que no está en la RoE queda fuera aunque sea accesible. Verificá siempre la propiedad con `whois` si es público.

---

## 9. Ejercicios

1. Calculá a mano `172.16.5.77/22`: red y broadcast
2. Verificá con `ipcalc`
3. Diseñá VLSM para 60, 25 y 10 hosts desde `192.168.10.0/24`
4. Sumarizá `10.0.0.0/24` a `10.0.3.0/24`
5. Explicá por qué no podés escanear un `/64` IPv6 igual que un `/24`.

---

## 10. Relaciones

[[Redes — modelo OSI y TCP-IP]] · [[Redes — enrutamiento, NAT e ICMP]] · [[Redes — DNS en detalle]] · [[Enumeración de puertos y servicios con Nmap]] · [[Laboratorio de redes aislado]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
