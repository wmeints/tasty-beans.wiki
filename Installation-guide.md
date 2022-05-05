This section covers the installation of the sample application on Kubernetes.

## Installing runtime services

Before running the application, we need to install some runtime services on the cluster.
We need to deploy the following components:

- Istio
- Dapr

Let's get started by installing Istio first.

### Installing Istio

We use a service mesh to solve several cross-cutting concerns in the infrastructure:

* Observability of individual services
* Traffic management for services
* Authentication/authorization between services

Execute the following script to install the service mesh:

```console
./deploy-istio.ps1
```

After installing the service mesh components, it's time to install the Dapr services.

### Installing Dapr

Another critical component of the solution is Dapr. We use Dapr to solve another set of cross-cutting concerns in the solution:

* Resiliency for network calls made to various infrastructural services.
* Abstraction of infrastructural components to change them between dev/test environments.

Execute the following command to install Dapr.

```console
./deploy-dapr.ps1
```
## Deploying the solution

Once we have the infrastructure services available on the cluster, we can install the solution.
Please follow the instructions in the following sections to build and install the solution.

### Building the images

Use the following command to build the images:

```console
./build-images.ps1
```

Once the script is completed successfully, we can deploy the solution to Kubernetes.

### Deploying the Helm chart

Use the following command to deploy the docker images and other components to the Kubernetes cluster:

```console
./deploy-chart.ps1
```

### Configure host settings

Add the following entries to your host file to access the solution:

```text
127.0.0.1    recommend.coffee
127.0.0.1    identity.recommend.coffee
```

Please note that you may need a different IP if you're using Minikube, kind, or a remote cluster!

### Importing the self-signed certificates

The solution uses two self-signed certificates to enable TLS. You'll need to trust these certificates on your machine for the solution to work properly in the browser. You can find the public keys in the following files:

* `charts/recommend-coffee/charts/shared/identity-recommend-coffee.cert` - identity.recommend.coffee
* `charts/recommend-coffee/charts/shared/recommend-coffee.cert` - recommend.coffee

On Windows you can import these to the trusted root certificate authorities. On Linux, you need to copy both files to `/usr/local/share/ca-certificates/`.

## Verifying the installation

You can verify the installation using one of the test scripts from VSCode.

* `tests/register-product.http` - Registers a product in the catalog
* `tests/register-subscription.http` - Registers a new subscription

Run both scripts to register a sample product and subscription. When these scripts complete successfully, you have a working environment.
You can verify the results by following these additional steps:

* Execute `istioctl dashboard jaeger`
* In the Jaeger UI select `istio-ingressgateway.istio-system` from the services dropdown
* Click on *Find Traces*

Find a trace with 57 spans (it contains the path `/registration/`). Click on it to open the details screen. You should see a screen that is similar to the image below.

![Screen showing trace details for the register subscription operation](https://user-images.githubusercontent.com/1550763/164166160-e9433233-d810-4002-a59e-3d92ac05c1da.png)

That's it, you have a fake solution for selling coffee subscriptions.