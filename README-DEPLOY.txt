MAIMOON HARDWARE WEBSITE — CLOUDFLARE WORKERS DEPLOYMENT

This package is configured for the existing Worker name:
maimoon-hardware-website

Requirements:
- Node.js installed
- Access to the Cloudflare account that owns the existing Worker

Deploy:
1. Extract this ZIP.
2. Open Terminal in the extracted folder (the folder containing wrangler.jsonc).
3. Run: npx wrangler login
4. Run: npx wrangler deploy

Review the account and Worker name shown by Wrangler before confirming deployment.
This updates the existing Worker. Its existing custom-domain/route configuration should remain attached to that Worker.
After deployment, test:
https://maimoon-hardware-website.imaimoon083.workers.dev/
and
https://maimoonhardware.com.bd/

If Wrangler reports that the Worker name belongs to a different Cloudflare account, stop and sign in to the correct account. Do not create a differently named Worker if you want to preserve the current domain attachment.
