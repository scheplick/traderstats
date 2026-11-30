# TraderStats

[Open TraderStats](https://traderstats.scheplick.com/) to compare academic trading studies and calculate the expected dollar outcome of a trade after round-trip costs.

The dashboard is a standalone HTML page. The study cards name the market, sample and period, and link to the papers. The calculator runs locally. A win rate of 50%, a $150 average win, a $100 average loss and $5 in costs yields $20 per trade.

Vercel publishes `index.html` from this repository. The WordPress copy uses `index.php` to redirect old `/traderstats/` bookmarks. Keep that entry point when changing the dashboard.
