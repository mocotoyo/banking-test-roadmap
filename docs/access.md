# Accesos locales y port-forward

[← Volver al portal](../README.md)

Todos los enlaces apuntan a la máquina que abre el navegador. Inicia los ambientes localmente según sus manifiestos privados. No se necesita exponer servicios al exterior.

| Plataforma | URL | Condición |
|---|---|---|
| Docker Compose | [localhost:8080](http://localhost:8080) | Contenedor en ejecución y puerto publicado |
| Docker Swarm | [localhost:8081](http://localhost:8081) | Stack en ejecución y puerto publicado |
| Kubernetes Desktop | [localhost:8082](http://localhost:8082) | Service o port-forward configurado |
| OpenShift TEST | [localhost:9090](http://localhost:9090) | Port-forward activo |
| Argo CD | [localhost:9443](https://localhost:9443) | Servicio y autenticación confirmados |
| Kiali | [localhost:20001/kiali](http://localhost:20001/kiali) | Servicio, ruta base y autenticación confirmados |
| Grafana | [localhost:3000](http://localhost:3000) | Servicio y autenticación confirmados |

## OpenShift TEST

En una terminal local, conectado al clúster autorizado:

```bash
oc whoami
oc -n banking-test get pods
oc -n banking-test port-forward --address=127.0.0.1 deployment/banking-test 9090:8080
```

Mantén la terminal abierta. Si el pod se reemplaza, reinicia el port-forward. Para reconexión automática, se puede ejecutar un bucle supervisado localmente; no guardes tokens en el script. Reiniciar el PC o expirar las credenciales requiere volver a iniciar o autenticar el acceso. `Ctrl+C` detiene solo el túnel, no la aplicación.

## Argo CD, Kiali y Grafana (ejemplos, no confirmados)

Primero descubre los servicios y puertos:

```bash
oc get svc -A | grep -Ei 'argocd|gitops|kiali|grafana'
```

Ejemplos si los nombres, namespaces y puertos coinciden:

```bash
oc -n openshift-gitops port-forward --address=127.0.0.1 svc/openshift-gitops-server 9443:443
```

```bash
oc -n istio-system port-forward --address=127.0.0.1 svc/kiali 20001:20001
```

```bash
oc -n lab-observability port-forward --address=127.0.0.1 svc/grafana-service 3000:3000
```

Usa una terminal por túnel. No deshabilites autenticación ni TLS. El certificado de Argo CD puede no coincidir con localhost; utiliza la confianza y configuración autorizadas, o la Route legítima si corresponde. Kiali puede exigir un método de autenticación o una ruta base distintos. Verifica antes de publicar evidencias.

## AWS y PROD

No hay enlace de ejecución activo. Consulta [AWS alterno](aws.md) y [PROD LAB](architecture.md#prod-lab-diseño). El port-forward de EKS `localhost:8084` es solo una propuesta para una demostración temporal autorizada.
