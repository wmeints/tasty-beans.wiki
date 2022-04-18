This page explains various scenarios to run the recommend-coffee locally. Although we recommend, that you set up a cluster in Azure it is possible to run on your development machine. We'll cover the following scenarios:

* [Kind](#kind)
* [Microk8s](#microk8s)
* [Docker for Windows](#docker-for-windows)

## Kind

### Installing kind

You can download Kind from [the website](https://kind.sigs.k8s.io/docs/user/quick-start/#installation). Please follow the instructions to get the binaries on your system. Once you have the binaries, you can create the cluster.

### Configuring the cluster

Start by creating a `config.yml` file with the following content:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
  image: kindest/node:v1.19.1@sha256:98cf5288864662e37115e362b23e4369c8c4a408f99cbc06e58ac30ddc721600
- role: worker
  image: kindest/node:v1.19.1@sha256:98cf5288864662e37115e362b23e4369c8c4a408f99cbc06e58ac30ddc721600
- role: worker
  image: kindest/node:v1.19.1@sha256:98cf5288864662e37115e362b23e4369c8c4a408f99cbc06e58ac30ddc721600
```

This configuration produces a 4 node cluster, one control-plane node and three worker nodes.
Let's take a look at starting the cluster.

### Running the cluster

With the config available, you can start the cluster with the following command:

```console
kind create cluster --config config.yml
```

It will take a while for the cluster to become available. After it's ready, you can configure the loadbalancer support.

### Configuring LoadBalancer support

The sample solution relies on `LoadBalancer` services to expose gateways that route traffic into the cluster.
You'll need to configure the metallb load balancer for this.

First, create the metallb manifests:

```console
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.12.1/manifests/namespace.yaml
```

Next, apply the metallb manifest to deploy the necessary pods:

```console
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.12.1/manifests/metallb.yaml
```

Wait for the pods to reach the running state. You can use the following command to wait for the pods to become available:

```console
kubectl get pods -n metallb-system --watch
```

After the pods have reached ready state, apply the following manifest to enable the load balancer.

```console
kubectl apply -f https://kind.sigs.k8s.io/examples/loadbalancer/metallb-configmap.yaml
```

You're done setting up the Kind cluster. Happy coding!

## MicroK8S

Microk8s is a Kubernetes solution to run the container orchestrator on an edge device or on your local machine. I'm assuming you'll use Ubuntu to install microk8s. Please note that this tool also works on Mac and Windows. For instructions to install this tool on other OSes, please follow [this guide](https://microk8s.io/).

### Installing MicroK8s

You can install the microk8s bits using a snap package. Execute the following command to install the cluster:

```console
 sudo snap install microk8s --classic 
```

The microk8s executable requires sudo without special intervention. To run microk8s as a regular user, execute the following commands:

```console
sudo usermod -a -G microk8s `whoami`
sudo chown -f -R `whoami` ~/.kube
newgrp microk8s
```

Next, execute the following command to retrieve the status of the cluster:

```console
microk8s status --wait
```

### Configuring LoadBalancer support

You'll need to take an extra step to enable LoadBalancer support. Execute the following command to install the metallb load balancer:

```console
microk8s enable metallb
```

When asked, enter the following IP-range: `172.19.255.200-172.19.255.250`.

### Enabling istio

Microk8s has specific commands to enable istio on the cluster. You can use the following command to install istio on the Kubernetes cluster:

```console
microk8s enable istio
```

Please note, you don't need to run the `./deploy-istio.ps1` command when using this option.

## Docker for Windows

### Installing Kubernetes

To install Kubernetes on Docker for Windows, you need to enable it in the settings panel. Open up the settings panel and select `Kubernetes` on the left side of the window.

![image](https://user-images.githubusercontent.com/1550763/163763279-36e38eee-fb5a-4a11-b3d2-04b8ca13418d.png)

Next, check the box `Enable Kubernetes`. 
Finally, click `Apply & Restart`.

No additional steps are required to make Kubernetes work in this mode.

### Memory and CPU configuration

You may need to adjust the amount of memory that's available to Docker for Windows. You can find the settings for CPU and memory in the Docker for Windows settings window.
