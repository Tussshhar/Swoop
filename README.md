# Swoop

A campus marketplace where students can list an item, negotiate a price and agree on a pickup. Both students confirm the handover before reviews open.

## Try a trade locally

Use Node.js 24.5 or later and npm. The demo runs on the loopback interface and creates a fresh temporary SQLite database on each start.

```sh
npm ci
npm start
```

1. Open the terminal URL in a regular window and a private window. Select JUIT in both.
2. Sign in as `seller@juitsolan.in` and `buyer@juitsolan.in`. The terminal prints each demo code. No email goes out.
3. As the seller, list a calculator for ₹800 with a private minimum of ₹600.
4. As the buyer, offer ₹700. Switch back to the seller to accept, then arrange pickup and confirm the handover from both accounts.

Use synthetic data only. The terminal displays login codes, so keep the demo local. Stop it with Ctrl+C. Temporary files can remain in the system temp directory.

## How it works

| Component | Responsibility |
| --- | --- |
| [Web client](public/app.js) | Browse and save listings, post wanted requests, exchange messages and track deals |
| [Fastify API](routes.js) | Check sign-in codes, sessions and campus membership before handling requests |
| [Market rules](market.js) | Handle offers, reservations, pickup changes, disputes and appeals |
| [Storage](db.js) | Persist campus records and invitations in SQLite |
| [HTTP server](server.js) | Serve the installable web app, process images with Sharp and apply rate limits |

A seller can accept one offer at a time. If pickup arrangements expire, the item becomes available again. A block during an agreed pickup sends the deal to moderation. A different reviewer handles an appeal.

## Tests

Run `npm test` to exercise authentication, campus isolation, trading, moderation and database recovery with local fixtures. See the [test suite](test/).

This repository contains the web client and Node.js API for an independent student project. It excludes the Android build, hosted deployment configuration and pilot data. The bundled Plus Jakarta Sans font includes its [license](public/LICENSE.txt).
