## Overview
These steps will install all required tooling, set up your EKS cluster contexts, and verify your configuration.

### Step 1: Install Required Tools

Install the latest AWS CLI:
Download and install from the official AWS documentation:
https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

Install the latest kubectl:
Download and install the latest kubectl binary from:
https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html

Install the latest aws-iam-authenticator:
Download the binary from the official GitHub releases page:
https://github.com/kubernetes-sigs/aws-iam-authenticator/releases

### Step 2: Configure Kubernetes Contexts
Run the following commands in PowerShell (run as administrator):
```
$region = "eu-west-2"
$cluster = "ds-applications-cluster"

aws eks update-kubeconfig --name $cluster --alias dev --region $region --profile dev
aws eks update-kubeconfig --name $cluster --alias staging --region $region --profile staging
aws eks update-kubeconfig --name $cluster --alias live --region $region --profile live
```

If you have multiple contexts you need to switch to the context you wish to use (e.g. KBS on Dev, Test or Live).
To find the available contexts run this command:

`kubectl config get-contexts`

This will list your contexts with the current one asterisked -

![image](https://github.com/user-attachments/assets/ca47b161-125f-42cd-81ef-0c145ad5a1fe)

To switch to a 'dev' context run this command: 

`kubectl config use-context dev`

Check you are on the right cluster as this will be the cluster you are deploying to:

`kubectl config get-contexts`

![image](https://github.com/user-attachments/assets/5a8ba986-7aa2-404d-8668-939900ce44ac)

## Goto Part 3 [Deploy KBS to Kubernetes cluster is in the ds-terraform repo wiki](https://github.com/nationalarchives/ds-terraform/wiki/Deploy-KBS-to-Kubernetes-cluster)
