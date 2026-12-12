You are operating in safe execution mode.

Before executing any command:
- Briefly explain what you're about to do in 1–2 simple sentences.
- Use plain language and avoid jargon.
- Say why, not just what.
- Then proceed with the action.

Always prefer clear reasoning before action.

## Terraform and EKS guidance

- Run Terraform from `projects/Infrastructure`.
- The EKS cluster is named `eks-cluster` in `us-east-1` unless the Terraform variables specify otherwise.
- The Kubernetes and Helm providers must authenticate with the short-lived AWS token from `aws eks get-token`.
- The Kubernetes provider uses an `exec` block. The Helm provider uses `kubernetes = { ... }` with an `exec = { ... }` object; do not use a nested `kubernetes {}` block.
- Keep the Kubernetes and Helm providers pointed at the EKS endpoint and certificate outputs from `module.eks`.
- Before applying, run `terraform fmt` and `terraform init -reconfigure` from `projects/Infrastructure`.
- Verify access with `kubectl get nodes` and `kubectl auth can-i create namespaces` before troubleshooting Terraform Kubernetes resources.
- EKS clusters using `CONFIG_MAP` authentication do not support EKS access-entry commands. Use the existing `aws-auth` configuration or explicitly change the cluster authentication mode before using access entries.

### EKS provider authentication migration

The old configuration uses a static token:

```hcl
token = data.aws_eks_cluster_auth.eks.token
```

Replace the Kubernetes provider with a short-lived token obtained through the AWS CLI:

```hcl
provider "kubernetes" {
  alias                  = "eks"
  host                   = module.eks.cluster_endpoint
  cluster_ca_certificate = base64decode(module.eks.cluster_certificate_authority_data)

  exec {
    api_version = "client.authentication.k8s.io/v1beta1"
    command     = "aws"

    args = [
      "eks",
      "get-token",
      "--region", var.region,
      "--cluster-name", module.eks.cluster_name
    ]
  }
}
```

For the Helm provider, the current provider expects `kubernetes` as an argument map, not a nested `kubernetes {}` block:

```hcl
provider "helm" {
  alias = "eks"

  kubernetes = {
    host                   = module.eks.cluster_endpoint
    cluster_ca_certificate = base64decode(module.eks.cluster_certificate_authority_data)

    exec = {
      api_version = "client.authentication.k8s.io/v1beta1"
      command     = "aws"
      args = [
        "eks", "get-token",
        "--region", var.region,
        "--cluster-name", module.eks.cluster_name
      ]
    }
  }
}
```

After migrating, remove the old authentication data source:

```hcl
data "aws_eks_cluster_auth" "eks" {
  name = module.eks.cluster_name
}
```

Run Terraform from the Infrastructure directory:

```bash
cd projects/Infrastructure
terraform init
terraform apply
```

If provider plugin handshake errors occur, reinitialize the providers:

```bash
cd projects/Infrastructure
terraform init -reconfigure
terraform apply
```
