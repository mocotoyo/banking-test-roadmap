# Arquitecturas por ambiente

[← Volver al portal](../README.md)

## CI/CD y promoción lógica (objetivo)
```mermaid
flowchart LR
 G[GitHub privado] --> C[CI: Maven + smoke + revisión]
 C --> R[Artefacto por digest]
 C --> P[PR GitOps]
 P --> S[TEST avanzado: Argo CD manual]
 P --> Q[QA local: validación]
 Q --> D[PROD lab: aprobación]
 Q -. alterno .-> A[EKS temporal]
 R --> S
 R --> Q
 R --> D
 R -.-> A
```
El build binario interno de OpenShift observado es una vía distinta de GHCR; no se afirma que el digest del build interno sea idéntico al de otra construcción. Para promoción inmutable, copiar la misma imagen OCI entre registros, verificar digest y arquitectura, y aprobar su uso. No enviar código ni credenciales del clúster a runners públicos.

## DEV / TEST Swarm
```mermaid
flowchart LR
 U[PC] -->|8080| D[Compose: Spring Boot]
 U -->|8081| S[Swarm: servicio Spring Boot]
 D --> K1[Kafka KRaft]
 S --> K2[Kafka KRaft]
 K1 --> V1[Volumen local]
 K2 --> V2[Volumen Swarm]
```
## QA Docker Desktop
```mermaid
flowchart LR
 U[PC] -->|8082:8080| S[Service]
 S --> A[Deployment Spring Boot]
 A --> K[StatefulSet Kafka]
 K --> V[PVC local]
 G[GitOps propuesto] -.-> A
```
## OpenShift TEST avanzado
```mermaid
flowchart LR
 B[BuildConfig binario] --> R[Registry interno]
 R --> A[Spring Boot Deployment]
 R --> K[Kafka StatefulSet]
 G[Git privado] -.-> C[Argo CD: manual]
 C -.-> A
 C -.-> K
 U[PC] -->|9090:8080| A
 S[Service / Route según configuración] --> A
 A -->|TCP 9092| K
 K --> V[PVC NFS 1 GiB]
 P[SCC restricted-v2] --- A
 P --- K
 I[Istio / Kiali: pendiente] -.-> A
```
## PROD lab (diseño)
```mermaid
flowchart LR
 G[PR aprobado] --> A[Argo CD]
 A --> D[Spring Boot]
 U[Cliente autorizado] --> I[Gateway + JWT]
 I -->|mTLS| D
 D --> K[Kafka externo TLS/SASL]
 D --> O[Prometheus / Kiali]
 K --> P[Persistencia y backup]
```
## AWS alterno (diseño)
```mermaid
flowchart LR
 G[Git privado] --> E[ECR privado]
 G --> A[Argo CD opcional]
 E --> K[EKS temporal: 1 nodo]
 A -.-> K
 U[PC] -->|8084 port-forward| K
 K --> P[gp3 PVC]
 K -.-> M[Istio / Kiali opcional]
```
Sin balanceador público de la app, NAT dedicado o MSK permanente en el perfil económico. El acceso al API de EKS requiere red y autenticación autorizadas; no abrirlo universalmente. PROD y AWS no están validados.
