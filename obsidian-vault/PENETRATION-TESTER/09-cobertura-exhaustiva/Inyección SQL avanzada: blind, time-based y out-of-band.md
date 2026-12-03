---
titulo: "Inyección SQL avanzada: blind, time-based y out-of-band"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Web y API avanzado"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - Web y API]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Inyección SQL avanzada: blind, time-based y out-of-band — Guía exhaustiva 🧰

> Web y API avanzado. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En web y api avanzado, inyección sql avanzada: blind, time-based y out-of-band es una competencia core del pentester. La mentalidad es metódica: entender el protocolo/sistema, identificar la superficie, validar hipótesis con evidencia, documentar para reproducibilidad.

Cada técnica tiene su contexto: no se aplica fuerza bruta donde basta enumeración pasiva; no se escala privilegios sin antes mapear el grafo de confianza. El pentester profesional prioriza signal over noise.

## 2. Base teórica

SQLi: union, boolean blind, time blind, OOB (DNS/HTTP). NoSQL: operadores $ne, $gt, $regex, $where. LDAP: filter injection (*)(|(user=*)). XPath: ' or '1'='1. SSTI: {{7*7}}, ${7*7}, #{7*7}, <%= 7*7 %>, engines: Jinja2, Twig, Freemarker, Velocity, Smarty, ERB, Handlebars. XXE: file://, http://, ftp://, php://filter, expect://, data://. Deserialización: Java (ysoserial), Python (pickle), .NET (ysoserial.net). Upload: double extension, mime bypass, polyglot, path traversal. LFI/RFI: ../, php://filter, data://, zip://. XSS DOM: document.write, innerHTML, eval, mutation XSS. CSP: script-src, style-src, nonce, hash, strict-dynamic. HSTS: max-age, includeSubDomains, preload. IDOR/BOLA/BFLA: object level authz. JWT: alg confusion, none, weak key, kid injection. OAuth/OIDC: auth code, implicit, hybrid, client creds, PKCE. SAML: assertion, signature wrapping, replay. SSRF: metadata 169.254.169.254, cloud provider APIs. CSRF: same-site, tokens, double submit. CORS: origin reflection, null origin, wildcard. Request smuggling: CL.TE, TE.CL, TE.TE. Race: TOCTOU, business logic. GraphQL: introspection, batching, depth, alias. WebSockets: ws://, wss://, origin check. Prototype pollution: __proto__, constructor.prototype, Object.create(null).

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `sqlmap -u "http://tgt?id=1" --batch --dbs` | SQLi |
| `curl -X POST -H "Content-Type: application/json" -d '{"$ne":null}' http://tgt/api` | NoSQLi |
| `curl -H "X-Forwarded-For: <script>1</script>" http://tgt` | XSS |
| `ffuf -u http://tgt/FUZZ -w wordlist.txt` | fuzzing |
| `jwt_tool -t eyJ... -C` | JWT |
| `ssrfmap -r req.txt -p ssrf` | SSRF |

## 4. Flujo práctico en Kali

1. SQLi union/blind/time/OOB en DVWA/Juice Shop
2. NoSQL injection ($ne, $regex) en API Node lab
3. SSTI en Jinja2/Twig/Freemarker lab
4. XXE file read + SSRF en parser XML lab
5. Deserialización Java (ysoserial) + Python (pickle) lab
6. Upload bypass (double ext, mime, polyglot) lab
7. LFI/RFI + XSS DOM + CSP bypass lab
8. IDOR/BOLA + JWT alg confusion lab
9. OAuth PKCE + SAML signature wrapping lab
10. SSRF metadata + CSRF SameSite + CORS lab
11. Request smuggling CL.TE/TE.CL lab
12. Race condition TOCTOU lab
13. GraphQL introspection + batching + depth lab
14. WebSocket origin check + prototype pollution lab.

## 5. Profundidad: qué pasa por dentro

