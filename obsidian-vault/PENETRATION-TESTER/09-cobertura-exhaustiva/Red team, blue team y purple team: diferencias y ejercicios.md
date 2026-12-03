---
titulo: "Red team, blue team y purple team: diferencias y ejercicios"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Metodología, legal y gobierno"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - Fundamentos y etica]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Red team, blue team y purple team: diferencias y ejercicios — Guía exhaustiva 🧰

> Metodología, legal y gobierno. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En metodología, legal y gobierno, red team, blue team y purple team: diferencias y ejercicios es una competencia core del pentester. La mentalidad es metódica: entender el protocolo/sistema, identificar la superficie, validar hipótesis con evidencia, documentar para reproducibilidad.

Cada técnica tiene su contexto: no se aplica fuerza bruta donde basta enumeración pasiva; no se escala privilegios sin antes mapear el grafo de confianza. El pentester profesional prioriza signal over noise.

## 2. Base teórica

RoE define alcance, reglas, ventana, contactos, escalado. Matriz RACI para responsabilidades. GDPR Art.32 seguridad, PCI DSS req.11 testing, HIPAA risk analysis, SOC 2 CC7.1 monitoring. Comunicación: canal seguro (Signal/PGP), SLA respuesta, escalado crítico/alto/medio/bajo. Cadena de custodia: hash SHA-256, log inmutable, sellado tiempo. Divulgación responsable: coordinated disclosure, CVE request, 90 días estándar. Retest: verificación fix, regression testing, evidencia antes/después. STRIDE: Spoofing, Tampering, Repudiation, Information Disclosure, DoS, Elevation. PASTA: 7 etapas riesgo. MITRE ATT&CK: tactics/techniques mapping. Red/Purple team: ejercicio colaborativo. Insider threat: acceso legítimo malicioso. Social engineering: phishing, vishing, smishing, pretexting. Physical: tailgating, lockpicking, badge cloning.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `cat scope.md` | revisar alcance |
| `gpg --verify evidence.sig` | verificar firma |
| `sha256sum evidence/*` | hashes evidencia |
| `jira-cli create --type Task --summary "Retest"` | crear ticket retest |

## 4. Flujo práctico en Kali

1. Redactar RoE completo para pentest web interno
2. Crear matriz RACI para equipo de 4
3. Simular escalado crítico (servicio caído) y medir tiempo respuesta
4. Generar hash SHA-256 + timestamp RFC3161 para evidencia
5. Solicitar CVE para hallazgo ficticio
6. Planear retest: pasos, criterios éxito, evidencia
7. Aplicar STRIDE a aplicación web de 3 capas.

## 5. Profundidad: qué pasa por dentro

El RoE es el contrato legal que autoriza la prueba; sin él, cualquier escaneo es intrusión. La matriz de autorización (RACI) evita ambigüedades en crisis. Los marcos legales no son opcionales: GDPR exige prueba de seguridad (Art.32), PCI DSS requiere test anual + tras cambios, HIPAA risk analysis continua, SOC 2 CC7.1 monitoreo. La comunicación estructurada previene pánico: canal PGP/Signal, SLA 1h crítico, 4h alto. Cadena de custodia con hash SHA-256 y timestamp RFC3161 prueba integridad en juicio. Divulgación coordinada (ISO 29147) protege a usuarios y a ti. Retest no es 'volver a escanear': es verificar fix específico con misma técnica. STRIDE/PASTA/ATT&CK dan lenguaje común a red/blue/purple. Insider threat usa acceso legítimo; detectar requiere UEBA. Social engineering explota psicología, no técnica. Physical security es la capa 0.

## 6. Configuración avanzada y rendimiento

Automatizar RoE con plantillas y firmas digitales. Integrar ticketing (Jira/GitHub) para tracking hallazgos. Usar evidence locker (S3 + Object Lock + KMS) para cadena de custodia. Calendario compartido para ventanas. Checklists pre-engagement (legal, technical, comms).

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| Sin RoE firmado | prueba ilegal | detener y obtener autorización escrita |
| Alcance ambiguo | pruebas en sistemas no autorizados | matriz RACI y lista explícita |
| Canal comms inseguro | filtración datos | PGP/Signal obligatorio |
| Evidencia sin hash | integridad dudosa | SHA-256 + timestamp inmediato |
| Divulgación sin coordinación | riesgo usuarios | vendor-sec 90 días |
| Retest sin técnica original | verificación incompleta | replicar pasos exactos |
| Modelo amenazas genérico | mitigaciones irrelevantes | STRIDE/PASTA por activo |
| ATT&CK sin mapping | reporte inaccionable | technique->detection mapping |
| Red team sin purple | cero mejora defensiva | ejercicio colaborativo |
| Insider no considerado | brecha interna | UEBA + DLP |
| Phishing sin reglas | denuncia RRHH | RoE incluye social engineering |
| Physical sin autorización | allanamiento | permiso escrito instalaciones. |

## 8. Seguridad, legal y alcance

RoE firmado por ambas partes antes de cualquier prueba. Alcance explícito: IPs, dominios, sistemas, exclusiones. Ventana horaria y zona horaria. Ancho de banda máximo. Contactos 24/7 ambos lados. Escalado: crítico (1h), alto (4h), medio (24h), bajo (semana). Ley aplicable y jurisdicción. Confidencialidad (NDA). Seguro ciber. Reglas de engagement: no DoS, no exfiltración real, no persistencia, no ingeniería social sin autorización expresa.

---

## 9. Ejercicios

1. Redactar RoE completo para pentest web interno
2. Crear matriz RACI para equipo de 4
3. Simular escalado crítico (servicio caído) y medir tiempo respuesta
4. Generar hash SHA-256 + timestamp RFC3161 para evidencia
5. Solicitar CVE para hallazgo ficticio
6. Planear retest: pasos, criterios éxito, evidencia
7. Aplicar STRIDE a aplicación web de 3 capas.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - Fundamentos y etica]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
