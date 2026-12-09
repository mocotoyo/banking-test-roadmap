# Roadmap incremental

[← Volver al portal](../README.md)

| Ola | Entregable | Estado |
|---|---|---|
| 0 | Compose, Swarm, QA local | Reportado; repetir smoke |
| 1 | OpenShift TEST: builds, registry, PVC y SCC | Observado; guardar configuración |
| 2 | GitHub privado, CI, Argo CD manual, evidencias | Pendiente |
| 3 | Dashboard de transacciones y replay | Mejora preparada, sin desplegar |
| 4 | Istio/Kiali, mTLS, tráfico interno, JWT y autorización | Pendiente |
| 5 | Canary y rollback con servicio HTTP sin estado | Pendiente |
| 6 | PROD lab separado, secretos y Kafka TLS/SASL | Diseño |
| 7 | EKS temporal bajo presupuesto | Alterno |
| 8 | Vault, Keycloak, RabbitMQ, observabilidad avanzada e IA | Opcional, activar por demanda |

Criterio: no promover sin smoke, digest, evidencia y revisión. Mantener los cambios de seguridad en un entorno dedicado hasta validar conectividad. No desplegar todos los operadores o clústeres a la vez.
