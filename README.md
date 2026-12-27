# THAI TESTCELL Operations demo

This repository contains a static UI prototype for daily activities, engine test runs, equipment, and PM. It displays sample data and is intended for demonstration.

## Deploy to Cloudflare Pages

1. Sign in to the [Cloudflare Dashboard](https://dash.cloudflare.com/).
2. Open **Workers & Pages** > **Create application** > **Pages** > **Connect to Git**.
3. Connect GitHub and select `copcuncup/Testcell`. Set the production branch to `main`.
4. Configure the project as a static site:
   - Framework preset: **None**
   - Root directory: `.` (the repository root containing `index.html`)
   - Build command: leave empty
   - Build output directory: `.` (publish the repository root)
5. Select **Save and Deploy**. Subsequent pushes to `main` will trigger deployments.

This site does not need a build step or deployment secret. Do not add secrets to the source code.

## Limitations

This is a demo with sample data. It has no database, authentication, admin authorization, or real email delivery.
