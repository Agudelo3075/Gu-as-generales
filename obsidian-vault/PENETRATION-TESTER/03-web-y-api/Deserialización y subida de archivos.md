---
titulo: "Deserialización y subida de archivos"
categoria:
  - "13. Penetration Tester — Web y API"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "03-web-y-api"
  - "guia-completa"
nivel: dominar
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Deserialización insegura → OWASP A08]]"
  - "[[Inyección de comandos y SSTI]]"
  - "[[Path traversal LFI y RFI]]"
  - "[[OWASP Top 10]]"
  - "[[Validación y PoC responsable]]"
  - "[[INDICE - Web y API]]"
  - "[[PENETRATION-TESTER]]"
---

# Deserialización y subida de archivos — Guía completa 🧰

> Dos puertas clásicas a RCE: objetos que se reconstruyen y archivos que se aceptan sin revisar. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Un archivo subido no es datos, es potencial código. Un objeto deserializado no es información, es comportamiento. Tratalos como entrada hostil.

## 2. Instalación y primeros pasos

- `ysoserial`, `burp`, un endpoint de upload en tu lab
- `file`, `exiftool`, `binwalk` para inspeccionar.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `<?php system($_GET['c']); ?>` | webshell en lab |
| `shell.php.jpg` | doble extensión |
| `%00` | null byte |
| `Content-Type: image/png` | spoof |
| `ysoserial CommonsCollections` | gadget chain |

## 4. Flujo de trabajo / ejemplo mínimo

1. Identificá endpoints de upload y formatos de objeto
2. Probá extensión, MIME y contenido
3. Verificá dónde se guarda y si se ejecuta
4. Hacé PoC inocua
5. Documentá superficie
6. Proponé validación por contenido y deserialización segura.

## 5. Profundidad: qué pasa por dentro

La defensa real es no deserializar datos no confiables y guardar uploads fuera del docroot con nombre aleatorio. La verificación por MIME del cliente es inútil: se reescribe en el proxy. Ver [[Deserialización insegura → OWASP A08]].

## 6. Configuración avanzada y rendimiento

Revisá también cabeceras polyglot y archivos con metadatos: algunos parsers ejecutan código al procesar la imagen.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

Subí solo archivos de prueba creados por vos y eliminálos al terminar. No dejés webshells en el servidor.

---

## 9. Ejercicios para dominarlo

1. Subí un archivo con doble extensión en tu lab
2. Explicá una gadget chain
3. Escribí 5 reglas de validación de uploads.

---

## 10. Relaciones

[[Deserialización insegura → OWASP A08]] · [[Inyección de comandos y SSTI]] · [[Path traversal LFI y RFI]] · [[OWASP Top 10]] · [[Validación y PoC responsable]] · [[INDICE - Web y API]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Web y API]]
