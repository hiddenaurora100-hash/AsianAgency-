# Asian Agency, Real Estate Consultants

Static site: `index.html` plus `assets/` (hero video, logo, office photos). No build step.

## Run locally
    npx serve .

## Deploy
1. Push to GitHub:
       git init && git add . && git commit -m "Initial site"
       git branch -M main
       git remote add origin https://github.com/<you>/asian-agency-site.git
       git push -u origin main
2. In Vercel: Add New > Project > import the repo. Framework Preset: Other. Leave Build Command and Output Directory empty. Deploy.

Every push to `main` then redeploys automatically.
