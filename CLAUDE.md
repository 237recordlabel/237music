# CLAUDE.md

237 Records site + shop + /admin. Cloudflare Pages (static `public/` + `functions/`) and Supabase (Postgres, Auth, Storage). Read README.md first.

- Run locally: `npx supabase start`, copy `.dev.vars.example` to `.dev.vars` with the local keys, then `npm run dev` (http://127.0.0.1:8788).
- `public/index.html`: template inside `<x-dc>…</x-dc>`, logic in the inline `<script type="text/x-dc" data-dc-script>` (`class Component extends DCLogic`). Template tags: `{{x}}`, `<sc-if value>`, `<sc-for list as>`, `sc-camel-on-<event>`, `sc-camel-view-box`. Not JSX. Any new `{{value}}` must be returned from `renderVals()`.
- Built-in content: `TB` (text, EN + FR), `R_DEF`, `MERCH_DEF`, `CATS_DEF`, `LEGAL_DEF`. Database content from `/api/content` (`this.state.cms`) overrides it. Every user-facing string needs EN and FR. After changing built-in content run `npm run data`.
- Checkout, order-complete and admin are plain HTML/JS, not the template system.
- Order totals come only from `public/assets/js/pricing.js` (shared with `functions/`). Orders are marked paid only by `functions/_lib/payments.js` (`settle`, which calls the Flutterwave verify API and then the `mark_order_paid` RPC).
- Secrets (`SUPABASE_SECRET_KEY`, `FLW_SECRET_KEY`, `FLW_WEBHOOK_HASH`) live only in Cloudflare secrets or `.dev.vars`, never in `public/`.
- Database changes go in a new file under `supabase/migrations/`. Keep row level security on every table.
- Never edit the generated runtime and React files in `public/vendor/`.
