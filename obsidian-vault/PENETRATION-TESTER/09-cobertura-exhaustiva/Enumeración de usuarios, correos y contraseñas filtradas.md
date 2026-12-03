---
titulo: "Enumeración de usuarios, correos y contraseñas filtradas"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "OSINT y reconocimiento avanzado"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - Reconocimiento]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Enumeración de usuarios, correos y contraseñas filtradas — Guía exhaustiva 🧰

> OSINT y reconocimiento avanzado. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En osint y reconocimiento avanzado, enumeración de usuarios, correos y contraseñas filtradas es una competencia core del pentester. La mentalidad es metódica: entender el protocolo/sistema, identificar la superficie, validar hipótesis con evidencia, documentar para reproducibilidad.

Cada técnica tiene su contexto: no se aplica fuerza bruta donde basta enumeración pasiva; no se escala privilegios sin antes mapear el grafo de confianza. El pentester profesional prioriza signal over noise.

## 2. Base teórica

Google dorks: site:, filetype:, intitle:, inurl:, ext:, intext:. GitHub/GitLab dorks: password, api_key, secret, token. CT logs: crt.sh, certspotter, transparency reports. Shodan/Censys/FOFA: filtros port:, org:, vuln:, ssl:. Fingerprinting: Wappalyzer, BuiltWith, whatweb, nuclei tech-detect. Credenciales filtradas: haveibeenpwned, dehashed, breach-parse. WHOIS/RDAP: registrar, creation, expiry, nameservers. ASN: bgp.he.net, whois.radb.net. Metadatos: exiftool, metagoofil, FOCA. Supply chain: dependencias, SBOM, SLSA. APIs pasivas: swagger, openapi, postman collections. Subdomain takeover: DNS CNAME -> servicio no reclamado. Inventario: amass, subfinder, assetfinder, chaos.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `amass enum -d example.com` | enum subdominios |
| `sublist3r -d example.com` | enum pasiva |
| `github-dorks -q "org:target password"` | secretos en GitHub |
| `curl -s https://crt.sh/?q=%25.example.com \| jq .` | CT logs |
| `shodan host 1.2.3.4` | exposicion |
| `nuclei -u https://target -t cves/ -silent` | fingerprints |

## 4. Flujo práctico en Kali

1. Ejecutar 10 Google dorks y clasificar hallazgos
2. Buscar secretos en GitHub org target con trufflehog
3. Enumerar subdominios via crt.sh + amass + subfinder
4. Consultar Shodan/Censys/FOFA para IP target
5. Fingerprinting pasivo (Wappalyzer) vs activo (nuclei)
6. Verificar credenciales filtradas en haveibeenpwned
7. Generar SBOM con syft y escanear con grype.

## 5. Profundidad: qué pasa por dentro

OSINT es reconocimiento pasivo: no tocas el objetivo. Google dorks filtran lo que el admin publicó sin querer. GitHub expone secretos en historial (git log -p). CT logs revelan subdominios reales (incluyendo staging/dev). Shodan/Censys/FOFA escanean Internet entero; tú consultas su API. Fingerprinting pasivo (Wappalyzer) vs activo (nuclei). Credenciales filtradas en brechas = password reuse = acceso. WHOIS/RDAP/ASN mapean infraestructura propietaria. Metadatos en docs/imágenes filtran software, usuario, ruta. Supply chain: dependencias (npm, pip, maven) son vector masivo (event-stream, log4j). APIs olvidadas (swagger.json, /api-docs) exponen superficie. Subdomain takeover: CNAME -> GitHub Pages/Heroku/AWS S3 sin dueño = tuyo. Inventario activo = superficie real.

## 6. Configuración avanzada y rendimiento

Automatizar OSINT con pipelines (Amass -> Subfinder -> HTTPx -> Nuclei). Rate limiting y rotación de IPs/proxies para evitar bans. Monitoreo continuo (crt.sh watch, GitHub webhooks). Enriquecimiento con TI feeds (AlienVault OTX, Abuse.ch).

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| Dorks genéricos | ruido, falsos positivos | dorks específicos por target |
| GitHub search sin rate limit | ban IP | tokens rotativos, delays |
| CT logs sin filtrar | subdominios muertos | dnsx resolve + httpx alive |
| Shodan/Censys sin API key | límite bajo | keys rotativas, caching |
| Fingerprinting activo en prod | WAF block | passive primero (Wappalyzer) |
| Credenciales filtradas no validadas | password reuse falso | haveibeenpwned API + check |
| WHOIS privacy | datos ocultos | RDAP + historical (securitytrails) |
| Metadatos sin exiftool | metadatos ocultos | exiftool -a -u -g1 |
| Supply chain sin SBOM | dependencias invisibles | syft + grype en CI |
| API pasiva sin auth | exposición | 401/403 en swagger.json |
| Subdomain takeover sin validar | falso positivo | DNS CNAME + HTTP 404 + fingerprints |
| Inventario incompleto | superficie oculta | amass + subfinder + assetfinder + chaos + crt.sh. |

## 8. Seguridad, legal y alcance

OSINT pasivo: legal en la mayoría de jurisdicciones (información pública). GitHub: términos de servicio permiten búsqueda pública; no acceder a repos privados. CT logs: públicos por diseño. Shodan/Censys/FOFA: APIs públicas, respetar rate limits. WHOIS/RDAP: públicos. Metadatos: archivos públicos. Supply chain: paquetes públicos (npm, PyPI, Maven). APIs: solo endpoints públicos documentados. Subdomain takeover: solo validar, no reclamar. Inventario: solo activos en alcance.

---

## 9. Ejercicios

1. Ejecutar 10 Google dorks y clasificar hallazgos
2. Buscar secretos en GitHub org target con trufflehog
3. Enumerar subdominios via crt.sh + amass + subfinder
4. Consultar Shodan/Censys/FOFA para IP target
5. Fingerprinting pasivo (Wappalyzer) vs activo (nuclei)
6. Verificar credenciales filtradas en haveibeenpwned
7. Generar SBOM con syft y escanear con grype.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - Reconocimiento]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
