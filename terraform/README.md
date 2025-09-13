# EKS Terraform Configuration

This Terraform configuration creates a minimal but production-ready EKS cluster on AWS.

## Resources Created

- **VPC**: Custom VPC with public and private subnets across 2 availability zones
- **EKS Cluster**: Managed Kubernetes cluster with control plane
- **EKS Node Group**: Managed worker nodes in private subnets
- **IAM Roles**: Service roles for cluster and node groups with required policies
- **Security Groups**: Network security for cluster and nodes
- **NAT Gateways**: For private subnet internet access
- **Internet Gateway**: For public subnet internet access

## Prerequisites

1. AWS CLI configured with appropriate credentials
2. Terraform >= 1.0 installed
3. kubectl installed (for cluster access after deployment)

## Usage

1. Copy the example terraform.tfvars file:
   ```bash
   cp terraform.tfvars.example terraform.tfvars
   ```

2. Edit `terraform.tfvars` with your desired values:
   ```hcl
   cluster_name = "your-cluster-name"
   aws_region = "us-west-2"
   ```

3. Initialize and apply the configuration:
   ```bash
   terraform init
   terraform plan
   terraform apply
   ```

4. Configure kubectl to access your cluster:
   ```bash
   aws eks --region <your-region> update-kubeconfig --name <cluster-name>
   ```

## Configuration Options

| Variable | Description | Default |
|----------|-------------|---------|
| `cluster_name` | Name of the EKS cluster | `claude-eks-cluster` |
| `aws_region` | AWS region for deployment | `us-west-2` |
| `kubernetes_version` | Kubernetes version | `1.28` |
| `node_instance_types` | EC2 instance types for worker nodes | `["t3.medium"]` |
| `node_desired_size` | Desired number of worker nodes | `2` |
| `node_min_size` | Minimum number of worker nodes | `1` |
| `node_max_size` | Maximum number of worker nodes | `4` |

## Outputs

After successful deployment, the configuration provides:
- Cluster endpoint and ARN
- VPC and subnet IDs
- Kubectl configuration template
- Security group IDs

## Cost Considerations

This minimal setup includes:
- EKS cluster: ~$73/month for the control plane
- EC2 instances: Varies by instance type and count
- NAT Gateways: ~$45/month each (2 for high availability)
- Data transfer charges

## Security Features

- Worker nodes in private subnets
- Cluster API endpoint accessible from internet (can be restricted)
- Security groups with minimal required access
- IAM roles with least-privilege policies

## Cleanup

To destroy all resources:
```bash
terraform destroy
```

**Note**: Ensure all Kubernetes resources (LoadBalancers, PVCs, etc.) are deleted before running terraform destroy to avoid orphaned AWS resources.
