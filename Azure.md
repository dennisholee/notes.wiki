# Terraform

## Setup CLI

Run the following from the working directory.

```
# Mount current working directory to Podman machine's /export/devs
podman machine init -v ${PWD}:/export/devs
podman machine start

# Run terraform from Ubuntu
podman pull ubuntu:latest

# Mount working directory via Podman's machine to containuer's /export
podman run -it -v /export/devs:/export ubuntu /bin/bash

# Update APT - should be running from container's prompt
apt update

# Install sudo and curl packages
apt install sudo curl

# Install Azure CLI - https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Install Terraform
# Follow instructions in https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli
```

## Login to Azure via Command Line

`az login`

## Initialize Terraform

```
terraform init
```