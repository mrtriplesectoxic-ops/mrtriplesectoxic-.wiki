
3. In GitHub: Settings → Pages → Source: `main` branch, folder `/`, Save.
4. Add DNS record at your registrar:
- CNAME: name `www` → value `YOUR_GITHUB_USERNAME.github.io`
- (Optional) For apex `mrtriplesectoxic.com` use A records to:
  - 185.199.108.153
  - 185.199.109.153
  - 185.199.110.153
  - 185.199.111.153
5. Wait for propagation, then enable HTTPS in Pages settings if needed.

If you prefer Netlify/Vercel instead, follow their dashboard prompts to add a custom domain and they handle the SSL and DNS guidance.

---

If you want, tell me:
- Which host you want (GitHub Pages, Netlify, Vercel, or something else).
- Your GitHub username (so I can show the exact CNAME target and example remote URL).
- Whether you want me to prepare a GitHub repo manifest or a CI workflow file. I’ll generate the required files/commands for you to copy.