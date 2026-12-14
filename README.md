# azure-container-nodejs-app

Node.js app scaffolded for DevPod workspaces on the Azure provider.

## DevPod on Azure (configured provider)

Provider already installed on this machine:

```
devpod provider add azure -o AZURE_SUBSCRIPTION_ID=22c28aa6-4be8-42c5-b211-755423a95d99 -o AZURE_RESOURCE_GROUP=sri-cloud-share360-azure-subscription-resource-group -o AZURE_REGION=eastus -o AZURE_INSTANCE_SIZE=Standard_D2as_v5 -o AZURE_DISK_SIZE=40
devpod provider list
devpod provider options azure
```

## Full workflow

### 1. Push this folder to GitHub (required — Azure provider source must be a git URL)

```powershell
git remote add origin https://github.com/<YOUR_GITHUB_USER>/azure-container-nodejs-app.git
git branch -M main
git push -u origin main
```

### 2. Create the Azure workspace (creates a VM in East US)

```powershell
devpod up https://github.com/<YOUR_GITHUB_USER>/azure-container-nodejs-app.git --provider azure --id azure-container-nodejs-app --ide vscode-browser
```

### 3. Open in VS Code

```powershell
devpod open --ide vscode azure-container-nodejs-app
devpod open --ide vscode-browser azure-container-nodejs-app
```

### 4. Port forward (app listens on 3000)

```powershell
devpod ssh azure-container-nodejs-app -L 3000:localhost:3000
# then browse http://localhost:3000
```

### 5. Lifecycle

```powershell
devpod status azure-container-nodejs-app
devpod logs azure-container-nodejs-app
devpod stop azure-container-nodejs-app    # deallocates VM, keeps state
devpod up azure-container-nodejs-app      # resume
devpod delete azure-container-nodejs-app  # destroys VM + state
```

## Notes

- Azure provider source must be a git URL (the VM cannot access `C:\` paths).
- The app image is pulled per devcontainer config; prebuilds from `sricloudshare360asrgregistryname.azurecr.io` need `AcrPull` granted on the VM identity (see docs/create-devpod-workspace.md).
- First `devpod up` provisions the VM (few minutes).
