# THAI TESTCELL Operations demo

This is a static UI prototype for daily activities, engine test runs, equipment, and PM. It currently uses sample data. A database, backend API, email delivery, and Admin authorization are not implemented.

## GitHub and Azure Static Web Apps

1. Create an empty GitHub repository, preferably private.
2. Open PowerShell in `E:\AI\testcell-operations-swa` and run:

```powershell
git init
git add .
git commit -m "Initial Testcell Operations demo"
git branch -M main
git remote add origin https://github.com/OWNER/REPOSITORY.git
git push -u origin main
```

Replace `OWNER/REPOSITORY` with the repository path.

3. In Azure Portal, create a **Static Web App**, connect the GitHub repository and `main` branch, choose the **Custom** build preset, set App location to `/`, and leave API location and Output location empty.
4. Copy the Azure deployment token. In GitHub repository **Settings → Secrets and variables → Actions**, create `AZURE_STATIC_WEB_APPS_API_TOKEN` and paste the token as its value.
5. Push to `main`. The included `.github/workflows/deploy.yml` deploys the site. Open the URL in the Azure Static Web App overview after the workflow succeeds.

## Login note

`staticwebapp.config.json` requires authentication and redirects signed-out users to Microsoft Entra sign-in. Azure's preconfigured Entra provider can accept accounts outside the Thai Airways tenant. Restricting login to the company's tenant requires a tenant-specific custom provider and Entra app registration. Admin roles and protected data APIs are not implemented in this prototype.
