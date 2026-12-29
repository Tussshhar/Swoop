# Swoop

A campus marketplace for students to buy and sell second-hand items, negotiate prices and arrange a pickup.

**[Visit Swoop](https://swoop-juit.swoop-pilot.workers.dev/) · Invite-only beta**  
The landing page is public. Access to the marketplace requires an invitation.

## How a trade works

A student lists a calculator for ₹800. Another student offers ₹700. Once the seller accepts, Swoop reserves the calculator and closes competing offers. The two students agree on a pickup time. The item is marked as sold only after both confirm the handover.

## Engineering decisions

| Problem | Approach |
| --- | --- |
| Two buyers want the same item | Reserve the item and close competing offers in a single database transaction. |
| A pickup falls through | Expire unconfirmed reservations so an item can become available again. |
| Only one person confirms a handover | Keep the trade open for review instead of recording a completed sale. |
| A student appeals a decision | Assign the appeal to a different reviewer. |

## Implementation

The web application uses JavaScript, Node.js, Fastify and SQLite. Automated tests cover reservation expiry, campus separation, dispute handling and restoring a pending pickup from a database backup.

## Repository scope

This repository is a public overview of an independent student project. Application source code, deployment configuration and participant data are excluded.
