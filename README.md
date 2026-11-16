# Azure Serverless Site Monitor

An uptime monitor built on Azure Functions. Every 5 minutes it checks 12 websites, saves the status code and response time, shows the results on a small dashboard and sends an email when a site goes down.

The live demo is offline because the Azure subscription it ran on has been closed. The screenshots below show it working.

![Dashboard](screenshots/dashboard-live.png)

## How it works

![Architecture](screenshots/scheme.png)

- A timer-triggered Python function (`code/functions/monitor`) requests each site, measures the response time and writes the result to Azure Table Storage.
- A second, HTTP-triggered function (`code/functions/api`) reads the results and returns them as JSON.
- The dashboard (`dashboard/index.html`) is a static page in Blob Storage that calls the API from the browser.
- When a site fails, the monitor function calls a Logic App, which sends the alert email.
- All resources are defined in Terraform, split into four modules: `storage`, `keyvault`, `functions` and `alerting`. State is kept in a remote Blob Storage backend.
- A GitHub Actions workflow runs `terraform fmt` and `terraform validate` on every push.

## Run it

You need the Azure CLI (logged in with `az login`), Terraform 1.5 or newer, Azure Functions Core Tools v4 and Python 3.11.

1. Create a storage account for the Terraform state once (name must be unique):

   ```bash
   az group create --name rg-tfstate --location polandcentral
   az storage account create --name <your-state-account> --resource-group rg-tfstate --sku Standard_LRS --https-only true --min-tls-version TLS1_2
   az storage container create --name tfstate --account-name <your-state-account>
   ```

2. Set your variables and deploy the infrastructure:

   ```bash
   cd code/terraform
   cp terraform.tfvars.example terraform.tfvars   # set alert_email and the list of sites
   terraform init
   terraform plan -out=tfplan
   terraform apply tfplan
   ```

   Before the next step, set the CORS `allowed_origins` value in `modules/functions/main.tf` to your own `dashboard_url` output.

3. Publish the functions:

   ```bash
   cd ../functions
   func azure functionapp publish $(terraform -chdir=../terraform output -raw function_app_name)
   ```

4. Put your API address into the dashboard and upload it:

   ```bash
   sed -i "s|YOUR_FUNCTION_APP_URL_HERE|$(terraform -chdir=../terraform output -raw api_endpoint)|g" ../../dashboard/index.html
   az storage blob upload --account-name $(terraform -chdir=../terraform output -raw storage_account_name) \
     --container-name '$web' --name index.html --file ../../dashboard/index.html --content-type text/html --overwrite
   ```

5. Remove everything when you are done: `terraform destroy`.

## Problems I ran into

- **Wikipedia returned 403.** It blocks requests without a browser `User-Agent`. I added a `User-Agent` header to the request.
- **Writes failed with 404.** The table did not exist after a redeploy. The function now creates the table if it is missing.
- **The dashboard showed every site as down.** The writer and the reader built the PartitionKey from the URL in slightly different ways. One shared `safe_pk()` function fixed it.
- **The Function App could not read Key Vault at startup.** The access policy was applied after the app started. `depends_on` in Terraform fixed the order, but during testing I also set the storage connection string directly as an app setting. Secrets are kept out of the code either way.
- **Quota and deprecations.** The Consumption plan had no quota in my region, so the app runs on a B1 plan. Classic Application Insights is deprecated, so it is now linked to a Log Analytics workspace.

## What I learned

- How to split Terraform into modules and keep state in a remote backend.
- How Managed Identity and Key Vault references work, and why the order of resources matters.
- Reading Function App logs and Application Insights to find out why a request failed.
