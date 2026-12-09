# Banking Test · Cloud Native Platform Engineering

**Una aplicación bancaria de demostración. Múltiples plataformas. Una evolución hacia GitOps y Zero Trust.**

Spring Boot · Apache Kafka KRaft · Docker · Kubernetes · OpenShift · Argo CD · Istio · AWS

> Portafolio técnico con datos ficticios. No es banca productiva. Este repositorio documenta el laboratorio; el código y los despliegues internos se mantienen separados y privados.

## Arquitectura de referencia

[![Arquitectura multiplataforma: Docker, Swarm, Kubernetes, OpenShift y AWS](docs/assets/arquitectura-referencia.png)](docs/architecture.md)

Pulsa el diagrama para abrir las arquitecturas detalladas por ambiente. Las tarjetas de la sección siguiente abren cada entorno local de forma independiente. **El diagrama combina lo desplegado y el diseño objetivo:** Argo CD, Kiali/Service Mesh de Banking Test, PROD y AWS todavía no están validados como parte de esta aplicación. CI/CD representa el flujo objetivo; el build binario de OpenShift ya fue observado.

## Ambientes · acceso directo

Pulsa cada tarjeta para abrir el ambiente correspondiente en tu navegador.

| Desarrollo | Test | QA |
|:---:|:---:|:---:|
| [![Docker Compose — localhost:8080](docs/assets/docker.svg)](http://localhost:8080)<br>[Abrir Docker Compose](http://localhost:8080) | [![Docker Swarm — localhost:8081](docs/assets/swarm.svg)](http://localhost:8081)<br>[Abrir Docker Swarm](http://localhost:8081) | [![Kubernetes Desktop — localhost:8082](docs/assets/qa.svg)](http://localhost:8082)<br>[Abrir Kubernetes Desktop](http://localhost:8082) |

| Test avanzado | Producción de laboratorio | Nube alternativa |
|:---:|:---:|:---:|
| [![Red Hat OpenShift — localhost:9090](docs/assets/ocp.svg)](http://localhost:9090)<br>[Abrir Red Hat OpenShift](http://localhost:9090) | [![OpenShift / GitOps — Ver arquitectura](docs/assets/prod.svg)](docs/architecture.md#prod-lab-diseño)<br>[Ver OpenShift / GitOps](docs/architecture.md#prod-lab-diseño) | [![Amazon EKS — Ver roadmap de costos](docs/assets/aws.svg)](docs/aws.md)<br>[Ver Amazon EKS](docs/aws.md) |

## Consolas · GitOps y observabilidad

| Entrega continua | Service Mesh | Métricas |
|:---:|:---:|:---:|
| [![Argo CD — localhost:9443](docs/assets/argo.svg)](https://localhost:9443)<br>[Abrir Argo CD](https://localhost:9443) | [![Kiali / Istio — localhost:20001/kiali](docs/assets/kiali.svg)](http://localhost:20001/kiali)<br>[Abrir Kiali / Istio](http://localhost:20001/kiali) | [![Grafana — localhost:3000](docs/assets/grafana.svg)](http://localhost:3000)<br>[Abrir Grafana](http://localhost:3000) |

**Importante:** `localhost` es tu propia computadora, no un servicio alojado en GitHub. Los accesos solo funcionan si el ambiente o su port-forward está iniciado. Si GitHub o el navegador no abre el enlace, copia la dirección que aparece en la tarjeta. PROD y AWS abren documentación, no recursos en ejecución. Los puertos de las consolas son propuestas; comprueba sus servicios y autenticación.

[Guía de accesos y port-forward](docs/access.md) · [Arquitecturas por ambiente](docs/architecture.md)

## Roadmap · de DEV a producción de laboratorio

```mermaid
flowchart LR
  D[DEV / Docker] --> S[TEST / Swarm]
  S --> Q[QA / Kubernetes Desktop]
  Q --> O[TEST avanzado / OpenShift]
  O --> G[GitOps / Argo CD]
  G --> M[Istio / Kiali]
  M --> P[PROD LAB / aprobación]
  P -. alternativa temporal .-> A[AWS EKS]
  classDef observed fill:#e6f4ed,stroke:#16805f,color:#164738;
  classDef planned fill:#f4f6fa,stroke:#697787,color:#344052;
  class D,S,Q,O observed;
  class G,M,P,A planned;
```

| Ola | Entregable | Estado |
|---|---|---|
| 01 | Docker 8080, Swarm 8081, Kubernetes QA 8082 | Reportado operativo |
| 02 | OpenShift 9090, builds internos, SCC restricted-v2 y PVC | Web, pods y PVC observados |
| 03 | CI/CD y Argo CD con aprobación y sincronización manual | Pendiente de integración |
| 04 | Dashboard, eventos Kafka, deduplicación y replay | Mejora preparada; validar |
| 05 | Istio, Kiali, mTLS, JWT, autorización y pruebas negativas | Pendiente |
| 06 | Métricas, canary HTTP y rollback | Pendiente |
| 07 | PROD LAB segregado, backup y promoción aprobada | Diseño |
| 08 | EKS temporal, ECR y almacenamiento gp3 | Alterno; sin aprovisionar |

[Roadmap detallado](docs/roadmap.md) · [Matriz de pruebas y evidencias](docs/tests.md) · [AWS bajo costo](docs/aws.md)

## Caso de negocio · transacciones de prueba

```mermaid
flowchart LR
  U[Navegador] --> S[Spring Boot / API]
  S -->|Evento de compra| K[Kafka KRaft]
  K --> C[Consumidor / deduplicación]
  C --> H[Historial y bonificaciones]
  H --> U
```

- Siete compras ficticias: Bs 306 en total; verificar Bs 10 de beneficio con la campaña activa y Bs 0 en modo habitual.
- Reenvío de una compra: comprobar que no duplique las compras únicas ni el beneficio.
- GitOps: verificar digest, promoción y rollback. Service Mesh: probar mTLS, identidad, JWT, tráfico autorizado/no autorizado y canary HTTP en escenario aislado.

## Seguridad y costos

El repositorio público contiene únicamente diagramas y documentación saneada. No incluye código de aplicación, kubeconfig, credenciales, tokens, endpoints privados, manifiestos reales ni workflows de despliegue. Publicarlo no aprovisiona recursos AWS. La integración de malla y el escenario PROD son propuestas, no resultados de pruebas.

Kiali representa tráfico y telemetría de la malla, no la topología conjunta de Docker, Swarm y todos los clústeres. El acceso mediante port-forward no sustituye las pruebas de autenticación mTLS entre workloads.
