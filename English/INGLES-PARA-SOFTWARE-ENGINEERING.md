---
titulo: Inglés para Software Engineering
tags: [ingles, software-engineering, vocabulario, puente]
tipo: guia
actualizado: 2026-11-29
---

# Inglés para Software Engineering 🔗

> Puente entre [[Ingles]] y [[SOFTWARE-ENGINEERING]]. Aquí el inglés deja de ser una materia y pasa a ser herramienta de trabajo: commit, query, request, deploy, prompt.

## Por qué este puente

Un engineer lee inglés todos los días: mensajes de error, documentación, PRs, ADRs, logs y prompts. Esta nota convierte ese vocabulario en una ruta concreta y lo conecta con los nodos técnicos que ya tienes.

**Uso:** 10 minutos al día. Elige 5 términos de una tabla, escríbelos en tu nota del módulo correspondiente y úsalos en una frase propia.

## Git y flujo de código

| Inglés | Español | En la práctica | Nodo técnico |
|---|---|---|---|
| commit / branch / merge | confirmación / rama / fusión | `git merge feature/login` | [[Git]] |
| rebase / cherry-pick | reaplicar / elegir commit | reescribir historial con cuidado | [[Rebase vs Merge]] · [[Cherry-pick]] |
| pull request / code review | solicitud de cambios / revisión | "LGTM, but fix the typo" | [[Pull Requests]] · [[Code review]] |
| build / ship / rollback | compilar / publicar / revertir | "The build failed on CI" | [[GitHub Actions]] |
| bug / fix / hotfix | error / arreglo / parche urgente | "Fixed the null pointer" | [[Manejo de errores]] |

Donde anotarlo: [[Verbos 'Meter, Sacar']] · [[Verbos 'Dejar, Esperar']] · [[Abreviaciones y Iniciales Populares en Inglés]] · [[INDICE - Verbos y conjugacion]]

## Datos y SQL

| Inglés | Español | En la práctica | Nodo técnico |
|---|---|---|---|
| query / join / index | consulta / unión / índice | `EXPLAIN SELECT …` | [[SQL]] · [[Joins]] · [[Índices]] |
| table / row / column | tabla / fila / columna | esquema de la base | [[Modelo relacional]] · [[Esquema]] |
| schema / migration / seed | esquema / migración / datos iniciales | `alembic upgrade head` | [[Migraciones (Flyway, Liquibase, Alembic, Prisma)]] |
| transaction / commit / rollback | transacción / confirmar / deshacer | ACID en producción | [[Transacciones ACID]] |
| backup / restore / dump | respaldo / restaurar / volcado | `pg_dump` | [[Backups y recovery]] |

Donde anotarlo: [[Definición de 'Set']] · [[Definición de 'Line']] · [[Definición de 'End']] · [[INDICE - Definiciones y matices]]

## Redes y HTTP

| Inglés | Español | En la práctica | Nodo técnico |
|---|---|---|---|
| request / response / payload | petición / respuesta / cuerpo | `POST /users` con JSON | [[HTTP]] |
| header / status code / cache | cabecera / código / caché | `429 Too Many Requests` | [[Headers - Keep-alive - Compresión gzip-br]] · [[Códigos 2xx-3xx-4xx-5xx]] |
| timeout / retry / rate limit | tiempo de espera / reintento / límite | backoff exponencial | [[Rate limiting]] · [[Retry con backoff]] |
| handshake / certificate / trust chain | saludo / certificado / cadena de confianza | TLS en el navegador | [[HTTPS - TLS]] · [[Cadena de confianza]] |
| latency / throughput / bandwidth | latencia / rendimiento / ancho de banda | métricas de un servicio | [[SLI - SLO - SLA]] |

Donde anotarlo: [[Definición de 'Deal']] · [[Definición de 'Way']] · [[INDICE - Expresiones y modismos]]

## Sistemas, contenedores y observabilidad

| Inglés | Español | En la práctica | Nodo técnico |
|---|---|---|---|
| process / thread / deadlock | proceso / hilo / interbloqueo | `ps`, `top`, `journalctl` | [[Proceso]] · [[Hilo]] · [[Deadlock (condiciones de Coffman)]] |
| image / layer / volume / mount | imagen / capa / volumen / montaje | `docker run -v …` | [[Docker]] · [[Volúmenes]] |
| log / trace / metric / alert | registro / traza / métrica / alerta | correlation ID de extremo a extremo | [[Logs estructurados]] · [[Trazabilidad - Tracing]] |
| leak / crash / graceful shutdown | fuga / caída / apagado ordenado | memory leak, SIGTERM | [[Memory leak - Fragmentación]] · [[Signal (SIGINT-SIGTERM-SIGKILL-SIGSEGV-SIGHUP)]] |
| deploy / scale / failover | desplegar / escalar / conmutar por fallo | Blue-green, Canary | [[Blue-green - Canary]] · [[Failover]] |

