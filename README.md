# Super Greedy Website

Marketing site for [Super Greedy](https://supergreedy.com), an automated TopStepX futures trading bot.

## Pages

| Path | Purpose |
|------|---------|
| `/` | Main product overview |
| `/orb/` | Opening Range Breakout strategy |
| `/topstepx-trading-bot/` | TopStepX API setup guide |
| `/styleguide/` | Internal design system (noindex) |

Static HTML/CSS/JS. Live at https://supergreedy.com.

## Local preview

From the repo root:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Then open http://127.0.0.1:8765/
