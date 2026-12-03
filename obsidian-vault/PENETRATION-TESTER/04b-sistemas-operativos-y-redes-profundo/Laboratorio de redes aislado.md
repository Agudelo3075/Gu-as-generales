---
titulo: "Laboratorio de redes aislado"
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
  - "[[Laboratorio legal y entorno aislado]]"
  - "[[Kali Linux — instalacion y configuracion profesional]]"
  - "[[Redes — Ethernet, ARP y VLAN]]"
  - "[[Redes — captura con Wireshark y tcpdump]]"
  - "[[Redes — firewalls, IDS y segmentacion]]"
  - "[[Docker]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[PENETRATION-TESTER]]"
---

# Laboratorio de redes aislado — Guía detallada 🧰

> Cómo armar una red de práctica con VMs, modos de red, enrutamiento y captura sin tocar red ajena. Guía del bloque profundo en [[Kali Linux — instalacion y configuracion profesional]].

## 1. Mentalidad

Un buen laboratorio es repetible, aislado y desechable. Si tu práctica depende de una red real, tarde o temprano vas a afectar a alguien. Armá una red interna con VMs y un router virtual, tomá snapshots y reconstruila desde cero cuando haga falta.

Distinguí tres planos: red de gestión (tu VM Kali sale a Internet para actualizaciones), red de ataque (Kali ↔ víctimas) y red de víctimas (entre sí). Mezclarlos es la receta clásica para capturar tu propio tráfico personal o exponer servicios con credenciales por defecto.

## 2. Base teórica

**Modos de red en VirtualBox:** NAT (la VM sale pero no es alcanzable desde el host, ideal para actualizar), Bridged (la VM es un host más en tu LAN, útil pero expone servicios), Internal (solo VMs dentro del mismo grupo, sin host ni Internet), Host-only (VM ↔ host y VMs entre sí, sin Internet salvo router/proxy). Para pentest, combiná NAT + Internal o NAT + Host-only.

**GNS3 / EVE-NG:** permiten enrutar con imágenes de Cisco/Juniper o routers Linux (VyOS, OpenWRT) y ver la topología. Son ideales para practicar routing, VLAN, firewall y pivoting con varios saltos.

**Linux como router:** activá forwarding con `sysctl -w net.ipv4.ip_forward=1` y reglas `iptables`/`nftables` para NAT; así una VM interna sale por la Kali con dos interfaces.

**Captura:** en modo Internal podés capturar todo desde una VM con `tcpdump -i any` o desde el host con un adaptador puente. En modo NAT solo ves tu propio tráfico.

**Snapshots:** BASE (sistema limpio), TOOLS (herramientas instaladas), VICTIM (servicios vulnerables listos). Volver a snapshot es parte del flujo, no un fracaso.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `VBoxManage list vms` | listar VMs |
| `VBoxManage modifyvm kali --nic1 nat --nic2 intnet` | dos adaptadores |
| `VBoxManage snapshot kali take BASE` | snapshot por CLI |
| `VBoxManage snapshot kali restore BASE` | restaurar |
| `sudo sysctl -w net.ipv4.ip_forward=1` | activar routing en Kali |
| `sudo nft add table inet nat` | tabla NAT moderna |
| `sudo nft 'add chain inet nat postrouting { type nat hook postrouting priority 100 ; }'` | cadena postrouting |
| `sudo nft add rule inet nat postrouting oifname eth0 masquerade` | masquerade hacia Internet |
| `ip route` | tabla de rutas |
| `ip neigh` | caché ARP |
| `tcpdump -i any -w todo.pcap` | capturar todo |
| `dhcpd -cf dhcpd.conf` | servidor DHCP en el lab |
| `python3 -m http.server 8000` | servicio simple para probar |

## 4. Flujo práctico en Kali

