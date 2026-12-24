# Friends of Orka: a 3D game inside a Shopify store

We built the online store for [Friends of Orka](https://friendsoforka.com), a Turkish sauce brand. Then we built the brand its own game, and put it inside the store.

**Orka Triathlon** is an endless 3D runner through Istanbul. It opens in the browser on phone and desktop, so shoppers have nothing to download.

![Title screen of Orka Triathlon](title.jpg)

- **Client:** Friends of Orka
- **Team:** Sukolabs
- **My part:** game concept, tutorial, map variety and the fairness system
- **Status:** the store is live, the game is playable in a draft version of it
- **Built with:** Three.js, Shopify, Blender, Cloudflare Workers

> The source code is private because it belongs to a client project. This page shows the game and the parts I worked on.

## The products are the power-ups

A brand game should be about the brand, so the sauces on sale in the store are what you collect in the race.

| Sauce | What it does in the game |
|---|---|
| Original | Pulls coins towards you |
| Honey Barbecue | Doubles your score |
| Sriracha | Jumps over obstacles |
| Umami | Forgives one crash |
| 1M Scoville | Burns through obstacles |

## Run, swim, cycle, repeat

The three stages follow each other without a break, and the game gets faster as you go. A leaderboard inside the store ranks every player's best score.

<img src="run.jpg" width="32%" alt="Running along the waterfront"> <img src="swim.jpg" width="32%" alt="Swimming across the Bosphorus"> <img src="bike.jpg" width="32%" alt="Cycling along the coast road">

## What I worked on

**A tutorial you play.** The game stops in front of the first obstacles and waits for the right move. Each player sees it once.

**A map that keeps changing.** Runs pass through different neighbourhoods: an old town street, a bridge, a tunnel and a market square. Each one has its own obstacles, and the road bends and climbs.

**A gate at your own record.** The next time you play, a ribbon marks the furthest point you have reached.

## Making sure every obstacle can be passed

Obstacles are placed at random, so some rows could not be passed comfortably at high speed. The player could lose without making a mistake.

I added a check that runs before each row appears. It works out whether the player has enough time to change lane, jump or slide. If no lane is passable, the row is generated again.

I also wrote a test that measures this over 40 random runs of 12 km, for each of the five obstacle sets.

| | Rows with no comfortable way through |
|---|---|
| Before | 4.2% to 5.7% |
| After | 0% |

## How I work

I build with AI coding agents. I decide how a feature should behave, split it into small tasks, then play the result and measure it.

## Contact

Kaan Kahraman · [LinkedIn](https://www.linkedin.com/in/kaan-kahraman-07669120a) · kaan.hraman13@gmail.com
