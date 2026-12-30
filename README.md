# fruit-merge-cms

Remote config for Pop Market: Fruit Merge. The game reads it at start.

| Key | Meaning |
|---|---|
| `version` | Version of the content. Raise it by 1 after each change |
| `daily_rewards` | Coins for check-in day 1 to 7, then it starts again |
| `powerups.start_amount` | Free helpers of each kind for a new player |
| `powerups.prices` | Price in coins, used by the shop and the refill popup |
| `orders.coin_step` | Coins per peach on an order; each bigger fruit is worth this much more |
| `orders.watermelon_coins` | Coins for a watermelon order |
| `ads.rounds_per_interstitial` | Finished rounds between full-screen ads |

## Flow

1. The game opens and fetches `config.json` during the loading screen (8 second limit).
2. Got it and the JSON is valid: use it and save a copy on the phone.
3. Offline, error, or broken JSON: use the saved copy.
4. No saved copy yet: use the values built into the app.

## Changing values

1. Edit `config.json` and raise `version` by 1.
2. Check it: `python3 -m json.tool config.json`
3. Commit and push. Players get it the next time they open the game (GitHub may
   take about 5 minutes).

`daily_rewards` must have exactly 7 numbers. Do not rename keys. New keys are
ignored until an app update reads them.
