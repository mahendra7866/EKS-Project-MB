DevOps Assignment – AWS EKS + Keycloak Deployment
This project demonstrates a production-style Kubernetes deployment on AWS using Terraform and Kubernetes manifests.

The solution provisions:
- AWS VPC with public and private subnets
- Amazon EKS cluster
- Private worker nodes
- AWS Load Balancer Controller
- External Secrets integration
- PostgreSQL database
- Keycloak deployment
- AWS ALB Ingress
- Monitoring components
Region used:
- us-east-1









Diagram Overview 
 


Worker nodes are deployed inside private subnets.
Outbound internet access is provided using NAT Gateway.

# Prerequisites

Install below tools:
- AWS CLI
- Terraform
- kubectl
- eksctl
- Helm

 

Step 1

Logging to your AWS Account and Create a User provider him Administrator permission so he can deployed AWS resources 
And copy the Secret key ID and access key to configure on your Laptop terminal

 

 

# AWS Configuration

Configure AWS CLI:
using aws configure command so that your terminal can connect to the AWS Account 

aws sts get-caller-identity   # use this command to check connectivity.

 

 

Once AWS is configured create a folder like below to separate resource and manifest file code 

 










First, we will setup Network for the Kubernetes 
Resources created:
•	VPC 
•	Public subnets 
•	Private subnets 
•	Internet Gateway 
•	NAT Gateway 
•	Route tables 

Once All the Resource block are writen 

 


Run
terraform init command to initialize terraform 
It will create a terraform lock file were all plugin and dependencies are store.

 

Run Terraform Plan to see what changes are going to happen 
 



Once Planned is verified you can deploy the changes using terraform apply –auto approve command 
it will won’t asked for approval 
 


Once VPC is create login to the AWS Console and verify all the resources are created or not
 

 




# Step 3 – Create EKS Cluster

 


Navigate to EKS project.
Initialize Terraform:
terraform init
 

It will create following resources 
Resources created:
- Amazon EKS Cluster
- Managed Node Group
- IAM Roles
- Security Groups
Worker nodes are deployed inside private subnets.
 


 

# Step 4 – Configure kubectl Access

Update kubeconfig:


aws eks update-kubeconfig \
--region us-east-1 \
--name devops-assignment-eks


Verify cluster connection:

using 
kubectl get nodes


 


Nodes should be in Ready state
 

# Step 5 – Install AWS Load Balancer Controller

Associate IAM OIDC provider:


eksctl utils associate-iam-oidc-provider \
--region us-east-1 \
--cluster devops-assignment-eks \
--approve


Download IAM policy:


curl -o iam_policy.json \
https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json


Create IAM policy:


aws iam create-policy \
--policy-name AWSLoadBalancerControllerIAMPolicy \
--policy-document file://iam_policy.json


Create IAM service account:


eksctl create iamserviceaccount \
--cluster=devops-assignment-eks \
--namespace=kube-system \
--name=aws-load-balancer-controller \
--role-name AmazonEKSLoadBalancerControllerRole \
--attach-policy-arn=arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
--approve \
--region us-east-1



Install controller using Helm:

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update


 



Install controller:

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
-n kube-system \
--set clusterName=devops-assignment-eks \
--set serviceAccount.create=false \
--set serviceAccount.name=aws-load-balancer-controller \
--set region=us-east-1 \
--set vpcId=<VPC_ID>

  


Verify:
kubectl get pods -n kube-system
 
# Step 6 – Install External Secrets
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

Install External Secrets:
helm install external-secrets external-secrets/external-secrets \
-n external-secrets \
--create-namespace

Verify:
kubectl get pods -n external-secrets


 



 



# Step 7 – Deploy PostgreSQL

Apply PostgreSQL manifest:
kubectl apply -f postgres.yaml

Verify:
kubectl get pods
kubectl get svc


 


# Step 8 – Deploy Keycloak

