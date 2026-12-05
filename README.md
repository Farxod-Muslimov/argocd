## ArgoCD Applications per EKS Cluster

Name of the folder represent name of the EKS Cluster (Except HelmCharts).

```
|
├── HelmCharts                 # All Helm Charts
|   ├── MyChart1
|   │   ├── templates
|   |   |   ├── deployment.yaml
|   |   |   ├── service.yaml
|   │   ├── Chart.yaml
|   │   ├── values_prod.yaml   # PROD Values
|   │   └── values.yaml        # Default Values
|   └── MyChart2
|       ├── templates
|       |   ├── deployment.yaml
|       |   ├── service.yaml
|       ├── Chart.yaml
|       ├── values_prod.yaml   # PROD Values
|       └── values.yaml        # Default Values
|
└── k8s-prod                   # EKS Cluster name
    ├── applications
    │   ├── app1.yaml
    │   └── app2.yaml
    └── root.yaml              # Root ArgoCD Application
``` 
