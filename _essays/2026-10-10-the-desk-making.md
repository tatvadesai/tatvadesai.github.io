---
layout: essay
title: "the desk"
date: 2026-10-10
last_modified_at: 2026-12-11
permalink: /essays/the-desk-making/
published: true
---

*Designing a live finance game for teams, organisers and a room full of people.*

**10 desks · 4 companies · 16 rounds · 160 live valuations**

Most college valuation competitions end with a slide deck. Teams spend a week building a spreadsheet, present a number, and walk away. Nobody ever has to live with the price they named.

When I was running Finomaniac, the finance club at BITS Pilani, I wanted to build a game where a valuation actually committed you to something. Teams would study a company, name what they thought it was worth, and then trade against a market price made from everyone's numbers. The true value would stay hidden until the company's last round.

I started with a single-browser prototype, ran scripted desks against the rules to see how people might break them, and built the live app for a room of ten teams.

<figure class="project-plate">
  <img src="{{ '/assets/img/essays/the-desk-room-essay.webp' | relative_url }}" alt="a wide view of the classroom during the desk">
  <figcaption>the desk, live at bits pilani.</figcaption>
</figure>

## a rule that stops bluffing

Each round gives every team public company numbers and one private fact. Teams submit a valuation, and the median of those numbers becomes the market price.

The trick is what happens next. Your valuation restricts the trade you can make. If you bid above the market, you can only buy or pass. If you bid below the market, you can only sell or pass. If you land on the market price, you can only pass. Passing is always free.

Without that rule, a team could submit an absurdly low number to drag the market down and then buy at the cheap price. Binding the trade to the bid kills that trick. If you claim a company is worth less than everyone else thinks, the game holds you to it.

Settlement has no shares or cash balances. Every trade is a one-unit bet settled against the company's true value after its final round:

```text
BUY:  true value − entry price − fee
SELL: entry price − true value − fee
PASS: 0
```

Each trade costs ₹5 crore. In round two of Annapurna Dairy, the market price was ₹601 crore and the hidden true value was ₹643 crore. A buy settled at `643 − 601 − 5 = 37` crore, and a sell settled at `601 − 643 − 5 = −47` crore. The fee is small, but it makes thin guesses unprofitable.

I tested the median against the mean and trimmed mean in simulations. One wild bid can yank an average across the room. The median is harder for one or two desks to move, and you can explain it aloud in five seconds. A big enough coalition can still move it, of course, but it handles lone outliers well.

## three screens in one room

A live room has three different jobs happening at once. A team needs its private fact and a box to type one number. The organiser needs to control the clock and see who has submitted. Everyone else needs a shared view of the company and the price.

Putting those on separate screens solved half the clutter right away.

<figure class="project-plate">
  <img src="{{ '/assets/img/essays/the-desk-bid-screen.webp' | relative_url }}" alt="the participant desk screen during a valuation round">
  <figcaption>the team screen puts the information and valuation action in one place.</figcaption>
</figure>

The first version revealed the market price and opened trading the instant the last bid arrived. In a real room, that was too fast; teams were still looking up at the projector while the trade clock was already ticking. Splitting each round into four steps fixed the pacing: submit valuations, lock bids, show the market price on the projector, then open the trade window.

I also took the permanent leaderboard off the projector during rounds. Watching ranks jump around pulls attention away from the company numbers. The organiser could still put standings up between companies. During a round, the projector showed the clock, the public facts, and how many desks had submitted, without naming the teams still working.

The server also had to filter what each screen received. If the projector or a team browser got live profit and loss before the final round, someone could work backwards to the hidden true value. Each screen only received the slice of state its role was allowed to see.

<figure class="project-plate">
  <img src="{{ '/assets/img/essays/the-desk-screen-essay.webp' | relative_url }}" alt="the room screen showing the settled true value for titanplay studios">
  <figcaption>the projector during the final true-value reveal for titanplay studios.</figcaption>
</figure>

<figure class="project-plate">
  <img src="{{ '/assets/img/essays/the-desk-console.webp' | relative_url }}" alt="the organiser console with phase controls and desk status">
  <figcaption>the organiser console showed the controls and the state of each desk.</figcaption>
</figure>

## clues that actually move the number

The first question bank had a quiet flaw. The public estimate sat too close to the true value, and the private clues barely moved it. In the lab, you could ignore your private fact and still do fine.

I rewrote the clues so each one pointed to a real part of the business, like a margin, a debt line, or a contracted asset. All four companies (Annapurna Dairy, Cauvery Diagnostics, Deccan Sun Power, and TitanPlay Studios) were sized to fit the ₹0 to ₹999 crore bid window while staying inside real Indian sector multiples. In Annapurna Dairy, the public numbers (₹400 crore revenue, 9 to 11% EBITDA margin, 16 to 18x multiple, ₹80 crore net debt) implied a ₹600 crore base. A team's private margin fact moved operations toward ₹634 crore before one-time items brought the true value to ₹643 crore. The interface never suggested a valuation or gave you a midpoint button. You had to turn the fact into rupees yourself.

Private facts introduce a fairness problem, though. Pure random draws can hand one desk bearish clues four rounds in a row. Seeded redraws kept each desk's net distortion within ₹25 crore for a company. I also shaped each company's path to overshoot or correct at least once, because a straight line up or down rewards copying momentum over reading the case.

## what broke in rehearsal

I kept the rule engine separate from the interface, with no browser dependencies and 195 automated assertions. Both the offline prototype and the live event app ran the same engine copy. Scripted desks and Monte Carlo runs let me replay rounds and watch how different bidding styles behaved before anyone sat down in the room.

The app went through three versions: an offline browser lab, a Vercel and Supabase deployment, and finally a Node server with local PostgreSQL on the event Mac, exposed to the room through a Cloudflare Tunnel. The hosted version had too much latency during live rounds, so moving the server and database into the room made transitions predictable. One Node process serialized every write so simultaneous bids could not overwrite each other, owned the clock, and pushed lightweight WebSocket invalidations so browsers refetched their own view.

The live rehearsal caught bugs that unit tests missed. Rounds were closing in thirty seconds even when the clock was set to three and a half minutes, and three of four companies ended with zero trades. Fixing the minimum bidding window stopped rounds from racing ahead while teams were still reading.

Timeouts were also too harsh. A missed clock used to replace a quiet team with an automated seat and throw away its later bids. I changed it so the desk kept its seat, carried its own last valuation forward, took an automatic pass if it missed a trade, and resumed normally next round. The organiser could also pause for a break or end the game early while keeping completed standings.

<figure class="project-plate">
  <img src="{{ '/assets/img/essays/the-desk-team-essay.webp' | relative_url }}" alt="teams talking around a desk after the final company reveal">
  <figcaption>teams debriefing after the final company reveal.</figcaption>
</figure>

## what happened in the room

On 25 September, ten desks played four companies over sixteen rounds and submitted 160 live valuations. The log shows 42 passes: 2 at-market, 39 voluntary, and 1 automatic pass when a decision clock ran out. Teams used the option to sit out, even if the log cannot tell us why.

Midway through the event, the Cloudflare Tunnel rotated its connection and desks briefly hit network errors. The room recovered on its own without losing a bid. Sessions stayed valid in local PostgreSQL so a dropped socket never signed anyone out, 12-second fetch timeouts kept stalled requests from freezing screens, and WebSockets reconnected with exponential backoff to pull the latest state as soon as the tunnel came back.
