In this section, we'll cover how the deployment of the sample solution. 

There are two layers of deployment for this solution. First, there's the set of Azure resources used in the solution.
Second, there's a layer of resources on top of the Azure resources. These resources are deployed in Kubernetes.

## Azure resources

Application infrastructure and runtime infrastructure components are deployed as Azure resources in the solution.
Please review the diagram below to get an overview of the application and runtime infrastructure for the solution.

![Resource groups](Images/resource-groups.png)

## Kubernetes resources

The microservices that implement the backend for recommend-coffee are deployed as services within Kubernetes. These services typically use 
the application infrastructure for services like data storage and asynchronous communication. The runtime infrastructure is used
to host the service application processes.

## Development resources

Machine learning models used by the solution are trained and deployed using Azure Machine Learning Service. 
The continuous integration and deployment cycle is coordinated from Azure DevOps.