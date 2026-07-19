# Oracle Terraform

This section manages Oracle Cloud Infrastructure resources with Terraform. It currently includes:

- A VCN with public and private subnet layout.
- A public Always Free VM with a reserved public IP.
- A private Ampere A1 Flex VM with no public IP.
- Security lists for public web/SSH/VPN access and private VCN-only access.
- An OCI Object Storage bucket intended for Terraform state.
- Outputs for the public VM IP, private A1 VM IP, and SSH jump command.

## Files

The Terraform files currently live in the repository root:

```text
provider.tf
variables.tf
network.tf
compute.tf
outputs.tf
object_storage.tf
a1_network.tf
a1_compute.tf
a1_outputs.tf
backend.hcl.example
```

The `a1_*.tf` files are split out so the private A1 VM resources are easy to identify and target separately.

## Local Configuration

Create a local `terraform.tfvars` file with real OCI values:

```hcl
tenancy_ocid     = "ocid1.tenancy.oc1..example"
user_ocid        = "ocid1.user.oc1..example"
fingerprint      = "aa:bb:cc:dd:..."
private_key_path = "/path/to/oci-api-key.pem"
region           = "uk-london-1"
compartment_ocid = "ocid1.compartment.oc1..example"
ssh_public_key   = "ssh-ed25519 AAAA..."

bucket_name = "projects-terraform-state"
namespace   = "your-object-storage-namespace"
```

Do not commit `terraform.tfvars`.

## Backend State

The committed backend block is intentionally empty:

```hcl
backend "oci" {}
```

Put real backend values in a local ignored `backend.hcl`:

```hcl
bucket    = "projects-terraform-state"
namespace = "your-object-storage-namespace"
key       = "oracle-tf/terraform.tfstate"
region    = "uk-london-1"
```

Initialize or migrate state with:

```sh
terraform init -backend-config=backend.hcl -migrate-state
```

Backend values cannot use `var.*`, because Terraform loads backend configuration before variables are available.

## Usage

Format and review:

```sh
terraform fmt
terraform plan
```

Apply:

```sh
terraform apply
```

Save a readable plan:

```sh
terraform plan -no-color > plan.txt
```

## SSH Access

The private A1 VM has no public IP. Connect through the public VM using the generated output:

```sh
terraform output a1_instance_ssh_command
```

Or use an SSH config alias with `ProxyJump`.

## Destroying Only The A1 VM Area

Terraform loads all `*.tf` files in the directory together, so files are not independent state boundaries. To review removal of only the A1/private resources, use a targeted plan first:

```sh
terraform plan \
  -target=oci_core_instance.a1_private_instance \
  -target=oci_core_subnet.private_subnet \
  -target=oci_core_security_list.private_instance_security_list
```

Then use targeted destroy only after confirming the plan:

```sh
terraform destroy \
  -target=oci_core_instance.a1_private_instance \
  -target=oci_core_subnet.private_subnet \
  -target=oci_core_security_list.private_instance_security_list
```

For stronger long-term separation, move shared networking, compute, databases, and state bootstrap into separate Terraform root modules with separate state keys.
