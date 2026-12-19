# Azure Serverless Site Monitor

An uptime monitor built on Azure Functions. Every 5 minutes it checks 12 websites, saves the status code and response time, shows the results on a small dashboard and sends an email when a site goes down.

The live demo is offline because the Azure subscription it ran on has been closed. The screenshots below show it working.

![Dashboard](screenshots/dashboard-live.png)

## How it works

![Architecture](screenshots/scheme.png)

- A timer-triggered Python function (`code/functions/monitor`) requests each site, measures the response time and writes the result to Azure Table Storage.
- A second, HTTP-triggered function (`code/functions/api`) reads the results and returns them as JSON.
- The dashboard (`dashboard/index.html`) is a static page in Blob Storage that calls the API from the browser.
- When a site fails, the monitor function calls a Logic App, which sends the alert email. In the Terraform code the Logic App action is only a placeholder and `LOGIC_APP_TRIGGER_URL` is not set, so both have to be added by hand. The screenshots show the email step set up in the portal.
- All resources are defined in Terraform, split into four modules: `storage`, `keyvault`, `functions` and `alerting`. State is kept in a remote Blob Storage backend.
- A GitHub Actions workflow runs `terraform fmt` and `terraform validate` on every push and pull request to `main`.

## Run it

You need the Azure CLI (logged in with `az login`), Terraform 1.5 or newer, Azure Functions Core Tools v4 and Python 3.11.

1. Create a storage account for the Terraform state once (name must be unique):

   ```bash
   az group create --name rg-tfstate --location polandcentral
   az storage account create --name <your-state-account> --resource-group rg-tfstate --sku Standard_LRS --https-only true --min-tls-version TLS1_2
   az storage container create --name tfstate --account-name <your-state-account>
   ```

   Then put your account name and `tfstate` into `storage_account_name` and `container_name` in the `backend` block of `code/terraform/main.tf`. The values there belong to my old subscription.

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
   sed -i "s|https://func-sitemonitor-dev.azurewebsites.net|$(terraform -chdir=../terraform output -raw api_endpoint)|" ../../dashboard/index.html
   az storage blob upload --account-name $(terraform -chdir=../terraform output -raw storage_account_name) \
     --container-name '$web' --name index.html --file ../../dashboard/index.html --content-type text/html --overwrite
   ```

5. Remove everything when you are done: `terraform destroy`.

## Security choices

I reviewed this repo again in December 2026 without deploying it, so this section is based on the code only. In this review I also turned on `https_only` and updated `requests` to 2.34.2, because 2.31.0 has known security holes. I checked both without Azure: `terraform validate` passes, and the site check runs with the new version.

This is a cloud lab, not a certified or audited system. I used CIS Controls v8.1, NIST CSF 2.0 and ISO/IEC 27001:2022 (Annex A) as a checklist, starting with basic cyber hygiene (CIS IG1), and the OWASP Top 10:2025 for the HTTP API. In NIST terms this project is about Protect and Detect.

| What I did | Why this way | Based on |
|---|---|---|
| The storage connection string is a Key Vault secret. The Function App reads it through a Key Vault reference with its own managed identity | As a plain app setting or in the code, anyone who can read the settings or the repo would get the full storage account key | CIS 5.2, NIST PR.AA-01, ISO A.5.17 |
| The Function App identity can only `Get` and `List` secrets | If the app is taken over, the attacker still cannot change or delete anything in the vault | CIS 3.3, NIST PR.AA-05, ISO A.8.3 |
| Both storage accounts and the Function App accept only HTTPS (`https_only`), storage with TLS 1.2 or newer | Over plain HTTP the account key and the results could be read on the way | CIS 3.10, NIST PR.DS-02, ISO A.8.24 |
| The API never puts text from the URL into the table query. `site` is matched in Python and `hours` must be a number, at most 168 | If the URL text went into the OData filter, a caller could change the query and read other rows | OWASP A05:2025 |
| Function logs go to Application Insights, linked to a Log Analytics workspace that keeps them for 30 days | Without central logs I would only see errors like the table 404 while watching the live log | CIS 8.2, NIST PR.PS-04, ISO A.8.15 |
| All resources are in Terraform, and every push and pull request to `main` runs `terraform fmt` and `terraform validate` | A change clicked in the portal is easy to forget. A change in code is visible in git | CIS 4.1, NIST PR.PS-01, ISO A.8.9 |

**Not covered here:** Key Vault purge protection (`purge_protection_enabled = false`), because it cannot be turned off again and would keep every deleted test vault for the whole retention period; a login on the status API (`authLevel` is `anonymous`), because the public dashboard calls it from the browser and it only returns uptime of public sites; the newer Functions extension bundle (`host.json` still uses 3.x, which Microsoft marks as deprecated, and moving to 4.x needs a test deployment); a backup of the results table (there is none, the data can be collected again).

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
