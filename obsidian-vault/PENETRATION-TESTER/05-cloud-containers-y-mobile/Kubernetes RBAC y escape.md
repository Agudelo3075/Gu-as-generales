---
titulo: "Kubernetes RBAC y escape"
categoria:
  - "13. Penetration Tester — Cloud y movil"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "05-cloud-containers-y-mobile"
  - "guia-completa"
nivel: dominar
estrella: false
tipo: guia
estado: completa
actualizado: 2026-11-29
relacionado_con:
  - "[[Docker]]"
  - "[[Volúmenes]]"
  - "[[Principio de menor privilegio]]"
  - "[[Imágenes y SBOM en la cadena]]"
  - "[[Túneles proxies y pivoting]]"
  - "[[INDICE - Cloud y movil]]"
  - "[[PENETRATION-TESTER]]"
---

# Kubernetes RBAC y escape — Guía completa 🧰

> Dentro del clúster: permisos de service account, pods privilegiados y movimiento lateral entre namespaces. Guía base de la rama **Penetration Tester** del Mapa Tecnológico v2.6.

## 1. Mentalidad: qué es (y qué NO es)

Kubernetes es una red de confianza con un API server en el centro. Si un pod puede hablar con el API, el riesgo depende de su ServiceAccount.

## 2. Instalación y primeros pasos

- `kubectl` con contexto de prueba, `kube-bench` y `kube-hunter` en laboratorio, `minikube` o `kind`
- `kubectl auth can-i` para preguntar permisos.

## 3. Cheat sheet

| Comando / idea | Para qué |
|---|---|
| `kubectl auth can-i --list` | permisos |
| `kubectl get secrets` | secretos visibles |
| `kubectl get pods -A` | todos los pods |
| `kubectl describe pod` | montajes y SA |
| `cat /var/run/secrets/kubernetes.io/serviceaccount/token` | token del pod |

## 4. Flujo de trabajo / ejemplo mínimo

1. Confirmá clúster y namespace autorizados
2. Identificá ServiceAccount
3. Probá permisos con `auth can-i`
4. Revisá montajes y `privileged`
5. Demostrá acceso mínimo
6. Reportá RBAC excesivo.

## 5. Profundidad: qué pasa por dentro

Un `ClusterRole` con `*` o un pod con `hostPath: /` son caminos directos al nodo. El token del ServiceAccount es la credencial que el atacante busca. Ver [[Docker]], [[Volúmenes]], [[Principio de menor privilegio]] e [[Imágenes y SBOM en la cadena]].

## 6. Configuración avanzada y rendimiento

Revisá también `NetworkPolicy`: sin ella, todos los pods pueden hablar entre sí y el pivoting es trivial.

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|

## 8. Seguridad y buenas prácticas

No desplegues pods propios en un clúster del cliente sin permiso explícito. En laboratorio, usá `kind` y destruílo al finalizar.

---

## 9. Ejercicios para dominarlo

1. Listá permisos de un ServiceAccount en tu clúster local
2. Encontrá un pod privilegiado
3. Explicá cómo una NetworkPolicy limita el pivoting.

---

## 10. Relaciones

[[Docker]] · [[Volúmenes]] · [[Principio de menor privilegio]] · [[Imágenes y SBOM en la cadena]] · [[Túneles proxies y pivoting]] · [[INDICE - Cloud y movil]] · [[PENETRATION-TESTER]]

Volver al [[PENETRATION-TESTER]] · índice del módulo [[INDICE - Cloud y movil]]
