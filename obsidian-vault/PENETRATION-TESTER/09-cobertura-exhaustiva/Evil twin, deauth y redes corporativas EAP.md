---
titulo: "Evil twin, deauth y redes corporativas EAP"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Inalámbrico, VoIP y VPN"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - SO y redes profundo]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Evil twin, deauth y redes corporativas EAP — Guía exhaustiva 🧰

> Inalámbrico, VoIP y VPN. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En inalámbrico, voip y vpn, evil twin, deauth y redes corporativas eap es una competencia core del pentester. La mentalidad es metódica: entender el protocolo/sistema, identificar la superficie, validar hipótesis con evidencia, documentar para reproducibilidad.

Cada técnica tiene su contexto: no se aplica fuerza bruta donde basta enumeración pasiva; no se escala privilegios sin antes mapear el grafo de confianza. El pentester profesional prioriza signal over noise.

## 2. Base teórica

Wi-Fi: 802.11 a/b/g/n/ac/ax, WPA2 (CCMP), WPA3 (SAE), PMKID, 4-way handshake, WPS PIN. Attacks: deauth, evil twin, PMKID capture, WPS pixie dust. EAP: PEAP, EAP-TLS, EAP-TTLS, EAP-FAST. Bluetooth: classic, BLE, GATT, pairing, MITM. RFID/NFC: 125kHz, 13.56MHz, UID clone, replay. VoIP: SIP (5060 UDP/TCP), RTP, SRTP, ENUM. Attacks: registration hijack, call interception, toll fraud. VPN: IPsec (IKEv1/v2, AH/ESP, transport/tunnel), WireGuard (Noise protocol), SSL/TLS (OpenVPN, AnyConnect). DNS tunneling: iodine, dnscat2, base32/hex encoding. BGP: AS, prefix, hijacking, RPKI, ROA.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `airmon-ng start wlan0` | modo monitor |
| `airodump-ng wlan0mon` | capture |
| `aireplay-ng -0 10 -a AA:BB:CC:DD:EE:FF wlan0mon` | deauth |
| `hashcat -m 22000 hash.hc22000 rockyou.txt` | WPA crack |
| `bluetoothctl scan on` | BLE enum |
| `ike-scan target` | IPsec enum |
| `openvpn --config client.ovpn` | VPN |

## 4. Flujo práctico en Kali

1. Wi-Fi: monitor mode + airodump + deauth + handshake capture
2. PMKID capture (hcxtools) + hashcat -m 22000
3. WPS pixie dust (reaver/bully)
4. Evil twin (hostapd + dnsmasq + captive portal)
5. BLE enum (bluetoothctl/gatttool) + MITM
6. RFID clone (proxmark3/chameleonmini)
7. VoIP SIP register hijack + call intercept
8. IPsec ike-scan + WireGuard config audit
9. DNS tunnel (iodine/dnscat2) lab
10. BGP looking glass query + RPKI validation.

## 5. Profundidad: qué pasa por dentro

Wi-Fi: 802.11 frames (management, control, data). WPA2: 4-way handshake (ANonce, SNonce -> PTK). PMKID: cache PMK (roaming) -> capturado sin handshake. WPS: PIN 8 dígitos (10^7 -> 11000 attempts pixie dust). WPA3: SAE (Dragonfly) -> forward secrecy, offline dict attack resistant. EAP: outer tunnel (TLS) + inner auth (MSCHAPv2, TLS, GTC). Deauth: 802.11 management frame (reason code) -> desconexión -> capturar handshake. Evil twin: AP clon + DHCP + captive portal -> credenciales. Bluetooth/BLE: GATT (services, characteristics, descriptors), pairing (Just Works, Passkey, Numeric, OOB). RFID: 125kHz (EM4100, T5577 clonable), 13.56MHz (Mifare Classic crypto1 broken, DESFire). VoIP: SIP REGISTER/INVITE/BYE, RTP media, SRTP encryption. SIP digest auth (MD5) vulnerable a replay. VPN: IPsec IKEv1 (main/aggressive mode), IKEv2 (MOBIKE), AH (auth), ESP (enc+auth). WireGuard: Curve25519, ChaCha20-Poly1305, BLAKE2s, Noise_IK. DNS tunneling: iodine (NULL/TXT), dnscat2 (TXT/MX/CNAME), encoding base32/hex. BGP: AS_PATH, NEXT_HOP, communities; hijacking = announce prefix no own; RPKI/ROA valida origen.

## 6. Configuración avanzada y rendimiento

Kismet/horst para Wi-Fi survey. Wifite2 automatizado. hcxtools (hcxpcapngtool, hcxhashtool) para PMKID/handshake -> hashcat. bettercap para BLE/RFID/ARP spoof. ike-scan/ikeprobe para IPsec enum. WireGuard config audit. iodine/dnscat2 server para DNS tunnel C2. BGP looking glasses (route-views, RIPE RIS) para validación.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| WPA handshake no captura | deauth no llega | canal fijo + aireplay-ng -0 |
| PMKID no capturado | roaming deshabilitado | asociar cliente + capturar |
| WPS pixie dust falla | lockout | esperar + reintentar |
| BLE pairing falla | MITM | just works + numeric comparison |
| RFID clonación falla | crypto1/DESFire | proxy attack / nested auth |
| VoIP registro hijack | digest auth | replay + nonce tracking |
| IPsec IKEv1 aggressive | PSK offline crack | IKEv2 + certs |
| WireGuard handshake falla | endpoint/key mismatch | verificar public key + allowed IPs |
| DNS tunnel lento | encoding overhead | base32 + compresión |
| BGP hijack no detectado | RPKI/ROA | monitoring route-views + alertas. |

## 8. Seguridad, legal y alcance

Wi-Fi: solo redes propias/autorizadas. Deauth/evil twin/PMKID/WPS: solo lab. Bluetooth/BLE/RFID: solo dispositivos propios. VoIP: solo PBX propio. VPN: solo endpoints propios. DNS tunnel: solo lab controlado. BGP: solo AS propio/autorizado.

---

## 9. Ejercicios

1. Wi-Fi: monitor mode + airodump + deauth + handshake capture
2. PMKID capture (hcxtools) + hashcat -m 22000
3. WPS pixie dust (reaver/bully)
4. Evil twin (hostapd + dnsmasq + captive portal)
5. BLE enum (bluetoothctl/gatttool) + MITM
6. RFID clone (proxmark3/chameleonmini)
7. VoIP SIP register hijack + call intercept
8. IPsec ike-scan + WireGuard config audit
9. DNS tunnel (iodine/dnscat2) lab
10. BGP looking glass query + RPKI validation.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - SO y redes profundo]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
