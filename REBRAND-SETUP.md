# Moving the site to blucatcreations.com

A checklist for switching the live site from **blucatdev.com** to **blucatcreations.com**
and forwarding the old domain. Allow about an hour, plus waiting time for DNS and the
HTTPS certificate.

**Do these in order.** The code already points at `blucatcreations.com`, so set up the
new domain first (Parts 1–3), then push the code (Part 4), then forward the old domain
(Part 5). Doing Part 5 first would take the site offline until the rest is done.

---

## Part 1 — Porkbun: point blucatcreations.com at GitHub Pages

1. Log in to Porkbun → **Domain Management**.
2. Find **blucatcreations.com** → click **DNS** (or **Details → DNS Records**).
3. **Delete the default records** Porkbun added when you bought it. They are usually:
   - an `ALIAS` (or `A`) record on the root pointing to `pixie.porkbun.com`
   - a `CNAME` record for `*` pointing to `pixie.porkbun.com`

   Leave any `MX` / `TXT` records alone if you've set up email on this domain.
4. Add these records (leave **Host** blank for the root domain, TTL can stay at the default):

   | Type  | Host  | Answer / Value         |
   |-------|-------|------------------------|
   | A     | *(blank)* | `185.199.108.153` |
   | A     | *(blank)* | `185.199.109.153` |
   | A     | *(blank)* | `185.199.110.153` |
   | A     | *(blank)* | `185.199.111.153` |
   | AAAA  | *(blank)* | `2606:50c0:8000::153` |
   | AAAA  | *(blank)* | `2606:50c0:8001::153` |
   | AAAA  | *(blank)* | `2606:50c0:8002::153` |
   | AAAA  | *(blank)* | `2606:50c0:8003::153` |
   | CNAME | `www` | `kc-ket.github.io` |

   These are GitHub Pages' published addresses. They're the same ones blucatdev.com
   uses now, so you can compare against blucatdev.com's DNS page to check.

## Part 2 — GitHub: verify the new domain (recommended, stops domain takeover)

1. GitHub → your profile picture → **Settings** → **Pages** (left sidebar, under
   "Code, planning, and automation").
2. **Add a domain** → enter `blucatcreations.com` → GitHub shows a **TXT record**
   (host like `_github-pages-challenge-KC-Ket`, plus a value).
3. In Porkbun DNS for blucatcreations.com, add that **TXT** record exactly as shown.
   (Porkbun adds `.blucatcreations.com` itself, so paste only the part before it into **Host**.)
4. Back in GitHub, click **Verify**. It can take a few minutes to go through.

## Part 3 — GitHub: switch the repo's custom domain

1. Go to the repo **KC-Ket/blucatdev.github.io** → **Settings** → **Pages**.
2. Under **Custom domain**, replace `blucatdev.com` with `blucatcreations.com` → **Save**.
3. Wait for the DNS check to show a green tick (minutes to a couple of hours).
4. Once it's available, tick **Enforce HTTPS**. If it's greyed out, GitHub is still
   issuing the certificate. Check back in 15–60 minutes.

> At this point blucatdev.com stops serving the site. That's expected, and Part 5 fixes it.
> To keep the gap short, do Parts 3–5 in one sitting.

**Optional: rename the repo.** The repo name doesn't affect the web address (the custom
domain does), so renaming is only cosmetic. If you rename it (Settings → General →
Repository name, e.g. `blucatcreations.github.io`):
- update `repo:` in `public/admin/config.yml` to the new name,
- run `git remote set-url origin https://github.com/KC-Ket/<new-name>.git` locally,
- GitHub redirects the old repo URL automatically.

## Part 4 — Push the rebranded code

Commit and push the changes in this repo to `main`. The **Deploy to GitHub Pages** action
builds and publishes it. Check the **Actions** tab for a green tick, then visit
https://blucatcreations.com and https://blucatcreations.com/art/.

The RSS → Discord bot now reads the feed from blucatcreations.com. Its memory
(`.github/rss-state.json`) already lists your existing posts under both domains, so it
**won't** re-post old poems and blogs to Discord. If you push before Part 3 is finished,
the bot will fail (and email you) every 30 minutes until the new domain is working. That's
harmless.

## Part 5 — Porkbun: forward blucatdev.com → blucatcreations.com

1. Porkbun → **Domain Management** → **blucatdev.com** → **DNS**.
2. **Delete the GitHub records** on blucatdev.com: the four `A` records (185.199.x.153),
   any `AAAA` records, and the `www` CNAME. Porkbun's forwarder won't work while these
   exist. Keep any `MX`/`TXT` email records.
3. Go back to Domain Management → blucatdev.com → **Details** → click the edit icon next
   to **URL Forwarding** and add a forward:
   - **Hostname:** *(leave blank)*, which means the root domain
   - **Forward traffic to:** `https://blucatcreations.com`
   - **Type:** **Permanent (301)**. A 301 tells Google the move is permanent, so search ranking carries over.
   - **Include the requested URI path:** ✅ on, so `blucatdev.com/writing/` → `blucatcreations.com/writing/`
   - **Wildcard:** ✅ on, which also catches `www.blucatdev.com`
4. Save, wait a few minutes, then test in a private/incognito window:
   - `https://blucatdev.com` → should land on https://blucatcreations.com
   - `https://www.blucatdev.com/writing/poems/be-the-one/` → should land on the same poem on the new domain
5. In GitHub → profile **Settings → Pages**, you can leave **blucatdev.com** verified. It's
   harmless and stops anyone else claiming it on GitHub.

Keep **blucatdev.com registered** (auto-renew on) for at least a couple of years so old
links, business cards and search results keep working.

## Part 6 — Things outside this repo to update

- [ ] **Decap CMS login (`/admin`)**: try logging in at https://blucatcreations.com/admin/.
      If it fails, the OAuth worker (`blucatdev-website.kc-sg27.workers.dev`) may have an
      allowed-origin/domain setting. Open it in the Cloudflare dashboard → Workers →
      Settings → Variables and add/replace `blucatcreations.com`. The GitHub OAuth App's
      callback URL points at the worker, so it doesn't need to change.
- [ ] **Google Search Console**: add `blucatcreations.com` as a property, then use
      **Settings → Change of address** on the old blucatdev.com property.
- [ ] **Links in bios**: Steam developer page, itch.io profile, YouTube, X, Discord, GitHub
      profile, Linktree, Mailchimp signup/footer, email signature.
- [ ] **Profile images & banners**: new versions for each platform are in the brand pack's
      `social/` folder.
- [ ] **Handles & email**: email moved to blucatkerry@gmail.com (December 2026). Handles
      are still `blucatdev` (YouTube, X, itch.io, the Mailchimp list). The site links still
      work as-is. Rename them later if you want the handles to match the new brand.
- [ ] **Press kits**: the site now lists the developer as "Blu Cat Creations". If the Steam
      store page still says "Blu Cat Dev", update it in Steamworks so they match.
