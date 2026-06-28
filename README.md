# Blind Bid Arena

> A blind auction negotiation game — outwit a rival bidder with limited information and tighter margins.

## What It Is

Blind Bid Arena is a turn-based strategy game where you compete in a sealed-bid auction against a rival trader. Five mystery items come up for bids. You can't see their true value — only a curtain description and your gut instinct. Bid too low and you lose the item. Bid too high and you drain your war chest for later rounds. After five rounds, the richest collection wins.

## How to Use

> Load the skill, then start bidding. Commands are simple:

| Command | Description |
|---------|-------------|
| `bid <number>` | Place your sealed bid |
| `inspect` | Peek behind the curtain (costs 1 coin, limited) |
| `status` | Check your coins and collection |
| `skip` | Forfeit this round to save funds |
| `rival` | Get a tip about the rival's mood (unreliable) |
| `help` | Show all commands |

## Rules

- **Starting coins**: 25 each (you and the rival)
- **Rounds**: 5 items, auctioned one at a time
- **Highest bid wins**, loser keeps unspent coins
- **Tie = burn**: neither party gets the item
- **Final score**: sum of item values + remaining coins
- Inspect hints, rival rumors, and revchallenges are available (see SKILL.md)

## Example Session

```
Round 1 of 5
Behind the curtain: "It hums faintly, as if remembering flight."
> bid 8
The rival bids 6. You win the Phantom Lantern! (Value: 11 coins)
```

## Part of Agent Skill Collections

[← Back to the catalog](https://github.com/IndraTensei/agent-skill-collections)
