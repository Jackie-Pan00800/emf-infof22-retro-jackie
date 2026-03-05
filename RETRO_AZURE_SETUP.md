# Retro Gaming Setup (Docker + Azure + CI/CD)

## 1) Local API test

```powershell
cd api
npm install
npm start
curl http://localhost:3000/api/health
curl http://localhost:3000/api/games
```

## 2) Local Docker test

```powershell
cd api
docker build -t retro-api:local .
docker run -p 3000:3000 retro-api:local
```

## 3) Azure resources

```powershell
$RG="rg-retro"
$LOC="eastus"
$ACR="retroacrxxxxx"
$ACA_ENV="aca-env-retro"
$ACA_APP="retro-api"
$SWA_NAME="swa-retro-xxxxx"

az login
az group create -n $RG -l $LOC
az extension add --name containerapp --upgrade
az extension add --name staticwebapp --upgrade
az provider register --namespace Microsoft.App
az provider register --namespace Microsoft.OperationalInsights

az acr create -n $ACR -g $RG --sku Basic
$ACR_LOGIN_SERVER = az acr show -n $ACR -g $RG --query loginServer -o tsv
az acr build --registry $ACR --image retro-api:v1 --file api/Dockerfile api

az containerapp env create -n $ACA_ENV -g $RG -l $LOC
az containerapp create `
  -n $ACA_APP `
  -g $RG `
  --environment $ACA_ENV `
  --image "$ACR_LOGIN_SERVER/retro-api:v1" `
  --target-port 3000 `
  --ingress external `
  --registry-server $ACR_LOGIN_SERVER
```

## 4) SWA backend link (/api proxy)

```powershell
$ACA_ID = az containerapp show -n $ACA_APP -g $RG --query id -o tsv
az staticwebapp backends link `
  -n $SWA_NAME `
  -g $RG `
  --backend-resource-id $ACA_ID `
  --backend-region $LOC
```

## 5) GitHub configuration for workflows

### Secrets

- `AZURE_CREDENTIALS`
- `AZURE_STATIC_WEB_APPS_API_TOKEN`

### Repository Variables

- `AZURE_RESOURCE_GROUP`
- `AZURE_LOCATION`
- `AZURE_ACR_NAME`
- `AZURE_CONTAINERAPP_NAME`
- `AZURE_CONTAINERAPP_ENV`
