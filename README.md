# Vercel Deployment Check

A tiny static website to verify that a Vercel deployment works.

## Deploy with Vercel

1. Extract this ZIP file.
2. Open https://vercel.com and sign in.
3. Choose **Add New → Project**.
4. Import the GitHub repository containing `index.html`, or use the Vercel CLI from this folder:
   ```bash
   npx vercel
   ```
5. For a plain static site, no build command or framework preset is required. Set the output directory to `.` if Vercel asks.
6. Open the deployment URL. You should see **“It works”** and **“Deployment successful”**.

You can also test locally by opening `index.html` in a browser.
