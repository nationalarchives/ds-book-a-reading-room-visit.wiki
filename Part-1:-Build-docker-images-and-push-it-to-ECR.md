## Overview
Building the docker images (web & api) and pushing them to the AWS ECR is now done through GitHub Actions. Follow the bullet points below this image to build the docker images and push to ECR.

Part 1, build once and store the image in ECR on the DS-intersite account and Part 2, deploy the same image to Dev/Test/Live environment.

![Drawing1](https://user-images.githubusercontent.com/40386980/98025913-3d2c1880-1e02-11eb-8481-1516b05a1bcf.jpg)


### Run the 'KBS Build and Push API & Web' workflow to build the docker images (web & api) and push them to the AWS ECR
* i.   Raise a PR and get your code change approved and merged into `main`.
* ii.  Click on the 'Actions' menu item on https://github.com/nationalarchives/ds-book-a-reading-room-visit.
* iii. Click on the 'KBS Build and Push API & Web' workflow button on the left hand menu.
* iv.  Expand 'Run workflow' dropdown on the right under workflow runs on the main page.
* v.   Select the Web and/or the API checkbox depending on what you are deploying.
* vi.  Enter the build image version as the version Tag. (Get the current version numbers from the AWS console (DS-Intersite London ECR) or the web.yaml and api.yaml in the [Terraform repo](https://github.com/nationalarchives/ds-terraform/tree/main/ds-eksctl) environment cluster and increment by 1.)
* vii. Run the workflow.

## Goto Part 2 [Connecting to an existing Kubernetes cluster](https://github.com/nationalarchives/ds-book-a-reading-room-visit/wiki/Part-2:-Connecting-to-an-existing-(dev,-staging-&-live)-Kubernetes-cluster)


### *** Superseded ***
### Steps 1 to 6 below are now superseded by using the 'KBS Build and Push API & Web' GitHub Action to perform them. So go to the Part 2 document and follow the steps on there - [Connecting to an existing Kubernetes cluster](https://github.com/nationalarchives/ds-book-a-reading-room-visit/wiki/Part-2:-Connecting-to-an-existing-(dev,-staging-&-live)-Kubernetes-cluster)

#### Step 1: Get the latest code from Github (master branch)
Open the power-shell as administrator and navigate to your kbs solution directory on your machine (e.g. cd C:\Repos\ds-book-a-reading-room-visit) and get the latest code from GitHub

`git checkout main'

'git pull'

#### Step 2: Build the kbs-web docker image
Run the below code, change the version number with subsequent number (refer the ECR on DS-intersite ECR-->Repositories-->kbs-web to find the current image tag and increment by 1). Make sure you include the fullstop at the end of the command otherwise you will get a '"docker build" requires exactly 1 argument'.

`docker build -t 500447081210.dkr.ecr.eu-west-2.amazonaws.com/kbs-web:<version> -f Dockerfile-web .`

If you get a message 'error during connect: In the default daemon configuration on Windows, the docker client must be run with elevated privileges to connect.' make sure you have Docker running on your machine.

#### Step 3: Build the kbs-api docker image
Run the below code, change the version number with subsequent number (refer the ECR on DS-intersite ECR-->Repositories-->kbs-api to find the current image tag and increment by 1). Make sure you include the fullstop at the end of the command otherwise you will get a '"docker build" requires exactly 1 argument'.

`docker build -t 500447081210.dkr.ecr.eu-west-2.amazonaws.com/kbs-api:<version> -f Dockerfile-api .`

If you get a message 'error during connect: In the default daemon configuration on Windows, the docker client must be run with elevated privileges to connect.' make sure you have Docker running on your machine.

#### Step 4: Authenticate to the ECR (inter-site account)
Run the below code, replacing <inter-site-profile-account> with your aws.credentials profile name for the DS-intersite (500447081210) account. (You do not have to change the username and password in the command.)

`aws ecr get-login-password --region eu-west-2 --profile <inter-site-profile-account> | docker login --username AWS --password-stdin 500447081210.dkr.ecr.eu-west-2.amazonaws.com`

#### Step 5: Push the kbs web docker image to ECR
Run the below code, change the version number with the build image version

`docker push 500447081210.dkr.ecr.eu-west-2.amazonaws.com/kbs-web:<version>`

#### Step 6: Push the kbs api docker image to ECR
Run the below code, change the version number with the build image version

`docker push 500447081210.dkr.ecr.eu-west-2.amazonaws.com/kbs-api:<version>`

### *** End superseded ***