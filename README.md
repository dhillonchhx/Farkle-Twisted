# Farkle-Twisted

A variation of the traditional dice game Farkle with a game theory element. An optimal stopping problem explored through simulation.

My goal is to develop an optimisation algorithm that determines the optimal strategy for playing a modified version of Farkle.

## Objective

Players accumulate points by rolling scoring combinations using six
fair, six-sided dice. The player with the highest banked score at the
end of the game wins.

## Scoring System

| Dice Combination | Example | Points |
|:-----------------|:--------|-------:|
| Single 1 | ⚀ | 100 |
| Single 5 | ⚄ | 50 |
| Three 1s | ⚀ ⚀ ⚀ | 1,000 |
| Three 2s | ⚁ ⚁ ⚁ | 200 |
| Three 3s | ⚂ ⚂ ⚂ | 300 |
| Three 4s | ⚃ ⚃ ⚃ | 400 |
| Three 5s | ⚄ ⚄ ⚄ | 500 |
| Three 6s | ⚅ ⚅ ⚅ | 600 |
| Four of a Kind | ⚃ ⚃ ⚃ ⚃ | 2 × Three of a Kind |
| Five of a Kind | ⚁ ⚁ ⚁ ⚁ ⚁ | 2 × Four of a Kind |
| Six of a Kind | ⚂ ⚂ ⚂ ⚂ ⚂ ⚂ | 2 × Five of a Kind |
| Straight (1–6) | ⚀ ⚁ ⚂ ⚃ ⚄ ⚅ | 1,500 |
| **Jackpot (Six 6s)** | ⚅ ⚅ ⚅ ⚅ ⚅ ⚅ | **10,000** |

## Game Rules

Players roll six dice and temporarily accumulate points in their pot.
After each successful roll, players may either:

- **Bank** — Secure the points in their pot and end their turn.
- **Re-roll** — Roll the remaining dice, risking their pot for additional points.

If all dice are used in scoring combinations, the player may re-roll all six dice, retaining their pot.

Rolling no scoring combinations results in a **Farkle**, ending the turn and losing all points in their pot.

## Twist

When a player banks with unused dice remaining, the next player may:

- Start fresh with six dice and an empty pot.
- Inherit the previous player's pot by successfully scoring combinations with their remaining dice.

The previous player retains their banked points, and inheritance can continue across consecutive turns.

## Scoring Conditions

- At least one scoring combination must be set aside per successful roll.
- Each die may only belong to one scoring combination.
- Combinations must be formed to continue re-rolling.
- Players may choose which scoring combinations to retain.

## Winning

Once a player banks 10,000 points or more in total, every other player
receives one final turn. The player with the highest score wins.