Apply Keycloak manifest:

kubectl apply -f keycloak.yaml


Verify deployment:

kubectl get pods



Check logs:
kubectl logs deployment/keycloak


Port forward locally:

kubectl port-forward svc/keycloak 8080:80




 


 

 

 







Access application:

http://localhost:8080

Login Credentials:
- Username: admin
- Password: admin123

 


 


# Step 9 – Configure Ingress

Apply ingress manifest:
kubectl apply -f ingress.yaml


Verify ingress:

 kubectl get ingress


AWS ALB will be provisioned automatically.

Access Keycloak using generated ALB DNS name.


 

# Step 10 – Configure Monitoring

Install Metrics Server:


kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

Verify node metrics:
kubectl top nodes

Verify pod metrics:
kubectl top pods


 




Blue-Green Deployment Strategy
Blue-green deployment can be implemented using:
•	Multiple Kubernetes deployments 
•	ALB target groups 
•	Service selector switching 
This enables zero-downtime deployment strategy.

Design Decisions
•	Worker nodes deployed in private subnets for security 
•	NAT Gateway used for outbound internet access 
•	ALB ingress used for AWS-native load balancing 
•	PostgreSQL deployed separately for better persistence management 
•	External Secrets used for secure secret handling 
•	Infrastructure managed using Terraform




 

# Step 11 – Troubleshooting
Below are the few command to troubleshoot
Check cluster resources:

kubectl get pods -A
kubectl get svc
kubectl get ingress
kubectl get nodes

Check pod logs:

kubectl logs <pod-name>

Describe pod:


kubectl describe pod <pod-name>


# Step 12 – Cleanup Resources

Delete Kubernetes resources:

kubectl delete -f ingress.yaml
kubectl delete -f keycloak.yaml
kubectl delete -f postgres.yaml


Destroy EKS infrastructure:


cd eks
terraform destroy -auto-approve


Destroy network infrastructure:


cd ../network
terraform destroy -auto-approve




 
 




DevOps Assignment – AWS EKS + Keycloak Deployment
This project demonstrates a production-style Kubernetes deployment on AWS using Terraform and Kubernetes manifests.

The solution provisions:
- AWS VPC with public and private subnets
- Amazon EKS cluster
- Private worker nodes
- AWS Load Balancer Controller
- External Secrets integration
- PostgreSQL database
- Keycloak deployment
- AWS ALB Ingress
- Monitoring components
Region used:
- us-east-1









Diagram Overview 
 


Worker nodes are deployed inside private subnets.
Outbound internet access is provided using NAT Gateway.

# Prerequisites

Install below tools:
- AWS CLI
- Terraform
- kubectl
- eksctl
- Helm

 

Step 1

Logging to your AWS Account and Create a User provider him Administrator permission so he can deployed AWS resources 
And copy the Secret key ID and access key to configure on your Laptop terminal

 

 

# AWS Configuration

Configure AWS CLI:
using aws configure command so that your terminal can connect to the AWS Account 

aws sts get-caller-identity   # use this command to check connectivity.

 

 

Once AWS is configured create a folder like below to separate resource and manifest file code 

 










First, we will setup Network for the Kubernetes 
Resources created:
•	VPC 
•	Public subnets 
•	Private subnets 
•	Internet Gateway 
•	NAT Gateway 
•	Route tables 

Once All the Resource block are writen 

 


Run
terraform init command to initialize terraform 
It will create a terraform lock file were all plugin and dependencies are store.

 

Run Terraform Plan to see what changes are going to happen 
 



Once Planned is verified you can deploy the changes using terraform apply –auto approve command 
it will won’t asked for approval 
 


Once VPC is create login to the AWS Console and verify all the resources are created or not
 

 




# Step 3 – Create EKS Cluster

 


Navigate to EKS project.
Initialize Terraform:
terraform init
 