1. Creá red Internal `lab-net` en VirtualBox
2. Conectá Kali (adaptador 2) y dos VMs víctima
3. Configurá IPs estáticas `10.10.10.10/24` (Kali), `.20` y `.30`
4. Verificá `ping` entre todas
5. Activá `ip_forward` y MASQUERADE en Kali si querés Internet desde las víctimas
6. Tomá snapshot BASE de cada VM
7. Capturá tráfico con `tcpdump` mientras hacés `ping` y `curl`
8. Restaurá snapshots y confirmá que el entorno volvió al estado inicial.

## 5. Profundidad: qué pasa por dentro

El modo Internal no tiene DHCP por defecto: asigná IPs a mano o levantá `dnsmasq`/`isc-dhcp-server` en una VM. Hacerlo a mano la primera vez te enseña máscara, gateway y ruta mejor que cualquier diagrama.

Con dos adaptadores en Kali, `ip route` muestra dos rutas por defecto posibles. Asegurate de que la ruta a `10.10.10.0/24` salga por la interfaz Internal y el resto por NAT; si no, el escaneo al lab se va por el gateway equivocado.

En pivoting, necesitás que la máquina comprometida tenga dos interfaces: una hacia tu Kali y otra hacia la red "interna" del cliente. Practicá ese esquema antes de hacerlo en un proyecto.

Wireshark en el host con el adaptador de la red Internal permite ver TODO el tráfico del laboratorio, incluido el que tus VMs no ven (por ejemplo ARP entre víctimas). Es la mejor forma de entender ARP, DHCP y broadcast.

Si usás GNS3, los routers Cisco no siempre permiten captura directa; usá untap o un nodo Linux con `tcpdump` en el punto que quieras observar.

## 6. Configuración avanzada y rendimiento

Automatizá el laboratorio con Vagrant o un `docker-compose` para servicios web: en minutos tenés DVWA, Juice Shop y un MySQL vulnerable levantados. Guardá el `Vagrantfile` en Git para reconstruirlo en cualquier equipo.

Añadí un colector de logs (ELK, Loki o un `syslog-ng`) para practicar detección: después de cada ataque, mirá qué dejó. Un pentest que no mide detección está incompleto.

Usá `network namespaces` (`ip netns add`) para simular dos hosts en una misma VM sin levantar más máquinas; es muy útil para practicar túneles y reglas de firewall.

Limitá el ancho de banda con `tc qdisc` si querés practicar latencia y pérdida: enseña cómo se comporta TCP ante retransmisiones.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| `ping falla entre VMs` | distinta red o firewall | revisá `ip a`, `ip route` y `sudo ufw status` |
| `la víctima no tiene Internet` | falta forwarding/NAT | `sysctl` + `nft masquerade` |
| `tcpdump no ve tráfico ajeno` | modo NAT o switched | usar Internal o hub/ tap |
| `VBoxManage dice VM locked` | snapshot en curso | esperá o `VBoxManage controlvm ... poweroff`. |

## 8. Seguridad, legal y alcance

Nunca conectes el adaptador Bridge a una red corporativa o pública con servicios vulnerables corriendo. Apagá las VMs al terminar, no las dejes escuchando con credenciales por defecto. El laboratorio es legal porque es tuyo; en cuanto se conecta a otra red, deja de serlo.

---

## 9. Ejercicios

1. Montá red Internal con 3 VMs y asigná IPs a mano
2. Hacé que una víctima salga a Internet vía NAT en Kali
3. Capturá un `ping` y un `curl` y explicá cada trama
4. Restaurá snapshots y verificá el estado limpio
5. Repetí el ejercicio con `ip netns` en una sola VM.

---

## 10. Relaciones

[[Laboratorio legal y entorno aislado]] · [[Kali Linux — instalacion y configuracion profesional]] · [[Redes — Ethernet, ARP y VLAN]] · [[Redes — captura con Wireshark y tcpdump]] · [[Redes — firewalls, IDS y segmentacion]] · [[Docker]] · [[INDICE - SO y redes profundo]] · [[PENETRATION-TESTER]]

Volver al [[INDICE - SO y redes profundo]] y al [[PENETRATION-TESTER]]
