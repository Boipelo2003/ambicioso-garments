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

## Prices and announcements (admin)
- **Products tab > Prices**: change what each tee costs. The shop picks it up straight away, and re-checks the price again when someone places an order.
  Every change is logged with its time, so older orders are not wrongly flagged "Check" after a price change.
- **Announcements tab**: write a special or notice, and it shows as a green banner at the top of the shop. Switch it off or delete it when it is over.
- Both need the updated `firestore.rules` published (step 2 above).

## Still in code
Starting prices (`P` in `index.html`, `DEFAULT_PRICES` in `admin.html`), shipping fees (`fee()`, `FEES`, and the shipping fee in `firestore.rules`) and the built-in code (`DISC`, `BUILTIN`).
A brand-new product has to be added to `P` in `index.html` and to `PRODUCTS` / `DEFAULT_PRICES` in `admin.html`; after that its price is editable in the admin.

## Deploy with GitHub Pages
Repo > Settings > Pages > Deploy from a branch > `main` / root.
