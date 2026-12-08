# 🏗️ Azure Terraform Infrastructure

Azure infrastructure written in **Terraform** using **parent and child modules**. This repo contains only the infra code (no pipeline).

## 📂 Folder Structure

```
├── Environments/
│   └── Prod/                  # 👨‍👦 Parent module
│       ├── main.tf            # Calls the child modules
│       ├── provider.tf        # Provider settings
│       ├── variable.tf        # Variable declarations
│       └── terraform.tfvars   # Variable values
├── Modules/                   # 🧩 Child modules
└── README.md
```

## 🧩 Modules

| Module | Purpose |
|---|---|
| 📁 `RG` | Resource Group to hold resources |
| 🌐 `VNET` | Virtual Network |
| 🔀 `SUBNET` | Subnets inside the VNet |
| 🛡️ `NSG` | Network security rules |
| 🌍 `PUBLIC_IP` | Public IP address |
| 🖥️ `VM` | Virtual Machine |
| 🏰 `BASTION` | Secure VM access from the Azure portal |
| 🗄️ `STORAGE_ACC` | Storage Account |
| 🔑 `KEYVAULT` | Stores secrets, keys and certificates |

> ℹ️ Some modules, such as `KEYVAULT`, are not actively used. They are added for understanding and learning.

## ▶️ How to Use

**You need:** Terraform, Azure CLI and an Azure subscription.

```bash
git clone <your-repo-url>
cd <repo-folder>/Environments/Prod
az login
terraform init
terraform validate
terraform plan
terraform apply
```

Before running:

- ✏️ Update `terraform.tfvars` with your own values.
- 🔧 Check `provider.tf` for your subscription and backend settings, if present.
- 💰 Azure resources cost money. Run `terraform destroy` when you finish practising.

## ⚠️ Note on Username and Password

The username and password in `terraform.tfvars` are **only for learning and understanding**. They are written directly in the code to keep it simple.

🚫 Never do this in real or production projects, and never reuse these values anywhere. Use your own password when deploying, and store real secrets in **Azure Key Vault** or secure pipeline variables.
