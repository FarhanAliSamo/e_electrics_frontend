# Frontend Deployment Guide (Hostinger & Vercel)

This guide covers deploying **E Electrics CRM Frontend** to production on **Hostinger Web Hosting** (recommended single-account setup alongside `api.yourdomain.com`) or **Vercel**.

---

## Architecture Overview (Recommended Hostinger Setup)

Use **one domain** with **two free subdomains** on your Hostinger plan:

| Service | Subdomain | Type |
|---|---|---|
| **Frontend** (`e_electrics_frontend`) | `https://crm.yourdomain.com` | Static React Build (`dist/` + `.htaccess`) |
| **Backend** (`e_electrics_backend`) | `https://api.yourdomain.com` | Hostinger Node.js Web App |

---

## Option 1: Deploy on Hostinger Web Hosting

### Method A: Automated / Git Deployment via hPanel
1. Log in to **Hostinger hPanel → Websites → Add Website**.
2. Assign your subdomain (e.g., `crm.yourdomain.com`) or main domain.
3. Connect GitHub repository **`FarhanAliSamo/e_electrics_frontend`** (`main` branch).
4. Configure build settings:
   - **Build Command:** `npm install && npm run build`
   - **Output / Publish Directory:** `dist`
5. Add Environment Variable before building:
   ```env
   VITE_API_URL=https://api.yourdomain.com/api
   ```
6. Deploy — Vite automatically copies `public/.htaccess` into `dist/.htaccess` so React Router URLs work properly on browser reload.

### Method B: Manual Build & Upload (`public_html`)
If uploading manually via File Manager or FTP:

```bash
# 1. Set production backend URL
VITE_API_URL=https://api.yourdomain.com/api npm run build
```

Upload **all contents inside `dist/`** (including the hidden `.htaccess` file) directly into your subdomain's `public_html/` folder.

> **Important:** Ensure hidden files (dotfiles) are visible in File Manager when uploading so `.htaccess` is not skipped; otherwise refreshing `/documents/...` or `/clients/...` will return `404`.

---

## Option 2: Deploy on Vercel

1. Import **`FarhanAliSamo/e_electrics_frontend`** in Vercel.
2. Set Framework Preset to **Vite**.
3. Add Environment Variable:
   ```env
   VITE_API_URL=https://api.yourdomain.com/api
   ```
4. Deploy. Add a `vercel.json` rewrite rule only if you notice 404 on direct route refreshes:
   ```json
   {
     "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
   }
   ```

---

## Post-Deploy Verification Checklist

1. Open `https://crm.yourdomain.com` and verify SSL padlock + login screen load cleanly.
2. Refresh a nested route such as `/documents/new/INVOICE` to confirm `.htaccess` SPA rewrite works.
3. Open Browser DevTools → **Network** tab and confirm API calls go to `https://api.yourdomain.com/api/...` with no CORS errors (`WEB_ORIGIN` on the backend must match `https://crm.yourdomain.com`).
4. Test UK Post Code search (`RM15 5DS`) on a document form and verify all street addresses load.
