# Using Swoop

[Back to the project](README.md) · [Open the website](https://swoop-juit.swoop-pilot.workers.dev/)

## Campus access

Students aged 18 or older at JUIT, Waknaghat can join directly with a verified **@juitsolan.in** address. Choose your JUIT account in Google sign-in or enter your college email and request a six-digit code. The same account works on the web and Android.

Access for external testers still requires an individual invitation. Swoop is an independent student project. College endorsement is not implied.

The film and screenshots use demonstration accounts so anyone can explore the experience without signing in.

### Android

The [signed Android download](https://swoop-juit.swoop-pilot.workers.dev/Swoop-Android-Pilot.apk) is for ARM64 devices. The website distributes the APK directly. Check the [release manifest](https://swoop-juit.swoop-pilot.workers.dev/android-release.json) for the version and SHA-256 digest. In the app, open **Profile → Check for updates**.

## Walkthrough

The [film](media/swoop.mp4) uses music and on-screen text. There is no spoken dialogue. The screen captures show the responsive web interface.

| Time | What happens |
| --- | --- |
| 00–04 s | The seller previews a keyboard listing with a cover photo, condition, ₹1,000 asking price and three-day duration. |
| 04–08 s | The buyer offers ₹800. The seller counters at ₹900 and the buyer accepts. |
| 08–12 s | Both students agree to meet at the library entrance at 1 pm. |
| 12–16 s | The buyer and seller confirm the handover separately. The completed deal shows the agreed ₹900 price and a review option. |
| 16–20 s | A student asks for a reading lamp with a ₹350 budget. Other students can reply through Wanted. |
| 20–24 s | Swoop closes with its web and Android platforms. |

Students inspect the item and pay each other in person. Swoop records the handover. It does not process payments or hold money in escrow.

## Architecture

~~~mermaid
flowchart TD
  W[Responsive web client] --> API[Cloudflare Worker]
  A[Flutter Android app] --> API
  API --> M[Durable Object with SQLite storage]
  M --> E[Email code delivery]
  M --> P[Firebase Cloud Messaging]
  P --> A
~~~

Both clients use the same server-side marketplace rules. The hosted pilot uses a single Durable Object and stores campus data separately by campus ID. A local Node.js and Fastify server runs the same market logic against SQLite for development and testing.

The server checks membership before returning campus data. Access can be configured per college for invitations, college email registration or closed registration. A reservation protects a single listing while the students agree on a handover. An arrival notification is separate from confirmation of the exchange.

## Testing and scope

Automated checks cover campus separation, invitation checks, reservation expiry, competing offers, dispute handling and recovery of a pending pickup from backup. Flutter widget tests cover sign-in and small-screen interactions. A cross-client test pairs a Flutter seller with a Chromium buyer.

This public repository presents the product and its engineering decisions. Application source, credentials, deployment settings and participant records stay private. The examples use a staged transaction and do not represent live sales.
