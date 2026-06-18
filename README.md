# IT Asset Inventory — Local Backend

A real backend for your IT inventory tool: search by name or serial/SKU, scan
barcodes, track stock status, and edit price/quantity — all backed by a SQLite
database instead of mock data.

## What's inside

```
it-inventory-backend/
├── server.js           ← the API + static file server (just Node, no installs needed)
├── db/
│   └── database.js     ← schema + one-time seed data
├── public/
│   └── index.html       ← the frontend you already saw, now talking to the API
└── inventory.db          (created automatically on first run — your real data lives here)
```

## Running it

You need Node.js 22 or newer (it uses Node's built-in SQLite support, so there
is nothing to `npm install`).

```bash
cd it-inventory-backend
node server.js
```

You'll see:

```
IT Inventory API running at http://0.0.0.0:3001
Local:   http://localhost:3001
```

Open `http://localhost:3001` in your browser — that's the same interface you
saw before, except every search, scan, price edit, and quantity edit now
reads from and writes to `inventory.db`, a real file sitting next to
`server.js`. Stop and restart the server and your data is still there.

To use a different port: `PORT=4000 node server.js`.

## Adjusting items

- **Add an asset** — click the `+` button top-right. Fill in name, serial,
  SKU, category, starting quantity and price. For software with no fixed
  stock count, check "Unlimited stock" instead of typing a quantity — see
  below.
- **Edit a price** — click the pencil icon next to any price in the table,
  type the new number, press Enter. Every price change is also logged to a
  `price_history` table automatically, so you have an audit trail of how
  prices moved over time even though the UI only shows the current value.
- **Edit quantity** — same pencil pattern next to the quantity column, for
  any item that isn't marked unlimited. Stock status (in stock / low stock /
  out of stock) recalculates automatically — anything at 0 is "out," 1–5 is
  "low," above that is "in stock." Change the threshold in `server.js` by
  editing the `5` inside the `statusOf()` function if you want a different
  cutoff.
- **Remove an asset** — the trash icon on the right of each row, with a
  confirmation prompt first.
- **Scan** — the scanner panel simulates reading a barcode by picking one of
  your real serials and looking it up through `/api/scan/:code`. When you're
  ready to use an actual camera or handheld scanner, that's the one place in
  the frontend to swap: whatever code the real scanner reads, call
  `GET /api/scan/<code>` with it, same as the simulation does.

## Unlimited stock (software / licenses)

Hardware always has a finite count, but software and subscriptions usually
don't — there's nothing to run out of. Any asset can be marked
`is_unlimited`, which:
- Shows an "∞" instead of an editable quantity in the table
- Always reports status `unlimited` (never low/out, and excluded from the
  "in stock" count)
- Is excluded from the total inventory value calculation in the stats panel,
  since multiplying a placeholder quantity by price would be meaningless
- Has its own filter chip in the UI ("Unlimited")

## Dealer price vs. SRP

Each asset can store two prices:
- `price` — the sell price shown throughout the UI (your SRP)
- `cost` — the dealer/wholesale price, shown as a small subtitle under the
  sell price in the table when present. Optional — leave it blank for items
  where you don't track a separate cost.

## What's seeded right now

The starter database includes a small hardware sample (servers, laptops,
networking, storage) plus a real example pulled from your Adobe price sheet:
Acrobat (Studio/Pro/Standard) and Creative Cloud (Pro Plus/Pro/Illustrator/
Lightroom/Photoshop/Premiere Pro/Express), each as separate New and Renewal
line items, all marked unlimited with both SRP and dealer price stored.

One correction was made versus the original sheet: two rows in the Creative
Cloud "Renew" table (Premiere Pro and Adobe Express) had their description
still saying "Subscription New" instead of "Subscription Renewal" — almost
certainly a copy-paste leftover in the source spreadsheet. The seed data
corrects the label to "Renewal" for those two so they don't look identical
to their New counterparts in search results.

Send me more of your real catalog whenever you're ready — spreadsheet, pasted
text, or another screenshot like this one — and I'll fold it into the seed
data or build a one-time import script, whichever is easier for the volume
you're adding.

## Letting your team reach it from other devices

Right now the server only listens on your computer. To get your team in:

**Same building / same WiFi** — find your computer's local IP address
(`ipconfig` on Windows, `ifconfig` or `ip addr` on Mac/Linux — look for
something like `192.168.1.42`), then have teammates visit
`http://192.168.1.42:3001` from their phone or laptop, as long as they're on
the same network. No extra setup needed.

**Different locations** — your computer needs to be reachable over the
public internet, which means one of:
- A tunnel tool like `ngrok` or Cloudflare Tunnel, which gives you a public
  URL that forwards to your local server. Fastest to set up, free tier
  available, but the URL changes each time you restart the tunnel unless you
  pay for a fixed one.
- Port forwarding on your router, pointing an external port at your
  computer's local IP and port 3001. Free, but exposes your home network and
  requires your computer to stay on.
- Moving the backend to a small always-on host (a $5–6/month VPS, or a
  platform like Render/Railway/Fly.io) so it's not tied to your computer
  being on at all. This is the option I'd actually recommend once more than
  one or two people depend on this daily — happy to help set that up
  whenever you're ready.

For now, local + same-WiFi is the quickest way to get your team using it
today.

## API reference

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/assets?q=&mode=name|serial&filter=all|hardware|software|low|out` | list/search |
| GET | `/api/assets/:id` | get one asset |
| GET | `/api/scan/:code` | exact-match lookup by serial or SKU |
| GET | `/api/stats` | dashboard counts + total inventory value |
| POST | `/api/assets` | create an asset |
| PATCH | `/api/assets/:id` | update any field (partial) |
| DELETE | `/api/assets/:id` | remove an asset |
| GET | `/api/assets/:id/price-history` | price change log for one asset |

## Seeding your real products

`db/database.js` seeds 6 sample assets the very first time it runs (only if
`inventory.db` doesn't exist yet — it will never overwrite real data). Once
you're ready to load your actual product list — the ones you described
pulling from 2beshop's catalog as a starting point — send me that list
(spreadsheet or pasted text) and I'll turn it into proper seed data or a
one-time import script so you don't have to type each one in through the
Add Asset form.

## Swapping to PostgreSQL or `better-sqlite3` later

The SQL used here is plain, standard SQL — if you ever outgrow SQLite or
want to deploy to a host that prefers Postgres, the queries in `server.js`
and `db/database.js` will need minimal changes (mostly placeholder syntax:
`?` stays the same in `better-sqlite3`, becomes `$1, $2...` in `pg`).
