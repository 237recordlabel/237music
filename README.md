# 237 Records: website, shop and admin

## Put this project on GitHub (then publish with Vercel)

This folder is the whole website: pages, shop, music player, songs, covers, admin dashboard and database setup. It contains no passwords or keys, so it is safe to upload to a **private** GitHub repository.

**Easiest: GitHub Desktop**
1. Install GitHub Desktop (desktop.github.com) and sign in with your GitHub account.
2. **File → Add local repository →** choose this `237-records-website` folder. If it asks to create a repository, click **create a repository**, then **Create repository**.
3. Click **Publish repository**, keep **Keep this code private** ticked, and click **Publish**.

**Or in the browser (no install)**
1. On github.com click **+ → New repository**, name it `237-records-website`, choose **Private**, and create it.
2. Click **uploading an existing file** and drag in the *contents* of this folder (not the folder itself). GitHub accepts 100 files per upload, so drag `public/assets/images` in a second round if it refuses. Click **Commit changes**.

**Then on Vercel**
1. vercel.com → **Add New → Project → Import** your `237-records-website` repository.
2. Leave **Framework Preset** as *Other*. The settings come from `vercel.json`.
3. Click **Deploy**. Your site is live at `https://237-records-website.vercel.app`, or similar.
4. Connect the database and payments: see *Hosting on Vercel* below and *Go live: step by step*.

Every change pushed to GitHub afterwards goes live automatically.


One project with four parts:

- **The website:** Home, Music, Services, Book, Demo, Shop, About and the legal pages.
- **The shop:** cart, then checkout with MTN MoMo, Orange Money or card through Flutterwave.
- **The `/admin` dashboard:** orders, products, releases, page text, legal pages, settings, demos and bookings.
- **The server functions:** pricing, payment checks and the website forms.

| Piece | Runs on | Cost to start |
|---|---|---|
| Website + server functions (`public/`, `functions/`) | **Cloudflare Pages** | Free |
| Database, admin logins, product photos (`supabase/`) | **Supabase** | Free |
| Payments | **Flutterwave** | Per-transaction fee |

The site gets a free address like `https://records237.pages.dev`. You can add your own domain at any time (see step 6).

---

## How the pieces fit

```
Visitor ──► Cloudflare Pages ──► public/ (pages, images, CSS, JS)
                    │
                    └──► functions/api/*  ──► Supabase (database + photos)
                                          └─► Flutterwave (checks payments)
Admin ──► /admin ──► signs in with Supabase ──► edits the same database
```

- The website loads its products, releases, text and settings from `/api/content`. Cloudflare caches this for 60 seconds, so admin changes show up within a minute.
- If the database can't be reached, the website still works with its built-in content.
- Prices are always worked out on the server (`functions/api/create-order.js` with `public/assets/js/pricing.js`), so nobody can change a price in their browser.
- An order counts as paid only after the server asks Flutterwave directly. This happens on the customer's return page (`/api/verify-payment`) and through Flutterwave's webhook (`/api/flutterwave-webhook`). The webhook covers customers who close the page before returning. When an order is paid, its items come out of stock automatically.

## Files

```
public/                       everything visitors download
  index.html                  the website (template + logic, see "Editing the website code")
  checkout.html               checkout page
  order-complete.html         page Flutterwave sends customers back to
  admin/                      the /admin dashboard (index.html, admin.js, admin.css)
  assets/js/pricing.js        order totals, shared by the browser and the server
  assets/js/shop-config.js    your Flutterwave PUBLIC key
  assets/data/catalog.json    fallback prices if the database is unreachable (generated)
  assets/data/defaults.json   built-in text + legal pages, shown in /admin (generated)
  _headers, robots.txt        security headers; keeps /admin out of search engines
functions/
  api/content.js              GET  site content (products, releases, text, settings)
  api/catalog.js              GET  prices, FCFA rate and delivery fees for checkout
  api/create-order.js         POST prices the cart, saves a pending order
  api/verify-payment.js       GET  confirms a payment with Flutterwave
  api/flutterwave-webhook.js  POST Flutterwave's payment notifications
  api/submit.js               POST demo and booking forms
  api/public-config.js        GET  public Supabase values for /admin
  _lib/                       shared server code
supabase/
  migrations/…_init.sql       database tables, security rules, photo storage
  seed.sql                    starting content (current products, releases, settings)
scripts/build-data.mjs        regenerates seed.sql, catalog.json and defaults.json from index.html
wrangler.toml                 Cloudflare Pages settings
```

