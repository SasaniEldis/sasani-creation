# Sasani Creation — Website

A clean, hand-built static version of the Sasani Creation site. Plain HTML + CSS + a
little JavaScript — no WordPress, no build step, free to host.

**Tagline:** Creativity is in You.

## Files

```
sasani-creation/
├── index.html      # Home
├── blog.html       # Words of Life (blog listing)
├── school.html     # School of Creativity
├── css/style.css   # All styling (organized in labeled sections)
├── js/main.js      # Mobile menu, footer year, form handling
├── assets/         # Put images/logo here
└── README.md
```

## Preview locally

Just open `index.html` in your browser. Or run a tiny local server:

```bash
cd sasani-creation
python3 -m http.server 8000
# then visit http://localhost:8000
```

---

## Deploy free on GitHub Pages

1. Create a free account at https://github.com
2. Create a new **public** repository (any name, e.g. `sasani-creation`).
3. Upload all these files (either drag-and-drop in the browser under
   "uploading an existing file", or use git):

   ```bash
   cd sasani-creation
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/sasani-creation.git
   git push -u origin main
   ```

4. In the repo, go to **Settings → Pages**.
5. Under "Build and deployment", set **Source: Deploy from a branch**, pick
   branch **main** and folder **/ (root)**, then **Save**.
6. Wait ~1 minute. Your site goes live at:

   `https://YOUR-USERNAME.github.io/sasani-creation/`

Every time you push a change, the site updates automatically.

---

## Later: use your own domain (removes the github.io part)

Buying a domain (e.g. `sasanicreation.com`) is the only paid part (~$10–12/year
from Namecheap, Cloudflare, Porkbun, etc.). Hosting stays free.

Once you own a domain:

1. Create a file named `CNAME` (no extension) in this folder containing only
   your domain:

   ```
   sasanicreation.com
   ```

2. At your domain registrar, add these DNS records pointing to GitHub Pages:

   | Type  | Name | Value                  |
   |-------|------|------------------------|
   | A     | @    | 185.199.108.153        |
   | A     | @    | 185.199.109.153        |
   | A     | @    | 185.199.110.153        |
   | A     | @    | 185.199.111.153        |
   | CNAME | www  | YOUR-USERNAME.github.io |

3. In **Settings → Pages → Custom domain**, enter your domain and enable
   **Enforce HTTPS**.

That's it — your site now loads at `sasanicreation.com` with no `.github.io`
and no `.wordpress`.

---

## Make the newsletter form real

The subscribe form on the home page is a placeholder. To collect real emails
for free, sign up with one of these and paste their form snippet in place of
the `<form class="subscribe-form">` block in `index.html`:

- **Buttondown** — https://buttondown.email (generous free tier)
- **Mailchimp** — https://mailchimp.com
- **Formspree** — https://formspree.io (just emails you the submissions)

## Customizing

- **Colors & fonts:** edit the variables at the top of `css/style.css`
  (the `:root { ... }` block).
- **Logo/images:** drop files in `assets/` and reference them, e.g.
  `<img src="assets/logo.png" alt="Sasani Creation">`.
- **Blog posts:** each post is a `<article class="post-card">` block in
  `blog.html` — copy one to add another.
- **LinkedIn link:** replace `https://www.linkedin.com/` in the footer of each
  page with the founder's actual profile URL.
