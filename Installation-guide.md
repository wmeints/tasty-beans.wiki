This section covers the installation of the sample application on Kubernetes.

## Installing Istio

One of the core networking features of the application is the Istio service mesh. The service mesh enables a couple of things in the sample app:

* Observability of individual services
* Traffic management for services
* Authentication/authorization between services

Execute the following script to install the service mesh:

```console
./deploy-istio.ps1
```

## Installing Dapr

Dapr is a core component for abstracting various infrastructure components in the cluster. Install dapr using the following command:

```console
./deploy-dapr.ps1
```

## Installing shared infrastructure

Almost all services use some shared infrastructure components.
You can install the shared infrastructure using the following command:

```console
./deploy-shared-infra.ps1
```