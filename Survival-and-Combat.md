# Survival and Combat

## Food

The bot eats when its hunger drops below the threshold set in [[Options]]. It skips food that would harm it (rotten flesh, spider eyes, raw chicken, pufferfish, chorus fruit...).

## Health

Below the health threshold it stops, goes back to the chests and rests until it has healed, then resumes.

## Combat

- Hostile mobs that come within 5 blocks: it pauses, draws its sword (or axe), turns to face them and attacks with proper attack cooldown.
- Ranged mobs (skeletons, strays, pillagers...) that can see it from up to 16 blocks: it charges them.
- Creepers: it backs off when one starts to swell.
- **Neutral mobs** (endermen, zombified piglins...) are never attacked.

Combat can be turned off in [[Options]].

## Never getting lost

Missions are bounded by a maximum radius around the starting point. Past it, the bot stops gathering and comes back. It also gives up and comes home when Baritone cannot find blocks anymore or gets stuck.

## Human-like movement

The camera follows where the bot walks and what it mines, with smoothed rotations and a little jitter; interactions (chests, tables, attacks) turn the head progressively instead of snapping.