Web/AppSec: input validation falla -> injection. SQLi: parametrización (prepare/execute) previene; WAF bypass con encoding/comments/case. NoSQL: operadores ($ne,$gt,$where) en JSON body/query; validación schema (joi, zod) bloquea. LDAP: escape filter chars ((),*,\). XPath: parametrización o escape. SSTI: template engine evalúa input; sandbox + allowlist funciones. XXE: parser XXE deshabilitado (feature flags); file:// read, SSRF via http://. Deserialización: never trust input; allowlist classes, sign data, use JSON. Upload: validate magic bytes, rename random, store outside webroot, serve with Content-Disposition. LFI/RFI: canonicalize path, allowlist, disable wrappers. XSS DOM: sinks (innerHTML, eval, srcdoc); CSP nonce/hash/strict-dynamic mitiga. IDOR/BOLA/BFLA: authorization check per object, not just role. JWT: verify signature, validate claims (exp, aud, iss), alg allowlist (RS256/ES256), rotate keys. OAuth/OIDC: PKCE previene auth code interception; state previene CSRF. SAML: validate signature, assertion conditions, replay cache. SSRF: allowlist destinations, block metadata 169.254.169.254, egress control. CSRF: SameSite=Lax/Strict, synchronizer token, double submit. CORS: origin allowlist, no wildcard with credentials. Request smuggling: normalize CL/TE, reject ambiguous. Race: idempotency keys, DB transactions, advisory locks. GraphQL: depth limiting, cost analysis, query allowlist. WebSockets: origin check handshake, auth per message. Prototype pollution: Object.create(null), Map, freeze Object.prototype, validate keys.

## 6. Configuración avanzada y rendimiento

Burp Suite Pro: scanner, intruder, repeater, extender. Extensions: Autorize (authz), Logger++, JSON Beautifier, SAML Raider. ZAP automation (CI/CD). Custom nuclei templates para 0-days. Fuzzing API (ffuf, kiterunner). GraphQL introspection -> schema -> queries/mutations.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| SQLi parametrizada pero ORM raw | bypass | code review + SAST |
| NoSQL $where JS execution | RCE | disable JS (security.javascriptEnabled=false) |
| LDAP injection | anonymous bind + filter | escape + allowlist |
| XXE file read | parser XXE enabled | disable DTD/external entities |
| Deserialización gadget chain | RCE | allowlist classes + sign + JSON |
| Upload polyglot | RCE | magic bytes + rename + outside webroot |
| XSS DOM | CSP bypass | strict-dynamic + nonce |
| OAuth PKCE missing | auth code interception | enforce PKCE |
| CSRF SameSite Lax | CSRF en subdominio | Strict + token |
| CORS wildcard + credentials | origin reflection | allowlist exact origin |
| GraphQL depth | DoS | cost analysis + depth limit |
| WebSockets origin missing | CSWSH | validate Origin handshake |

## 8. Seguridad, legal y alcance

Web/AppSec: solo en alcance. SQLi/NoSQL/LDAP/XPath/SSTI/XXE/Deserialización/Upload/LFI/RFI/XSS/SSRF/CSRF/GraphQL: probar con payloads seguros (sleep, DNS, harmless). No extraer datos reales. JWT/OAuth/SAML: probar validación, no forjar tokens válidos. SSRF: bloquear metadata, permitir solo allowlist. Request smuggling: solo en lab. Race conditions: no corromper datos. Prototype pollution: limpiar tras prueba.

---

## 9. Ejercicios

1. SQLi union/blind/time/OOB en DVWA/Juice Shop
2. NoSQL injection ($ne, $regex) en API Node lab
3. SSTI en Jinja2/Twig/Freemarker lab
4. XXE file read + SSRF en parser XML lab
5. Deserialización Java (ysoserial) + Python (pickle) lab
6. Upload bypass (double ext, mime, polyglot) lab
7. LFI/RFI + XSS DOM + CSP bypass lab
8. IDOR/BOLA + JWT alg confusion lab
9. OAuth PKCE + SAML signature wrapping lab
10. SSRF metadata + CSRF SameSite + CORS lab
11. Request smuggling CL.TE/TE.CL lab
12. Race condition TOCTOU lab
13. GraphQL introspection + batching + depth lab
14. WebSocket origin check + prototype pollution lab.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - Web y API]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
