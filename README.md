# Multi-Node Kubernetes Cluster Provisioning via Kubeadm & Terraform

This project demonstrates how to design and provision a self-managed, production-ready Kubernetes multi-node cluster from scratch on AWS EC2 instances. Moving away from managed platforms like EKS, this project highlights a deep architectural understanding of the Kubernetes Control Plane internals, networking via Calico CNI, and Infrastructure as Code (IaC) using Terraform.

## 🏗️ Architecture Overview

The infrastructure consists of a dedicated VPC hosting three Ubuntu 22.04 LTS compute instances:
*   **`k8s-master`** (1 Instance - `t3.medium`): Hosts the Kubernetes Control Plane components (kube-apiserver, etcd, kube-scheduler, kube-controller-manager).
*   **`k8s-workers`** (2 Instances - `t3.small`): Run actual application workloads managed by the control plane.
*   **Networking**: Fully isolated VPC network with security groups meticulously tailored for Kubeadm communication ports and a robust pod network overlay powered by **Calico CNI**.

---

## 📁 Project Structure

```text
kubeadm-aws-project/
├── .gitignore               # Excludes local Terraform state and secret keys
├── README.md                # Comprehensive documentation of the architecture
├── bootstrap.sh             # Bash script automating OS hardening & K8s installation
├── nexacart-production.yml  # Multi-object manifest deploying the NexaCart Backend
├── main.tf                  # Defines AWS compute and networking topology
└── providers.tf             # Core Terraform version locking and AWS configuration
⚡ Deployment & Bootstrapping Steps
1. Infrastructure Provisioning (IaC)
Ensure your AWS credentials are configured locally, update the key_name variable inside main.tf to point to your SSH key, and execute:

Bash
terraform init
terraform plan
terraform apply -auto-approve
2. Automated Node Preparation
During the instance launch phase, Terraform utilizes AWS user_data to automatically execute bootstrap.sh. This script runs the following tasks under the hood:

Permanently disables swap memory (required by kubelet).

Configures kernel modules (overlay, br_netfilter) and sysctl networking parameters for packet forwarding.

Installs and configures containerd as the production Container Runtime Interface (CRI), setting the SystemdCgroup driver to true.

Locks and installs specific versions of core K8s binaries (kubeadm, kubelet, kubectl).

3. Initializing the Control Plane (Master Node)
SSH into your provisioned Master instance and initialize the cluster overlay network matching Calico's native CIDR block:

Bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
Once execution completes, copy the generated cluster administrative credentials to your user profile:

Bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g)$HOME/.kube/config
4. Deploying the Calico CNI (Pod Networking)
Apply the official Calico manifests on the Master node to activate Pod-to-Pod and Node-to-Node cross-cluster network bridges:

Bash
kubectl create -f [https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/tigera-operator.yaml](https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/tigera-operator.yaml)
curl [https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/custom-resources.yaml](https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/custom-resources.yaml) -O
kubectl apply -f custom-resources.yaml
5. Joining Worker Nodes
SSH into each of your Worker instances and run the specific kubeadm join token token printed out by the Master node during initialization (execute with sudo):

Bash
sudo kubeadm join <MASTER_PRIVATE_IP>:6443 --token <secret_token> --discovery-token-ca-cert-hash sha256:<hash>
🚀 Running Production Workloads (NexaCart App)
The repository provides a modular, production-ready sample manifest (nexacart-production.yml) implementing high-availability design patterns:

ConfigMap: Injects loose environment configuration details dynamically.

Deployment: Controls 3 highly-available replicas spread across the separate worker nodes using a zero-downtime RollingUpdate strategy.

Service (NodePort): Safely exposes the operational workloads mapping traffic straight to container target ports.

Deploy the manifest directly from the Master node:

Bash
kubectl apply -f nexacart-production.yml
Verify your cluster status and workloads distribution layout:

Bash
kubectl get nodes -o wide
kubectl get pods -o wide
🛠️ Key Takeaways & Competencies Demonstrated
Self-Managed Infrastructure Mastery: Complete lifecycle control over raw nodes orchestration without abstracted cloud automation dependencies.

Advanced Networking Configuration: Implementing structural overlay networks using CNI operators, validating complex routing rules, and opening target system ports cleanly.

IaC Integration: Utilizing declarative code patterns to reliably feed complex bootstrapping automation flows.