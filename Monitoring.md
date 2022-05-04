This section covers options to monitor the solution while working on it or using it. We'll cover the following topics:

* Getting information about the service mesh
* Getting information about service operations
* Accessing application logs

## Getting information about the service mesh

We've included the Kiali dashboard to observe the behavior of the services in the service mesh. The dashboard shows the following information:

* Service interaction graphs
* Configuration validation information
* Traffic information

You can get access to the Kiali dashboard by executing the following command in a terminal:

```console
istioctl dashboard kiali
```

## Getting information about the service operations

While the Kiali dashboard is great for getting information about the service mesh, it doesn't help you when you need more detailed information about a service operation. To learn more about individual service-calls you'll need the Jaeger dashboard.

You can open the Jaeger dashboard by executing the following command:

```console
istioctl dashboard jaeger
```

## Getting access to application logs

We're collecting all log information into a seq instance inside the Kubernetes cluster. We haven't provided access to this service by default so you have to forward a port to this service. You can do so using the following command:

```console
kubectl port-forward service/seq 8080:80
```

After that you can open seq in your browser by navigating to http://localhost:8080/