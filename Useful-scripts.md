This section covers the scripts available in the root of the repository. These scripts are typically used to modify your local environment in some way. They can also be used to install various parts of the solution.

This solution includes several useful scripts:

* `build-images.ps1`  
  This script builds the docker images for the solution. You can use `-ReleaseVersion` to build a specific tag, `-ServiceName` to build a specific service and `-ContainerRegistry` to change the registry to build for.
* `remove-chart.ps1`  
  This script removes the deployed Helm chart from your Kubernetes cluster. You
  can use this script as a cleanup if you're using your Kubernetes installation
  for more than the demo solution.
* `remove-images.ps1`  
  This script removes any docker images related to the demo solution. This
  script is beneficial if you find that you're not getting the right
  images deployed on your Kubernetes cluster.
* `deploy-istio.ps1`  
  This script deploys Istio with the demo profile to provide a light-weight
  service mesh on top of Kubernetes.
* `deploy-dapr.ps1`  
  This script deploys the Dapr operator on your Kubernetes cluster without
  high-availability.
* `deploy-chart.ps1`  
  This script deploys the application chart to your Kubernetes cluster. You can
  choose to deploy the latest version of a specific version by providing the
  `-ReleaseName` parameter.
* `restart-deployments.ps1`  
  This script restarts all deployments. Use this if you've forgotten to deploy
  Istio or Dapr before deploying the Helm chart.
* `clean-resources.ps1`  
  This script cleans up resources that remain behind when deploying the
  application chart fails.
