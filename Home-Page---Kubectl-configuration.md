Welcome to the kubernetes-the-hard-way wiki!

The steps in this guide assume you are running centos 7 and have configured all necessary pre-requisites and allocated enough resources. 

**Install Kubectl on the first master node -** we will use this master node as the staging area to deploy all components. Set up ssh-keygen if necessary for easier access

**Linux**
`wget https://storage.googleapis.com/kubernetes-release/release/v1.15.4/bin/linux/amd64/kubectl`

`chmod +x kubectl`

`sudo mv kubectl /usr/local/bin/`

Verification:
`kubectl version --client`

