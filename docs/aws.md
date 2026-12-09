# AWS alterno: EKS temporal y bajo costo

[← Volver al portal](../README.md)

No se crea infraestructura al publicar el repositorio. Primero demostrar Docker Desktop y OpenShift. Si se necesita EKS real, usar una ventana de 4–8 horas con Kubernetes en soporte estándar, un nodo x86 de 8 GiB orientativo, gp3, registry privado y port-forward. Sin HA; únicamente datos ficticios. Istio/Argo CD/Kiali se incorporan solo si hay memoria suficiente. No usar MSK, NAT, ALB/NLB ni servicios administrados de observabilidad por defecto. Un nodo en subnet pública con IP y reglas restrictivas es una alternativa de laboratorio a NAT, no arquitectura de producción; nunca exponer la app ni habilitar SSH público. Restringir el endpoint del API a CIDR autorizado; validar roles y credenciales temporales.

| Escenario | Control plane EKS | Estimación total orientativa* |
|---|---:|---:|
| Roadmap sin recursos | USD 0 | USD 0 de infraestructura nueva |
| 4 h | USD 0.40 | USD 0.76–1.00 |
| 8 h | USD 0.80 | USD 1.52–2.00 |
| 730 h | USD 73 | USD 139–183 |

*Supuesto de planeación: USD 0.10/h EKS estándar + USD 0.08–0.12/h nodo + USD 0.01–0.03/h otros (almacenamiento, IPv4, etc.). No es cotización regional ni incluye impuestos, transferencia extraordinaria, créditos de CPU o recursos olvidados. Confirmar precios y cuenta antes de aprovisionar. Soporte extendido es más costoso. Escalar nodos a cero no elimina el costo del control plane. Usar EKS estándar, no capacidades administradas adicionales salvo necesidad.

Antes de crear: presupuesto/alerta USD 5 o 10 (no es límite duro), aprobación explícita, etiqueta de dueño y caducidad, comprobar cuenta y región, acceso privado/controlado. Después: eliminar servicios de tipo LoadBalancer/Ingress si existen; validar PVC y backups; eliminar el clúster con el mismo método que lo creó; comprobar EC2, EBS, EIP, snapshots, NAT, CloudFormation, ECR y logs; borrar solo recursos dedicados al laboratorio. Consultar Cost Explorer posteriormente, ya que los cargos pueden llegar con retraso.

Fuentes: [EKS pricing](https://aws.amazon.com/eks/pricing/) · [EC2 pricing](https://aws.amazon.com/ec2/pricing/on-demand/) · [EBS pricing](https://aws.amazon.com/ebs/pricing/) · [Eliminar EKS](https://docs.aws.amazon.com/eks/latest/userguide/delete-cluster.html).
