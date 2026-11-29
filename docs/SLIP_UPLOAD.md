# Slip photo upload (v22.8.10)

VenneySports can read a bet-slip screenshot on your phone and pre-fill the Add Bet form. The image is not uploaded or stored.

## Settled payouts (v22.8.10)

Some sportsbooks, including FanDuel, show a settled winning slip as **WON ON &lt;book&gt;** (or **WON $X** / **Paid $X**) instead of a **TOTAL PAYOUT** label. Starting in v22.8.10 the parser treats that amount as the total return, marks the bet a win, and records profit as payout minus stake.

A smaller number elsewhere on the slip (or leftover odds) does not override a labeled payout. The amounts can sit on the same line as the labels, above the labels, or on separate lines in either order.

This release does not change Firebase config or Firestore rules, and it does not call The Odds API.