It will create following resources 
Resources created:
- Amazon EKS Cluster
- Managed Node Group
- IAM Roles
- Security Groups
Worker nodes are deployed inside private subnets.
 


 

# Step 4 – Configure kubectl Access

Update kubeconfig:


aws eks update-kubeconfig \
--region us-east-1 \
--name devops-assignment-eks


Verify cluster connection:

using 
kubectl get nodes


 


Nodes should be in Ready state
 

# Step 5 – Install AWS Load Balancer Controller

Associate IAM OIDC provider:


eksctl utils associate-iam-oidc-provider \
--region us-east-1 \
--cluster devops-assignment-eks \
--approve


Download IAM policy:


curl -o iam_policy.json \
https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json


Create IAM policy:


aws iam create-policy \
--policy-name AWSLoadBalancerControllerIAMPolicy \
--policy-document file://iam_policy.json


Create IAM service account:


eksctl create iamserviceaccount \
--cluster=devops-assignment-eks \
--namespace=kube-system \
--name=aws-load-balancer-controller \
--role-name AmazonEKSLoadBalancerControllerRole \
--attach-policy-arn=arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
--approve \
--region us-east-1



Install controller using Helm:

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update


 



Install controller:

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
-n kube-system \
--set clusterName=devops-assignment-eks \
--set serviceAccount.create=false \
--set serviceAccount.name=aws-load-balancer-controller \
--set region=us-east-1 \
--set vpcId=<VPC_ID>

  


Verify:
kubectl get pods -n kube-system
 
# Step 6 – Install External Secrets
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

Install External Secrets:
helm install external-secrets external-secrets/external-secrets \
-n external-secrets \
--create-namespace

Verify:
kubectl get pods -n external-secrets


 



 



# Step 7 – Deploy PostgreSQL

Apply PostgreSQL manifest:
kubectl apply -f postgres.yaml

Verify:
kubectl get pods
kubectl get svc


 


# Step 8 – Deploy Keycloak

Apply Keycloak manifest:

kubectl apply -f keycloak.yaml


Verify deployment:

kubectl get pods



Check logs:
kubectl logs deployment/keycloak


Port forward locally:

kubectl port-forward svc/keycloak 8080:80




 


 

 

 







Access application:

http://localhost:8080

Login Credentials:
- Username: admin
- Password: admin123

 


 


# Step 9 – Configure Ingress

Apply ingress manifest:
kubectl apply -f ingress.yaml


Verify ingress:

 kubectl get ingress


AWS ALB will be provisioned automatically.

Access Keycloak using generated ALB DNS name.


 

# Step 10 – Configure Monitoring

Install Metrics Server:


kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

Verify node metrics:
kubectl top nodes

Verify pod metrics:
kubectl top pods


 




Blue-Green Deployment Strategy
Blue-green deployment can be implemented using:
•	Multiple Kubernetes deployments 
•	ALB target groups 
•	Service selector switching 
This enables zero-downtime deployment strategy.

Design Decisions
•	Worker nodes deployed in private subnets for security 
•	NAT Gateway used for outbound internet access 
•	ALB ingress used for AWS-native load balancing 
•	PostgreSQL deployed separately for better persistence management 
•	External Secrets used for secure secret handling 
•	Infrastructure managed using Terraform




 

# Step 11 – Troubleshooting
Below are the few command to troubleshoot
Check cluster resources:

kubectl get pods -A
kubectl get svc
kubectl get ingress
kubectl get nodes

Check pod logs:

kubectl logs <pod-name>

Describe pod:


kubectl describe pod <pod-name>


# Step 12 – Cleanup Resources

Delete Kubernetes resources:

kubectl delete -f ingress.yaml
kubectl delete -f keycloak.yaml
kubectl delete -f postgres.yaml


Destroy EKS infrastructure:


cd eks
terraform destroy -auto-approve


Destroy network infrastructure:


cd ../network
terraform destroy -auto-approve




 
 




