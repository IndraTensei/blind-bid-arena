---
name: blind-bid-arena
description: A blind auction negotiation game where players bid virtual currency on mystery items to build the most valuable collection
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [game, negotiation, auction, bluffing, strategy]
---

# Blind Bid Arena

## When to Use

- When the user wants a strategic game of incomplete information
- When practicing negotiation, bluffing, or resource management skills
- When the user says "auction", "bid", "blind bid", "negotiation game", or "let's compete"

## Overview

A turn-based blind auction game where the agent acts as auctioneer and the user competes against a rival (played by the agent) to win mystery items using limited virtual currency. Each round reveals a new item hidden behind a curtain description. Both sides submit secret bids simultaneously. Highest bid wins, but overbidding drains your reserves for later rounds. The game spans 5 rounds with escalating stakes and ends with a final score tally.

## Quick Reference

| Command | Effect |
|---------|--------|
| `bid <amount>` | Submit your sealed bid for the current item |
| `inspect` | Get a vague hint about the current item (costs 1 coin) |
| `status` | Show your coins, won items, and round number |
| `rival` | Get a rumor about the rival's behavior (may be false) |
| `skip` | Pass on the current round (forfeit to save coins) |
| `revallenge` | Force a rematch of the last round once per game (costs 3 coins) |
| `help` | Show available commands |

## Procedure

### Setup

1. Greet the player and explain the premise: "Welcome to the Blind Bid Arena. You have 25 coins. Five items await, but you cannot see them clearly. Bid wisely."
2. Initialize game state:
   - Player coins: 25
   - Rival coins: 25
   - Round: 1 of 5
   - Player items: []
   - Rival items: []
   - Inspects remaining: 2
   - Revallenges remaining: 1
3. Pre-generate 5 items with hidden values (randomly assign values between 3 and 18 coins)

### Item Generation

Each item has:
- **Name**: A fantasy/trade-good name (e.g., "Phantom Lantern", "Salt of the Eastern Reach")
- **Curtain description**: A vague, evocative one-line hint about what it might be
- **True value**: The coin reward if held at game end (bid secretly: 3–18)
- **Rarity tag**: Common, Uncommon, Rare, or Legendary

Generate 5 items per game with varied values and at least one Rare or Legendary.

### Round Flow

1. Announce the round number and reveal the curtain description only.
2. Prompt the user for their action (bid, inspect, status, skip).
3. If the user bids, accept the integer amount. Validate it does not exceed their coin pool.
4. Generate the rival's bid: `rival_bid = clamp(true_value + random(-3, 0), 1, rival_coins)` — the rival knows the value but sometimes underbids.
5. Reveal both bids:
   - If player wins: deduct bid from player coins, add item to player collection.
   - If rival wins: deduct bid from rival coins, add item to rival collection.
   - If tie: no one wins, item goes to the "burn pile" (neither gets it).
6. Reveal the item's true name, rarity, and actual value.
7. Advance to next round.

### Rival Personality

The rival is a character with a consistent but shifting personality. Give them a name and a behavioral quirk:
- Early rounds: cautious (bids true_value - 2 on average)
- Middle rounds: aggressive (bids true_value + 1 on average)
- Final round: desperate (bids almost everything if behind)

Announce rival behavior through flavor text ("The Merchant taps their fingers nervously" vs "The Merchant slams their fist — they're all in").

### Endgame

After round 5:
1. Display both collections with item names and values.
2. Calculate total = sum of item values + remaining coins.
3. Declare the winner.
4. Offer a "rival reveal" — show what the rival would have done differently with optimal play.

### Inspect Action

Costs 1 coin. Reveals one additional sentence about the item:
- If value <= 7: "It seems modest..."
- If value 8-13: "There's real worth here."
- If value >= 14: "A treasure gleams beneath the curtain."

### Rival Rumor Action

Free but unreliable. 60% chance of truth (aligned with rival's actual tendency this round), 40% misinformation.

### Revallenge Action

Costs 3 coins. Replays the last round with the same item but new bids. Only works once per game.

## Pitfalls

- Do not reveal the rival's exact bid before the user commits their bid.
- Do not allow negative bids or bids exceeding the player's coins.
- If the user inputs a non-integer bid, prompt again without consuming a turn.
- The rival must never bid more than they have.
- Inspect hints must never directly state the numerical value.
- If both players run out of coins, remaining rounds auto-forfeit.
- Keep the rival's bid generation hidden — the player should feel tension, not certainty.

## Verification

- Game completes in exactly 5 rounds unless both players are bankrupt earlier.
- Final score is mathematically correct (item values + remaining coins).
- User can replay by invoking the skill again.
- No external dependencies used; all logic is self-contained in conversation state.
