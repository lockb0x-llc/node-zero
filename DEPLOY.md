# Node_Zero

A cyberpunk-themed static website featuring "The Whispering Code" and other interactive content.

## Deployment

## Cloudflare Pages (lockb0x.dev, replaces Azure)

lockb0x LLC policy is no Azure. The Lockb0x Sigil mint site now deploys to a free Cloudflare Pages project:

- Project: `lockb0x-sigil` (Cloudflare Pages), connected to this repo, production branch `main`. Pull requests get preview deploys.
- Build command: `npm run build` (generates `css/tailwind.generated.css`). Output directory: `/` (repo root).
- Custom domain: `lockb0x.dev` (and `www.lockb0x.dev`), once the lockb0x.dev zone is on Cloudflare DNS.
- `_redirects` and `_headers` replace `staticwebapp.config.json`. Pages serves its own 404, so no SPA fallback is needed.
- Network: Linea Sepolia (TestNet, chainId 59141), contract `0x4862206B6887D16a359cCa189648a5503B453259`.

The Azure workflow and `staticwebapp.config.json` were removed on 2026-12-05. The Azure Static Web App resource itself (ambitious-grass-04978ff1e) still needs deleting in the Azure portal.


This project is configured to deploy to Azure Static Web Apps automatically.

### Azure Static Web Apps Setup

1. **Prerequisites:**

   - Azure subscription
   - GitHub repository (this repo)
   - Azure Static Web Apps resource

2. **Deployment Configuration:**

   - The GitHub workflow is located in `.github/workflows/azure-static-web-apps.yml`
   - The site uses a build process to generate Tailwind CSS
   - Static web app configuration is in `staticwebapp.config.json`

3. **Required GitHub Secret:**
   - `AZURE_STATIC_WEB_APPS_API_TOKEN`: Deployment token from your Azure Static Web App resource

### Build Process

The site uses Tailwind CSS for styling:

```bash
npm install
npm run build
```

This generates the CSS file at `css/tailwind.generated.css` which is required for the site to display correctly.

### Local Development

1. Install dependencies:

   ```bash
   npm install
   ```

2. Build CSS:

   ```bash
   npm run build
   ```

3. Serve the static files with any local server, e.g.:
   ```bash
   python -m http.server 8000
   # or
   npx serve .
   ```

### Project Structure

- `index.html` - Main homepage
- `header.html` - Shared header component
- `the-whispering-code/` - Interactive story content
- `css/` - Stylesheets including Tailwind configuration
- `js/` - JavaScript functionality
- `staticwebapp.config.json` - Azure Static Web Apps routing configuration

## License

See `License.md` for details.
