# Ambicioso Garments

Single-page storefront (heavyweight tees, South Africa) plus an admin dashboard.

| File | What it is |
|---|---|
| `index.html` | The whole shop (HTML, CSS, JS, product photos embedded) |
| `admin.html` | Order dashboard. Not linked from the shop. Open it directly. |
| `site-config.js` | Company details and bank details. **Fill in the TODOs.** |
| `firebase-config.js` | Firebase web config (public by design) |
| `firestore.rules` | Security rules. **Must be deployed.** |

## Payments
Checkout currently takes orders and asks the customer to pay by EFT. Real card payments (Paystack) need a small server and are not set up.
The shop never claims payment was received. Mark orders **Paid** in the admin once the money reflects, and ship only after that.

## Go-live checklist
1. Fill in `site-config.js` (registration number, address, bank details).
2. Deploy the rules: Firebase console > Firestore > Rules > paste `firestore.rules` > Publish
   (or `firebase deploy --only firestore:rules`).
3. Firebase console > Authentication > create your admin user with email/password, and turn off any sign-up option you don't need.
4. Firestore: create a document `admins/<your user UID>` (any field, e.g. `ok: true`). Without it the admin refuses you.
5. Google Cloud console > APIs & Services > Credentials > restrict the browser API key to your site's domain (HTTP referrers).
6. Place a test order on the live site and confirm it appears in `admin.html`.

## Keeping prices in step
Prices, shipping fees and the built-in code live in `index.html` (`P`, `fee()`, `DISC`), in `admin.html` (`PRICES`, `FEES`, `BUILTIN`)
and in `firestore.rules` (shipping fee). Change them in all places. The admin flags orders whose totals don't match its catalogue.

## Deploy with GitHub Pages
Repo > Settings > Pages > Deploy from a branch > `main` / root.
