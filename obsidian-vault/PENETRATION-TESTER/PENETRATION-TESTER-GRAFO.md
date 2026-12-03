---
titulo: Grafo de especialización Penetration Tester
tags: [pentest, grafo]
---

# Grafo — Penetration Tester

```mermaid
flowchart LR
  MOC[PENETRATION-TESTER] --> M00[00 Fundamentos]
  MOC --> M01[01 Reconocimiento]
  MOC --> M02[02 Vulnerabilidades]
  MOC --> M03[03 Web y API]
  MOC --> M04[04 Sistemas y redes]
  MOC --> M05[05 Cloud y movil]
  MOC --> M06[06 Binarios]
  MOC --> M07[07 Entrega y carrera]

  M00 --> ETH[Ética y alcance]
  M01 --> REC[Recon y enumeración]
  REC --> VUL[Escaneo y priorización]
  VUL --> WEB[Web y API]
  WEB --> SYS[Sistemas y redes]
  SYS --> DEEP[SO y redes profundo · Kali]
  DEEP --> KALI[Kali + laboratorio]
  DEEP --> LIN[Linux]
  DEEP --> WIN[Windows]
  DEEP --> NET[Redes]
  DEEP --> CLD[Cloud y contenedores]
  MOC --> ALL[136 guías exhaustivas]
  ALL --> LEG[Metodología y legal]
  ALL --> OSI[OSINT y recon]
  ALL --> WEB2[Web y API avanzado]
  ALL --> ADV[AD y postexplotación]
  ALL --> CLD2[Cloud y CI/CD]
  ALL --> BIN[Binarios y exploit]
  ALL --> ENT[Entrega y carrera]
  SYS --> CLD[Cloud y contenedores]
  M06 --> REV[Reversing y exploits]
  REV --> SYS
  WEB --> REP[Reporte y comunicación]
  CLD --> REP
  M07 --> REP
  MOC --> SE[SOFTWARE-ENGINEERING]
  SE --> ENG[Ingles para SE]
```

La secuencia recomendada es **fundamentos → reconocimiento → vulnerabilidades → explotación → entrega**. El bloque profundo de SO y redes se abre en [[INDICE - SO y redes profundo]]; la cobertura total, en [[INDICE - Cobertura exhaustiva]].
Ver [[PENETRATION-TESTER]], [[SOFTWARE-ENGINEERING]] e [[INGLES-PARA-SOFTWARE-ENGINEERING]].
