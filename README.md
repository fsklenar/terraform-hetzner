# terraform-hetzner

Terraform code for provisioning virtual servers on [Hetzner Cloud](https://www.hetzner.com/cloud), each with its own SSH key and firewall. Every VM lives in its own folder with an independent Terraform state, plus a helper script that chains Terraform with Ansible to fully configure the server.

## Table of contents

- [Repository structure](#repository-structure)
- [Modules](#modules)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Remote state](#remote-state)
- [Firewall rules](#firewall-rules)
- [Outputs](#outputs)
- [Automated provisioning scripts](#automated-provisioning-scripts)
- [Security notes](#security-notes)
- [License](#license)

## Repository structure

```
.
├── haproxy-vm/               # Proxy VM: WireGuard + HAProxy
│   ├── main.tf               # provider, SSH key, firewall, server, optional floating IP / volume
│   ├── variables.tf
│   ├── outputs.tf
│   ├── terraform.tfvars
│   ├── create-haproxy.sh     # terraform + ansible end-to-end
│   └── README.md
├── linuxadmin-vm/            # Linux admin VM (Podman host, mail and web ports)
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── terraform.tfvars
│   ├── create-linuxadmin.sh  # terraform + ansible end-to-end
│   └── README.md
└── .gitignore
```

## Modules

| Folder | Server name | Purpose | Image | IPv6 | Environment |
|--------|-------------|---------|-------|------|-------------|
| `haproxy-vm` | `proxy-vm` | Public entry point running WireGuard and HAProxy, forwarding traffic to the home Kubernetes cluster | `ubuntu-24.04` | off | `dev` |
| `linuxadmin-vm` | `linuxadmin-vm` | General Linux admin server running containers with Podman, with mail ports open | `ubuntu-26.04` | on | `prod` |

Both use server type `cx23` (2 vCPU, 4 GB RAM) in `nbg1` (Nuremberg) by default.

Each module creates:

- `hcloud_ssh_key` from a local public key
- `hcloud_firewall` with inbound rules
- `hcloud_server` with a cloud-init script that runs `apt-get update` and an upgrade
- Optional `hcloud_floating_ip` and its assignment (`enable_floating_ip`)
- Optional `hcloud_volume`, ext4 and auto-mounted (`enable_volume`, `volume_size`)

All resources are labelled `managed_by=terraform` and `environment=<env>`.

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) `>= 1.14` (`haproxy-vm`) / `>= 1.16` (`linuxadmin-vm`)
- A Hetzner Cloud project and an [API token](https://docs.hetzner.com/cloud/api/getting-started/generating-api-token) with read/write access
- An SSH key pair (the public key is uploaded to Hetzner)
- An S3 bucket and AWS credentials for remote state (see [Remote state](#remote-state))
- For the helper scripts only: Ansible, `kubectl` and the playbooks in the separate `~/IaC/ansible` tree

## Quick start

```bash
# 1. Pick a module
cd haproxy-vm        # or linuxadmin-vm

# 2. Provide the Hetzner token (never commit it)
export TF_VAR_hcloud_token="your-hetzner-api-token"

# 3. Provide AWS credentials for the S3 state backend
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="eu-central-1"

# 4. Review and apply
terraform init
terraform plan
terraform apply
```

Destroy with `terraform destroy`.

## Configuration

Set values in `terraform.tfvars` of the module you are using.

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `hcloud_token` | Hetzner Cloud API token (sensitive) | none | yes, via `TF_VAR_hcloud_token` |
| `server_name` | Name of the server | none | yes |
| `server_type` | Server type (`cx22`, `cx32`, `cpx11`, ...) | `cx22` | no |
| `server_image` | OS image | `ubuntu-24.04` | no |
| `server_location` | `nbg1`, `fsn1`, `hel1`, `ash`, `hil`, `sin` | `nbg1` | no |
| `network_zone` | Network zone matching the location | `eu-central` | no |
| `ssh_public_key_path` | Path to the public key to upload | `~/.ssh/id_rsa.pub` in `haproxy-vm`, none in `linuxadmin-vm` | `linuxadmin-vm` only |
| `environment` | Environment label | `dev` | no |
| `enable_floating_ip` | Create and assign an IPv4 floating IP | `false` | no |
| `enable_volume` | Create and attach an extra volume | `false` | no |
| `volume_size` | Volume size in GB | `50` | no |

## Remote state

Both modules store state in an **AWS S3 bucket** (`eu-central-1`), each under its own key:

| Module | State key |
|--------|-----------|
| `haproxy-vm` | `dev/hetzner-proxyvm/terraform.tfstate` |
| `linuxadmin-vm` | `dev/hetzner-linuxadminvm/terraform.tfstate` |

Credentials come from environment variables or an AWS CLI profile, since backend blocks cannot use Terraform variables.

A commented-out alternative using Hetzner Object Storage (S3-compatible) is included in `main.tf`. It was disabled because of its price. If you enable it, use `terraform init -backend-config=.backend.hcl` and keep `.backend.hcl` out of Git (already in `.gitignore`).

To use your own bucket, edit the `backend "s3"` block in each `main.tf`.

## Firewall rules

All rules are inbound.

| Port | Protocol | `haproxy-vm` | `linuxadmin-vm` |
|------|----------|--------------|-----------------|
| 22 | TCP | restricted IPs | restricted IPs |
| 80, 443 | TCP | any | any (IPv4 + IPv6) |
| 444 | TCP | any | none |
| 51820 | UDP | any (WireGuard) | any (WireGuard) |
| 26000 | UDP | none | any |
| 25, 465, 587, 993 | TCP | none | any (SMTP, SMTPS, submission, IMAPS) |
| 9443 | TCP | none | restricted IPs |
| ICMP | | any | any (IPv4 + IPv6) |

"Restricted IPs" are hard-coded `/32` addresses in each `main.tf`. Update them to your own before applying.

## Outputs

| Output | Description |
|--------|-------------|
| `server_id` | Hetzner server ID |
| `server_name` | Server name |
| `server_ipv4` | Public IPv4 address |
| `server_ipv6` | Public IPv6 address |
| `floating_ip` | Floating IP (when enabled), otherwise `null` |
| `ssh_key_fingerprint` | Fingerprint of the uploaded SSH key |
| `private_ip` | `haproxy-vm` only: static `10.0.1.10`. The private network resources are commented out, so this is a placeholder |

## Automated provisioning scripts

Each module has a script that runs Terraform and then configures the server with Ansible. They expect this layout on the workstation:

```
$HOME/IaC/terraform/terraform-hetzner/   # this repo
$HOME/IaC/ansible/                       # companion Ansible repo (cloud-vps, wireguard, salaserver)
```

and a `.secret` file in the working directory.

### `haproxy-vm/create-haproxy.sh`

1. `terraform apply -auto-approve` and read `server_ipv4`
2. Update the Cloudflare DNS record for `proxy.linuxadmin.eu` (Ansible `common/dns.yaml`)
3. Poll DNS until the record points at the new IP
4. Initial server setup (`01-initial-setup.yaml`)
5. Install WireGuard
6. Fetch the TLS certificate from the Kubernetes cluster (`kubectl get secret ... proxy-linuxadmin-eu-tls-secret`) and install HAProxy with it
7. Reboot the server
8. Update the Kubernetes master configuration (`02-vm-kube-config.yaml`)

### `linuxadmin-vm/create-linuxadmin.sh`

1. `terraform apply -auto-approve`
2. Wait 30 seconds for boot
3. Initial server setup for `linuxadmin.sk` (`01-initial-setup.yaml`)
4. Install Podman and the admin stack (`linuxadmin.yaml`)

The DNS update steps are currently commented out in this script.

## Security notes

- Never commit the Hetzner token, `.secret` or `.backend.hcl`. The last two are in `.gitignore`.
- `terraform.tfvars` is committed. Keep it free of secrets (the token is passed via `TF_VAR_hcloud_token`).
- State files are ignored by Git and stored remotely in S3. Consider enabling bucket versioning, encryption and state locking.
- Review the hard-coded SSH source IPs and open ports before deploying to a new environment.

## License

Licensed under the [GNU General Public License v3.0](haproxy-vm/LICENSE).
