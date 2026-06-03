# Laboratorio de Seguridad en Kubernetes

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Minikube](https://img.shields.io/badge/Minikube-00D1A1?style=flat&logo=kubernetes&logoColor=white)
![YAML](https://img.shields.io/badge/Manifiestos-YAML-blue?style=flat)

Repositorio de ejercicios prácticos de **auditoría y hardening** en clústeres Kubernetes. Cada escenario presenta una configuración vulnerable —realista y basada en vectores de ataque conocidos— junto con su **solución documentada** en manifiestos YAML listos para aplicar en Minikube.

Ideal para compartir entre compañeros de curso, practicar en laboratorio o repasar conceptos de seguridad antes de un examen.

---

## Tabla de contenidos

- [Finalidad](#finalidad)
- [Requisitos](#requisitos)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Convención de los manifiestos](#convención-de-los-manifiestos)
- [Cómo usar el laboratorio](#cómo-usar-el-laboratorio)
- [Bloques de ejercicios](#bloques-de-ejercicios)
  - [Bloque 1 — RBAC y control de acceso](#bloque-1--rbac-y-control-de-acceso)
  - [Bloque 2 — Hardening de runtime](#bloque-2--hardening-de-runtime)
  - [Bloque 3 — Microsegmentación de red](#bloque-3--microsegmentación-de-red)
  - [Bloque 4 — Secretos y criptografía](#bloque-4--secretos-y-criptografía)
  - [Bloque 5 — Admisión y cumplimiento](#bloque-5--admisión-y-cumplimiento)
  - [Bloque 6 — Multi-tenancy](#bloque-6--multi-tenancy)
- [Publicar en GitHub](#publicar-en-github)
- [Aviso de uso](#aviso-de-uso)

---

## Finalidad

Este repositorio recopila **30 desafíos** organizados en 6 bloques temáticos. El objetivo es aprender a:

- Identificar misconfiguraciones de seguridad en recursos Kubernetes reales.
- Entender el **vector de ataque** detrás de cada vulnerabilidad.
- Aplicar la **corrección mínima** siguiendo buenas prácticas de hardening.

Los manifiestos incluidos contienen la **versión corregida** de cada escenario. Los comentarios al inicio de cada archivo explican el problema original y el cambio aplicado, de modo que puedas comparar con el enunciado del profesor o intentar resolverlo por tu cuenta antes de consultar la solución.

```mermaid
flowchart TB
  subgraph blocks [Progresión del laboratorio]
    B1[Bloque1_RBAC]
    B2[Bloque2_Runtime]
    B3[Bloque3_Red]
    B4[Bloque4_Secretos]
    B5[Bloque5_Admision]
    B6[Bloque6_MultiTenant]
  end
  B1 --> B2 --> B3 --> B4 --> B5 --> B6
```

---

## Requisitos

| Herramienta | Versión recomendada | Notas |
|-------------|---------------------|-------|
| [Minikube](https://minikube.sigs.k8s.io/docs/start/) | Última estable | Clúster local para pruebas |
| [kubectl](https://kubernetes.io/docs/tasks/tools/) | Compatible con Minikube | CLI de Kubernetes |
| [Calico CNI](https://docs.tigera.io/calico/latest/about/) | — | **Obligatorio para el Bloque 3** |

Iniciar Minikube con Calico (necesario para NetworkPolicies del Bloque 3):

```bash
minikube start --cni=calico
```

Para el resto de bloques, el CNI por defecto de Minikube es suficiente.

---

## Estructura del repositorio

```
Kubernetes/
├── README.md
├── .gitignore
├── Bloque 1/          # RBAC y control de acceso (Desafíos 1–5)
├── Bloque 2/          # Hardening de runtime (Desafíos 6–10)
├── Bloque 3/          # Microsegmentación de red (Desafíos 11–15)
├── Bloque 4/          # Secretos y criptografía (Desafíos 16–20)
├── Bloque 5/          # Admisión y cumplimiento (Desafíos 21–25)
└── Bloque 6/          # Multi-tenancy (Desafíos 26–30)
```

Cada bloque contiene archivos `*-manifest.yaml`, uno por desafío.

---

## Convención de los manifiestos

Todos los archivos siguen el mismo formato:

```yaml
# escenario: "Descripción del problema planteado en el enunciado..."
#
# Solución:
# - Problema: Qué vulnerabilidad existe y por qué es peligrosa.
# - Cambio: Qué se modificó para corregirla.

apiVersion: ...
kind: ...
# ... YAML corregido con comentarios inline (# Antes: ...)
```

| Elemento | Descripción |
|----------|-------------|
| `# escenario:` | Texto del enunciado del desafío |
| `# Solución:` → Problema | Explicación del vector de ataque |
| `# Solución:` → Cambio | Corrección aplicada |
| `# Antes:` | Valor vulnerable original (inline en el YAML) |

---

## Cómo usar el laboratorio

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/TU_REPO.git
cd TU_REPO
```

### 2. Aplicar un bloque completo

```bash
kubectl apply -f "Bloque 1/"
kubectl apply -f "Bloque 2/"
# ... y así sucesivamente
```

### 3. Aplicar un ejercicio individual

```bash
kubectl apply -f "Bloque 3/block-ip-manifest.yaml"
```

### 4. Recursos auxiliares (Bloque 4)

Algunos manifiestos del Bloque 4 dependen de Secrets que debes crear antes de aplicarlos:

```bash
kubectl create secret generic raw-secret --from-literal=key='valor-seguro'
kubectl create secret generic db-pass --from-literal=password='contraseña-lab'
kubectl create secret generic prod-secrets --from-literal=token='token-lab'
```

Para el Bloque 3 (Desafío 12), crea el namespace de prueba:

```bash
kubectl create namespace produccion
```

### 5. Verificar una corrección

```bash
# Ejemplo: comprobar seccomp en Desafío 9
kubectl get pod mysql-unconfined -o jsonpath='{.spec.containers[0].securityContext.seccompProfile.type}'

# Ejemplo: comprobar NetworkPolicy en Desafío 11
kubectl get netpol block-metadata-egress -o yaml
```

### 6. Limpiar el clúster

```bash
kubectl delete -f "Bloque 6/"
kubectl delete -f "Bloque 5/"
# ... en orden inverso, o por bloque individual
```

---

## Bloques de ejercicios

### Bloque 1 — RBAC y control de acceso

**Desafíos 1–5** · Control de identidad, permisos y escalada de privilegios mediante roles mal configurados.

| # | Archivo | Tema | Concepto clave |
|---|---------|------|----------------|
| 1 | [`impersonar-manifest.yaml`](Bloque%201/impersonar-manifest.yaml) | Suplantación de identidad | Verbo `impersonate` en ClusterRole |
| 2 | [`pod-manager-manifest.yaml`](Bloque%201/pod-manager-manifest.yaml) | Escalada vía ServiceAccount | Restricción `serviceaccounts/use` |
| 3 | [`auto-cert-approver-manifest.yaml`](Bloque%201/auto-cert-approver-manifest.yaml) | Aprobación de certificados | Signers de CSR peligrosos |
| 4 | [`telemetria-manifest.yaml`](Bloque%201/telemetria-manifest.yaml) | Alcance cluster vs namespace | ClusterRoleBinding → RoleBinding |
| 5 | [`auditor-manifest.yaml`](Bloque%201/auditor-manifest.yaml) | Abuso de finalizers | Subrecurso `pods/finalizers` |

---

### Bloque 2 — Hardening de runtime

**Desafíos 6–10** · Aislamiento del contenedor respecto al nodo: capabilities, namespaces de kernel y perfiles de seguridad.

| # | Archivo | Tema | Concepto clave |
|---|---------|------|----------------|
| 6 | [`minikube-node-manifest.yaml`](Bloque%202/minikube-node-manifest.yaml) | Escape al nodo | Capability `SYS_PTRACE` |
| 7 | [`host-ipc-manifest.yaml`](Bloque%202/host-ipc-manifest.yaml) | Memoria compartida del host | `hostIPC: true` |
| 8 | [`rabbitmq-node-manifest.yaml`](Bloque%202/rabbitmq-node-manifest.yaml) | Red del nodo expuesta | `hostNetwork: true` |
| 9 | [`unconfined-manifest.yaml`](Bloque%202/unconfined-manifest.yaml) | Seccomp desactivado | `seccompProfile: Unconfined` → `RuntimeDefault` |
| 10 | [`sysctl-manifest.yaml`](Bloque%202/sysctl-manifest.yaml) | Modificación del kernel | `securityContext.sysctls` |

---

### Bloque 3 — Microsegmentación de red

**Desafíos 11–15** · NetworkPolicies avanzadas. Requiere **Minikube con Calico**.

| # | Archivo | Tema | Concepto clave |
|---|---------|------|----------------|
| 11 | [`block-ip-manifest.yaml`](Bloque%203/block-ip-manifest.yaml) | Exfiltración a metadatos cloud | `ipBlock.except` para `169.254.169.254/32` |
| 12 | [`namespace-trafic-manifest.yaml`](Bloque%203/namespace-trafic-manifest.yaml) | Selector de namespace incorrecto | `kubernetes.io/metadata.name: produccion` |
| 13 | [`no-external-dns-manifest.yaml`](Bloque%203/no-external-dns-manifest.yaml) | Túneles DNS | Restringir egress UDP/53 a kube-dns |
| 14 | [`connect-clusters-manifest.yaml`](Bloque%203/connect-clusters-manifest.yaml) | Comunicación StatefulSets | Puertos numéricos vs nombrados (6379 / 5672) |
| 15 | [`uni-range-only-manifest.yaml`](Bloque%203/uni-range-only-manifest.yaml) | CIDR mal escrito | `192.168.0.0/0` → `192.168.0.0/16` |

---

### Bloque 4 — Secretos y criptografía

**Desafíos 16–20** · Gestión segura de credenciales, TLS y montaje de volúmenes sensibles.

| # | Archivo | Tema | Concepto clave |
|---|---------|------|----------------|
| 16 | [`manual-token-manifest.yaml`](Bloque%204/manual-token-manifest.yaml) | Token en ConfigMap | Secret `kubernetes.io/service-account-token` |
| 17 | [`python-injection-manifest.yaml`](Bloque%204/python-injection-manifest.yaml) | Inyección de comandos | Eliminar shell intermedia `sh -c` |
| 18 | [`tls-secret-manifest.yaml`](Bloque%204/tls-secret-manifest.yaml) | Claves TLS débiles | Separar `tls.crt` / `tls.key`, RSA 4096 |
| 19 | [`link-secret-manifest.yaml`](Bloque%204/link-secret-manifest.yaml) | Symlink attack | `readOnly: true` en volumeMount |
| 20 | [`unhashed-secret-manifest.yaml`](Bloque%204/unhashed-secret-manifest.yaml) | Fuga en logs | initContainer sin `echo` de secretos |

---

### Bloque 5 — Admisión y cumplimiento

**Desafíos 21–25** · Políticas de admisión, provenance de imágenes y configuraciones de Ingress.

| # | Archivo | Tema | Concepto clave |
|---|---------|------|----------------|
| 21 | [`sidecar-manifest.yaml`](Bloque%205/sidecar-manifest.yaml) | Inyección de sidecars | Subrecurso `deployments/podtemplate` |
| 22 | [`untrusted-manifest.yaml`](Bloque%205/untrusted-manifest.yaml) | Image provenance | Registro autorizado `registro.universidad.edu` |
| 23 | [`compliance-label-manifest.yaml`](Bloque%205/compliance-label-manifest.yaml) | Labels obligatorios | `seguridad-revisada: "true"` |
| 24 | [`ingress-exploit-manifest.yaml`](Bloque%205/ingress-exploit-manifest.yaml) | Snippet injection | Eliminar `configuration-snippet` |
| 25 | [`webhook-mutating-manifest.yaml`](Bloque%205/webhook-mutating-manifest.yaml) | DoS por webhook | `failurePolicy: Fail` → `Ignore` |

---

### Bloque 6 — Multi-tenancy

**Desafíos 26–30** · Aislamiento de recursos entre equipos y protección de la infraestructura del nodo.

| # | Archivo | Tema | Concepto clave |
|---|---------|------|----------------|
| 26 | [`resource-quota-manifest.yaml`](Bloque%206/resource-quota-manifest.yaml) | Agotamiento de CPU | Typo `requets.cpu` y límites excesivos |
| 27 | [`limit-range-manifest.yaml`](Bloque%206/limit-range-manifest.yaml) | Mínimos imposibles | `defaultRequest` superior a RAM de Minikube |
| 28 | [`shared-volume-manifest.yaml`](Bloque%206/shared-volume-manifest.yaml) | Fuga inter-tenant | `hostPath` → `PersistentVolumeClaim` |
| 29 | [`tolerations-manifest.yaml`](Bloque%206/tolerations-manifest.yaml) | Evadir taints | `tolerations: [{operator: Exists}]` |
| 30 | [`exposed-metrics-manifest.yaml`](Bloque%206/exposed-metrics-manifest.yaml) | Métricas del Kubelet | Permisos sobre `nodes/metrics`, `nodes/proxy` |

---

## Publicar en GitHub

Si clonas este repositorio y quieres alojarlo en tu propia cuenta de GitHub, sigue estos pasos.

### 1. Crear el repositorio en GitHub

Ve a [github.com/new](https://github.com/new), elige un nombre (por ejemplo `kubernetes-security-lab`) y **no** inicialices con README (ya existe en local).

### 2. Inicializar Git en local (si aún no lo hiciste)

```bash
cd /ruta/al/repositorio/Kubernetes
git init
git add README.md .gitignore "Bloque 1/" "Bloque 2/" "Bloque 3/" "Bloque 4/" "Bloque 5/" "Bloque 6/"
git commit -m "docs: añadir README y manifiestos de seguridad Kubernetes (Bloques 1-6)"
```

### 3. Conectar con el remoto y publicar

Sustituye `TU_USUARIO` y `TU_REPO` por tus datos:

```bash
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

### 4. Compartir con compañeros

Una vez publicado, comparte la URL del repositorio. Tus compañeros pueden clonarlo con:

```bash
git clone https://github.com/TU_USUARIO/TU_REPO.git
```

---

## Aviso de uso

> **Solo para entornos de laboratorio.** Los manifiestos contienen contraseñas, tokens y configuraciones de ejemplo pensadas exclusivamente para Minikube o clústeres de práctica. **No desplegar en producción** sin revisión adicional.

Este material se distribuye con fines **educativos**. Úsalo de forma responsable y únicamente en entornos controlados.

---

*Laboratorio de Seguridad en Kubernetes — Material de práctica para auditoría y hardening de clústeres.*