Donde anotarlo: [[Definición de 'Side']] · [[Verbos 'Bajar, Alzar, Levantar']] · [[INDICE - Pronunciacion y escucha]]

## IA y agentes

| Inglés | Español | En la práctica | Nodo técnico |
|---|---|---|---|
| prompt / token / context window | instrucción / token / ventana de contexto | prompt con Few-shot | [[Prompt engineering]] · [[Zero-shot - Few-shot]] |
| embedding / retrieval / rerank | incrustación / recuperación / reordenación | pipeline RAG | [[Embeddings]] · [[RAG]] · [[Re-ranking (cross-encoder, Cohere)]] |
| tool / agent / memory | herramienta / agente / memoria | tool calling con MCP | [[Function - Tool calling]] · [[Agent loop]] · [[MCP (Model Context Protocol)]] |
| eval / guardrail / hallucination | evaluación / barrera / alucinación | LLM-as-a-judge | [[Evals - LLM-as-a-judge]] · [[Guardrails (NeMo - Guardrails AI)]] · [[Alucinaciones]] |

Donde anotarlo: [[Construyendo Ideas Inglés 7]] · [[Pensando en Inglés 2]] · [[INDICE - Pensamiento y construccion de ideas]]

## Equipo y documentación

| Inglés | Español | En la práctica | Nodo técnico |
|---|---|---|---|
| standup / sprint / retro | reunión diaria / sprint / retrospectiva | "Blocked by the API change" | [[Daily - review - retro]] · [[Sprint]] |
| ADR / RFC / trade-off | decisión arquitectónica / propuesta / compensación | "Trade-off: simplicity vs scale" | [[ADR]] · [[Toma de decisiones técnicas]] |
| stakeholder / onboarding / feedback | interesado / incorporación / retroalimentación | entrevista con el equipo | [[Stakeholder]] · [[Onboarding técnico]] |
| requirements / acceptance criteria | requisitos / criterios de aceptación | Given-When-Then | [[Requerimientos funcionales (RF)]] · [[Criterios de aceptación y Given-When-Then]] |
| lesson learned / root cause | lección aprendida / causa raíz | postmortem sin culpa | [[Runbooks - Postmortems]] |

Donde anotarlo: [[Expresando 'Todo' en Inglés]] · [[Como Hablar en Inglés Más Fluido]] · [[INDICE - Expresiones y modismos]]

## Frases listas para usar en el día a día

- *"Could you walk me through the flow?"* — ¿Podrías explicarme el flujo paso a paso?
- *"This breaks backwards compatibility."* — Esto rompe la compatibilidad hacia atrás.
- *"Let's add a guardrail before shipping."* — Agreguemos una barrera antes de publicar.
- *"I'll follow up with the root cause."* — Voy a investigar y reportar la causa raíz.
- *"We need to trade off latency for consistency."* — Tenemos que sacrificar latencia a favor de consistencia.

## Inglés para Penetration Tester

Si te especializás en [[PENETRATION-TESTER]], este vocabulario aparece en cada reporte y herramienta:

| Inglés | Español | En la práctica | Guía |
|---|---|---|---|
| scope / rules of engagement | alcance / reglas de compromiso | qué se puede probar y cuándo parar | [[Ética, consentimiento y reglas de compromiso]] |
| finding / evidence / remediation | hallazgo / evidencia / remediación | estructura de una ficha técnica | [[Reporte ejecutivo y técnico]] |
| false positive / triage / severity | falso positivo / triaje / severidad | priorizar ruido frente a riesgo | [[Triaje de falsos positivos]] |
| payload / exploit / proof of concept | carga / explotación / prueba de concepto | demostrar impacto sin destruir | [[Validación y PoC responsable]] |
| privilege escalation / lateral movement | escalada / movimiento lateral | qué hace el atacante tras entrar | [[Escalada de privilegios]] |
| patch / hardening / mitigation | parche / endurecimiento / mitigación | cómo se cierra el hallazgo | [[Comunicación con el cliente y seguimiento]] |

Frases útiles: *"This is out of scope."* · *"We validated the finding with a minimal PoC."* · *"Recommend patching within 14 days."*

## Ruta de vuelta

- [[Ingles]] — mapa general de inglés (10 módulos)
- [[SOFTWARE-ENGINEERING]] — índice maestro del stack
- [[README]] — convención del vault
- [[PLAN-DE-GUIAS]] — cómo convertir stubs en guías completas
