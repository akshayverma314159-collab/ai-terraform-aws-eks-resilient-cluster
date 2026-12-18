# Autonomous EKS Infrastructure (Amazon EKS + Cast AI)

This project provisions a resilient Amazon EKS cluster optimized for autonomous cost reduction. Rather than relying on static managed node groups and the traditional Kubernetes Cluster Autoscaler, this architecture deploys a minimal control plane and grants compute orchestration rights to Cast AI. It continuously analyzes pod resource requests driven by native Horizontal Pod Autoscalers (HPAs) and dynamically provisions cost-effective AWS Spot or On-Demand instances in real time.

## 1. Provision core infrastructure and AI integration

Export your Cast AI API token so credentials stay out of Terraform files:

    export TF_VAR_castai_api_token="your-castai-api-token-here"

Navigate to the `terraform` directory and initialize the providers:

    cd terraform
    terraform init

Review the infrastructure plan to verify that static node groups stay minimal and cross-account IAM roles for Cast AI are defined:

    terraform plan

Provision the VPC, EKS control plane, and Cast AI permissions:

    terraform apply

Append `-auto-approve` to `terraform apply` only after reviewing the plan.

## 2. Authenticate the cluster

Update your local `kubeconfig` to interact with the new control plane, then return to the repository root:

    aws eks --region ap-south-1 update-kubeconfig --name sre-autonomous-cluster
    cd ..

## 3. Deploy workloads and observe AI scaling

With the Cast AI controller running on the cluster, deploy your application manifests to trigger a scaling event:

    kubectl apply -f kubernetes/

Watch Cast AI detect the pending pods and provision right-sized Spot nodes in real time:

    kubectl get nodes -l provisioner.cast.ai/managed=true -w

## 4. Cleanup

Destroy the infrastructure when testing is complete to stop AWS billing:

    cd terraform
    terraform destroy

Append `-auto-approve` only after reviewing the destroy plan.
