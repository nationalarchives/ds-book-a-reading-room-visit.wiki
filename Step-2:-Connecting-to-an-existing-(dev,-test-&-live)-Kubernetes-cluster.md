## Overview
This guide help the user to configure the connection to an existing AWS EKS cluster

### Step 1: Install and Set Up kubectl
On your localhost [install the kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

### Step 2: Install and configure AWS CLI
On the bastion host [install and configure AWS CLI](https://github.com/nationalarchives/terraform-modules#11-install-aws-cli)

### Step 3: Install aws-iam-authenticator 
[Install the aws-iam-authenticator](https://docs.aws.amazon.com/eks/latest/userguide/install-aws-iam-authenticator.html)

### Step 4: Allow the Kubectl to access the AWS EKS control plane
To allow the Kubectl to access the AWS EKS control plane, user have to update the kubectl config. To update the config use the following command

`aws eks --region eu-west-2 update-kubeconfig --name <eks-cluster-name> --profile <devdsadmin>`

here the region, name of the cluster and user profile have to be updated. (Get the EKS cluster name from AWS console for the Dev, Test and Live accounts. See screenshot bottom of the page for those used at present.)

if you've multiple contexts, to find the available contexts

`kubectl config get-contexts`

to switch to a context 

`kubectl config use-context <context name from the previous list of context >`

make sure you are on the right cluster

`kubectl config get-contexts`

![image](https://user-images.githubusercontent.com/40386980/127825212-b5d42b3a-84fe-4694-a80e-f6c6caa22dab.png)

- [Step 1: Build docker images and push it to ECR](https://github.com/nationalarchives/ds-book-a-reading-room-visit/wiki/Step-1:-Build-docker-images-and-push-it-to-ECR/)
[Major Step 3: Deploy KBS to Kubernetes cluster] is in the ds-terraform repo wiki (https://github.com/nationalarchives/ds-terraform/wiki/Step-3:-Deploy-KBS-to-Kubernetes-cluster)
