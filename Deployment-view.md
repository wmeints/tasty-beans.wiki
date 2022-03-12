In this section, we'll cover how the deployment of the sample solution. 

There are two layers of deployment for this solution. First, there's the set of Azure resources used in the solution.
Second, there's a layer of resources on top of the Azure resources. These resources are deployed in Kubernetes.

## Azure resources

Application infrastructure and runtime infrastructure components are deployed as Azure resources in the solution.
Please review the diagram below to get an overview of the application and runtime infrastructure for the solution.

![Resource groups](Images/resource-groups.png)

You'll find that typically you have a DTAP environment for bringing your code into production.
The environment group in the diagram is implemented for each stage in the DTAP environment:

* Development - Used to integrate various components while new features are developed.
* Test - Used to run functional tests such as integration and end-to-end tests.
* Acceptance - Used to run performance tests before going into production.
* Production - Used to run the production version of the website.

The shared resource group is only deployed once and hosts the development resources used to implement the CI/CD pipeline
and MLOps pipeline in the solution. The images used throughout the DTAP street are stored in a single registry as you'll
only build them once. The same goes for ML models. You'll only build them once and then deploy them to the various
environments.

## Kubernetes resources

The microservices that implement the backend for the solution are deployed as services within Kubernetes.
These services typically use the application infrastructure for services like data storage and asynchronous
communication.

Please see the diagram below to get an understanding of the various Kubernetes resources deployed as part of the
solution.

![Kubernetes resources](Images/kubernetes-resources.png)

There's quite a long chain of servicse communicating with each other. Each microservice is deployed as a deployment
resource so we can scale them on the cluster as needed. Each microservice has a clusterIP service that routes traffic
to the pods in the deployment.

We're using an ingress to route traffic to selected services in the cluster. The following services are exposed over
HTTPS:

* Frontend - For displaying the website where customers can subscribe or manage their subscription.
* Subscriptions - Used from the frontend to manage the subscription.
* Registration - Used from the frontend to subscribe as a new customer.

Note, the frontend is implemented as a SPA so the communication between frontend and the other microservices
happens from the client browser rather than the server that hosts the frontend files.

## Development resources

Machine learning models used by the solution are trained and deployed using Azure Machine Learning Service.
The continuous integration and deployment cycle is coordinated from Azure DevOps.
