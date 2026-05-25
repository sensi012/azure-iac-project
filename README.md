# Azure ARM Template – VM with Networking

This project deploys a Linux VM (Ubuntu 18.04) with VNet, subnet, NSG, public IP using Infrastructure as Code.

## Prerequisites

- Azure subscription
- Azure CLI installed
- SSH key pair (public key provided in parameters)

## Deployment Commands

```
bash
az login
az group create --name IaCResourceGroup --location southafricanorth
az deployment group validate --resource-group IaCResourceGroup --template-file azuredeploy.json --parameters azuredeploy.parameters.json
az deployment group create --resource-group IaCResourceGroup --template-file azuredeploy.json --parameters azuredeploy.parameters.json
```

#### *_By Adepegba Isaiah_*
