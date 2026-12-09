# Matriz de casos de uso y evidencias

[← Volver al portal](../README.md)

| ID | Prueba | Resultado esperado | Estado |
|---|---|---|---|
| F01 | Salud y página | HTTP 200, aplicación disponible | Web OpenShift observada; health por repetir |
| F02 | 7 compras habitual | 7 únicas, Bs 306, Bs 0 beneficio | Pendiente smoke |
| F03 | Campaña activa | 7 únicas, Bs 10 beneficio | Pendiente |
| F04 | Reenvío Bs 60 | contador duplicate aumenta, sin nueva compra | Pendiente |
| F05 | Reinicio aplicación | historial recuperado si Kafka conserva eventos | Pendiente |
| F06 | Persistencia broker | PVC sigue Bound; eventos recuperables | Bound observado; recuperación pendiente |
| G01 | GitOps manual | Diff revisado; Synced / Healthy y digest correcto | Pendiente |
| M01 | Tráfico HTTP desde sidecar | grafo y tasa HTTP en Kiali | Pendiente |
| M02 | mTLS STRICT | cliente mesh permitido; cliente sin mTLS rechazado | Pendiente |
| M03 | Identidad | SA permitida 200; SA ajena 403 | Pendiente |
| M04 | JWT | inválido 401; sin token o permiso 403; válido 200 | Pendiente |
| M05 | Canary HTTP sin estado | 10/30/50% aproximado por muestra; rollback 100% estable | Pendiente |
| O01 | Kafka / métricas | compras procesadas y duplicadas correlacionables | Pendiente |
| A01 | EKS | smoke, digest, costo y limpieza | Alterno |

Registrar fecha, ambiente lógico, versión, digest saneado, resultado real y evidencia sin datos internos. No publicar logs ni capturas sin revisión. Kiali muestra telemetría de workloads en la malla, no un grafo de todos los entornos. Kafka fuera de malla no demuestra mTLS; TCP no muestra contenido de transacciones.
