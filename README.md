# QuickCheck — public web pages

Two static pages a prospective member or workshop guest reaches by scanning a
QR code. They are **not** part of the iOS app and they need no server.

| Page | Reached from | What it does |
|---|---|---|
| `index.html` | a club's **join** QR | collects name, email, major, class year → `interest_submissions` |
| `checkin.html` | an event's **guest check-in** QR | collects name + contact → `guest_self_checkin` RPC |

## Why these aren't Supabase Edge Functions

They were, and it didn't work. Supabase rewrites any `text/html` response to
`text/plain` on the default `*.supabase.co` domain — an anti-phishing measure —
and sends `X-Content-Type-Options: nosniff`, so the browser shows the page
source instead of rendering it. Serving HTML from Edge Functions requires a
custom domain, which requires the Pro plan. The functions still exist in the
app repo as the source these were generated from.

## About the key in these files

The only credential here is the Supabase **publishable** key. It is public by
design, guarded by row-level security, and already ships inside the iOS app.
The `service_role` key is not here and must never be.

## Moving off GitHub Pages later

These are plain static files with no build step. Point Cloudflare Pages, Vercel
or Netlify at this repo and update the two QR URLs in the app
(`src/app/(app)/club/[id].tsx` and `src/app/(app)/event/[id].tsx`).
