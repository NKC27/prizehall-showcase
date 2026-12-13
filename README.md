# PrizeHall

A UK prize competition platform I designed and built: cars, cash, watches, tech and holidays,
with instant wins, random ticket allocation, live draws, player accounts, player-set spending
limits, and an operator admin panel with analytics.

**[Live demo](https://prizehall.onrender.com)** · sign in with `demo@prizehall.co.uk` / `Password123`

> The demo runs on a free server that sleeps when nobody is using it, so the first load can take
> 30 to 60 seconds. It resets its demo data on every restart, and no real payments are taken.

**The source code for this project is private.** This repo is a showcase only: screenshots and a
write-up of how it works. If you're reviewing my application and would like to see the code,
get in touch and I'll give you read access.

---

## Screenshots

| | |
|---|---|
| ![Homepage](screenshots/home.png) **Homepage** with the featured draw, live countdown and sell-through | ![Competitions](screenshots/competitions.png) **Competitions** filtered by category, instant wins or past draws |
| ![Competition page](screenshots/competition-detail.png) **Competition page** with the instant-win board, skill question and ticket picker | ![Live draw](screenshots/live-draw.png) **Live draw** that lands on the real winning ticket |
| ![My tickets](screenshots/account-tickets.png) **My tickets**, with winning tickets sorted first | ![Admin analytics](screenshots/admin-analytics.png) **Admin analytics**: revenue, signups and top competitions |

### Safer play: spending limits

| | |
|---|---|
| ![Spending limits](screenshots/spending-limits.png) **Spending limits** with a raised limit waiting out its 24 hours | ![Checkout blocked](screenshots/checkout-limit-blocked.png) **Checkout** refusing an order that would go over the daily limit |

<p align="center"><img src="screenshots/spending-limits-mobile.png" alt="Spending limits on a phone" width="320"></p>

<details>
<summary>More screenshots</summary>

![Account overview](screenshots/account.png)
![Admin marketing](screenshots/admin-marketing.png)

</details>

---

## What it does

**For players**
- Browse competitions by category, see the odds and ticket counts, and answer a skill question
  before entering. The skill question is what makes it a legal prize competition in the UK rather
  than an unlicensed lottery.
- Pick tickets, apply a discount code, check out, and reveal any instant wins straight away.
- Free postal entry route on every competition.
- Account pages for tickets, instant wins, orders and details.
- **Spending limits** for any 24 hours, 7 days and 30 days. Lowering a limit works straight away.
  Raising or removing one waits 24 hours and can be cancelled in that time.

**For the operator**
- Dashboard with revenue, orders and sell-through, plus a working draw that picks a winner from
  every ticket sold, paid and postal alike.
- Create competitions, including generating an instant-win prize pot.
- Analytics charts and a social post composer.

## How it's built

- **Next.js 15** (App Router, server components and server actions), **React 19**, **TypeScript**
  (strict), **Tailwind CSS v4**, **SQLite**.
- **Checkout runs in one database transaction.** It re-checks that each competition is still open,
  enforces the per-person ticket cap and the player's spending limits, allocates random unused
  ticket numbers, checks them against the hidden instant-win table, and closes a competition when
  it sells out. If any step fails, nothing is saved and nothing is charged.
- **Spending limits are enforced on the server, inside that same transaction,** not in the browser.
  They can't be skipped by editing the page or beaten by checking out in two tabs at once.
- **Instant-win numbers are set before a competition opens,** and wins are recorded at checkout,
  so a result never depends on the player finishing the on-screen reveal.
- **Tests:** Vitest, written test-first. The limit rules are plain TypeScript with no database, and
  the checkout check is tested against a throwaway in-memory database.

You can see the same spending-limit rules, built test-first in Vue 3, in my public repo
**[vue-deposit-limits](https://github.com/NKC27/vue-deposit-limits)**
([live demo](https://vue-deposit-limits.vercel.app)).

---

© 2026 Nicholas Clarke. All rights reserved. See [LICENSE](LICENSE).
