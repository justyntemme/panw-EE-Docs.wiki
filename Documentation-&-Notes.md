## AWS
### EKSCTL

- Create Cluster
    
    ```bash
    eksctl create cluster --name zoom-cluster-2 --region us-east-2  --profile $profile
    ```
    
- Generate kubeconfig
    ```bash
    eksctl utils update-kubeconfig --name your-cluster-name --region your-region
    ```
## Azzure
### AWS-cli

- Install
    
    ```bash
    brew update && brew install azure-cli
    ```
    
- Login
    ```bash
    az login
    ```