---

## Hosting on Vercel (instead of Cloudflare)

The same code runs on Vercel. `api/*.js` are thin Vercel entry points around the handlers in `functions/api/`, and `vercel.json` serves `public/` with the same security headers.

1. Create the Supabase project as in step 1 below.
2. On vercel.com, import the project, or from this folder run:

```bash
npx vercel deploy --prod
```

3. In Vercel go to **Project → Settings → Environment Variables** and add `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `FLW_SECRET_KEY` and `FLW_WEBHOOK_HASH`. Then redeploy.
4. Your address is `https://<project>.vercel.app`. Use it in Supabase (Authentication → URL Configuration) and in the Flutterwave webhook (`/api/flutterwave-webhook`).

Local test of the Vercel setup: `npm run dev:vercel` (http://127.0.0.1:3000, uses `.dev.vars`).

## Go live: step by step

You need a computer with **Node.js 18 or newer** (nodejs.org) for the Cloudflare step. Everything else happens in your web browser.

### 1. Supabase (database)

1. Sign up at **supabase.com** and click **New project**.
   - **Name:** `237-records`.
   - **Database password:** use a strong one and save it in a password manager.
   - **Region:** choose the one closest to your customers. A European region such as *West EU (Paris)* or *Central EU (Frankfurt)* is closest to Cameroon.
2. Open **SQL Editor → New query**. Paste all of `supabase/migrations/20261111000000_init.sql` and click **Run**.
3. Open a second query, paste all of `supabase/seed.sql` and click **Run**. This loads your current 55 products, 8 releases and settings.
4. Go to **Authentication → Sign In / Providers**:
   - Turn **off** "Allow new users to sign up". Only people you add should get in.
   - Leave **Email** turned on.
5. Go to **Authentication → Users → Add user → Create new user**. Enter the admin's email and a strong password, and tick **Auto confirm user**.
6. Make that user an admin. In the **SQL Editor**, run this with their email:
   ```sql
   insert into public.admins (user_id, email)
   select id, email from auth.users where email = 'admin-email@example.com';
   ```
   Repeat steps 5 and 6 for each extra admin.
7. Go to **Project Settings → API Keys** and copy:
   - the **Project URL** (`https://xxxx.supabase.co`, also shown under *Data API*),
   - the **publishable** key (`sb_publishable_…`, or the legacy `anon` key),
   - the **secret** key (`sb_secret_…`, or the legacy `service_role` key). **Keep this one private.**

### 2. Flutterwave (payments)

1. Create a business account at **flutterwave.com** and complete verification (KYC).
2. Ask Flutterwave to turn on **XAF Mobile Money (MTN, Orange)** and **card payments**, including USD.
3. From **Settings → API keys**, copy the **public key** and the **secret key**. Start with the TEST keys.
4. Put the **public** key in `public/assets/js/shop-config.js`.

### 3. Cloudflare Pages (hosting)

1. Sign up at **dash.cloudflare.com**. The free plan is fine.
2. Put your Supabase **Project URL** and **publishable** key in `wrangler.toml` under `[vars]`. Both are public values.
3. On your computer, in this folder, run each command in turn:

```bash
npm install
```

```bash
npx wrangler login
```

```bash
npx wrangler pages project create records237 --production-branch main
```

```bash
npx wrangler pages secret put SUPABASE_SECRET_KEY --project-name records237
```

```bash
npx wrangler pages secret put FLW_SECRET_KEY --project-name records237
```

```bash
npx wrangler pages secret put FLW_WEBHOOK_HASH --project-name records237
```

```bash
npm run deploy
```

Each `secret put` asks you to paste the value. For `FLW_WEBHOOK_HASH`, make up a long random password; you'll paste the same text into Flutterwave in step 5. If `records237` is taken, choose another name everywhere: it becomes `https://<name>.pages.dev`.

**Want it to update automatically?** Put this folder in a GitHub repository. In Cloudflare, open **Workers & Pages → your project → Settings → Builds** and connect the repository. Use build output directory `public` and no build command. Every push then goes live.

### 4. Connect Supabase logins to your address

In Supabase, go to **Authentication → URL Configuration**:
- Set **Site URL** to `https://records237.pages.dev` (your address).
- Under **Redirect URLs**, add `https://records237.pages.dev/admin/`.

The "Forgot your password?" email link needs this.

### 5. Flutterwave webhook

In Flutterwave, go to **Settings → Webhooks**:
- **URL:** `https://records237.pages.dev/api/flutterwave-webhook`
- **Secret hash:** the same text you used for `FLW_WEBHOOK_HASH`.
- Tick the option to receive **charge.completed** events.

### 6. Check it, then switch to live

1. Open `https://records237.pages.dev`.
2. Open `/admin` and sign in.
3. Place a test order with Flutterwave's test cards and test Mobile Money numbers. It should show up in **Orders** as **Paid, to ship**.
4. When it works, replace both Flutterwave keys with the **live** ones:
   - the public key in `shop-config.js`, then run `npm run deploy`,
   - the secret key with `wrangler pages secret put FLW_SECRET_KEY`.

### Add your own domain later

1. Buy one, for example from **Cloudflare → Domain registration** (about $10 a year for a .com).
2. Open **Workers & Pages → records237 → Custom domains → Set up a domain** and follow the steps.
3. Update the addresses in steps 4 and 5 to the new domain.

---

## What the admin can do (`/admin`)

| Section | What it's for |
|---|---|
| **Dashboard** | Sales this month (FCFA and USD), orders waiting to ship, new messages, a 30-day chart, best sellers, low stock |
| **Orders** | Every order. Filter, search, open one to see the customer, phone (with a WhatsApp link) and address, then set Shipped or Delivered and add a private note such as a tracking number |
| **Products** | Add, edit, hide or delete products. Upload photos, set price, sizes and stock (0 shows "Sold out"), change the order. **Categories** edits the shop filter buttons |
| **Releases** | Add or edit releases on the Music page: date, type, genre, cover colour, streaming links |
| **Demos & bookings** | Everything sent through the Demo and Book forms. Reply by email, mark replied, archive |
| **Page text** | Every sentence on the website, in English and French |
| **Legal pages** | Privacy, Terms, Refunds and Cookies, section by section |
| **Settings** | FCFA rate, delivery fees, contact email and phones, social media links |

Changes go live within about a minute. Add `?fresh=1` to the website address to see them straight away.

**Before taking real orders, set these in /admin:**
- **Settings → Shop:** your real delivery fees. The current 2,000 / 3,500 FCFA and $20 are placeholders.
- **Settings → Shop:** your FCFA rate (now 600 per US dollar).
- **Legal pages:** replace every `[bracketed]` item.

## One-file version (opens on any phone, no server)

```bash
node scripts/build-single.mjs
```

This creates `dist/237-records.html`, with all styles, scripts, fonts and product photos embedded (about 1.7 MB). Send it to a phone and open it in Chrome or Safari; it works offline.

It shows the built-in content. With no server behind it, the cart's button becomes **"Order by email"**, which opens an email to the label with the order filled in.

Once the site is live, build it with your address instead:

```bash
node scripts/build-single.mjs https://records237.pages.dev
```

The cart's **Check out** button then opens the real payment page, carrying the cart along.

## Running it on your computer

You need Node.js and Docker Desktop.

```bash
npm install
```

```bash
npx supabase start
```

```bash
cp .dev.vars.example .dev.vars
```

```bash
npm run dev
```

- `npx supabase start` creates a local database with the tables and starting content.
- After copying `.dev.vars`, paste in the local keys that `npx supabase status` prints.
- `npm run dev` serves the site at http://127.0.0.1:8788. To create a local admin, add a user in the local Supabase Studio (http://127.0.0.1:54323), then run the SQL from step 1.6.

## Editing the website code

`public/index.html` holds all the page markup (inside `<x-dc>…</x-dc>`) and the logic (`class Component extends DCLogic`).

**Template syntax:**
- `{{name}}` inserts a value returned by `renderVals()`.
- `<sc-if value="{{cond}}">` shows a block only when the value is true.
- `<sc-for list="{{items}}" as="x">` repeats a block for each item.
- `sc-camel-on-click="{{handler}}"` attaches an event handler.

**Content:** the built-in content lives in `TB` (text), `R_DEF` (releases), `MERCH_DEF` (products), `CATS_DEF` (categories) and `LEGAL_DEF` (legal pages). Anything saved in the database replaces it.

**After changing built-in content in `index.html`**, run `npm run data`. This regenerates `seed.sql`, `catalog.json` and `defaults.json`. For example, adding a new text key makes it appear in /admin.

**Never edit** the generated runtime and React files in `public/vendor/`.
