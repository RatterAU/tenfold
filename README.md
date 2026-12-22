# Tenfold

A live strike ladder that shows every SPX strike in SPY terms, for people trading 0DTE options.

**[Open it in your browser](https://ratterau.github.io/tenfold/)**. There is nothing to install or sign up for.

<img src="docs/demo.webp" width="720" alt="Screen recording of Tenfold. The spot line moves up the strike ladder past SPX 7,320. The 7,325 row is opened and a premium of 8.20 typed in, giving 0.82 at the exact SPY equivalent and an estimate for the listed 729 strike, first as a call and then as a put.">

## Why not just divide by ten?

Because SPY isn't a tenth of SPX. Fund fees and dividend timing push it a little off, and the gap moves around. At the close on 22 December 2026, SPX was 7,318.07 and SPY was 728.70, a ratio of 10.0426.

<img src="docs/strikes.png" width="820" alt="Two rulers, SPX above and SPY below, lined up at the real ratio. SPX 7,320 divided by 10.0426 is 728.89, next to the SPY 729 strike. Divided by ten it lands on 732, which is really SPX 7,351.">

Four hundredths sounds like nothing, but at this index level it's three SPY strikes. That's a different trade when the option expires this afternoon.

## Reading the ladder

SPX strikes run down the middle. The nearest listed SPY strike is on the left and the exact equivalent is on the right. Rows above spot are green, rows below are red, and the blue line shows where spot sits between two strikes.

SPX strikes are 5 points apart, which is about half a SPY strike, so two of them often round to the same one. The blue dot marks the closer match and the other is dimmed.

Each quote shows how long ago the exchange printed it. It turns amber after 30 seconds, so you can tell when a price has gone stale.

## Converting a premium

Tap a strike, enter the SPX premium, and pick call or put.

<img src="docs/pricing.png" width="720" alt="The SPX 7,325 row opened with a premium of 8.20 as a call: 0.82 at SPY 729.39, 0.97 at the listed SPY 729, a strike gap of minus 0.39 and an implied volatility of 21.0 percent.">

You get two prices:

- **The exact equivalent**, here $0.82 at 729.39. It's the premium divided by the ratio. You can't trade it, because no 729.39 strike is listed.
- **The listed strike**, here $0.97 at 729. This one is an estimate. Tenfold works out the volatility your premium implies with Black-Scholes, then uses it to adjust for the 0.39 difference in strike.

An option's price can't change by more than the strike does, which puts a hard limit on the second number. The panel shows that range too, and falls back to it when the volatility can't be solved, such as after the close.

## When the market is closed

SPX options trade overnight. SPY options and the index itself don't, so an SPX premium from 9pm is being compared with a SPY price from hours earlier. Tenfold shows a warning when that's the case.

If you can see the same strike quoted on both, work out the ratio yourself and type it into the Ratio tile. Everything on the page follows it until you click **auto**.

<img src="docs/phone.png" width="560" alt="Tenfold on a phone in light mode, and in dark mode with a strike open.">

## What it doesn't do

- **Option quotes.** I haven't found a free feed that's fast enough to be useful for 0DTE, so there are no bid and ask columns.
- **Full-day market holidays.** Weekends and the usual 1pm early closes are handled.
- **Tell you the trades are the same.** SPX options are cash-settled and can only be exercised at expiry. SPY options settle in shares and can be assigned early. US tax treatment differs as well.

## Running your own copy

It's one HTML file with no dependencies and no build step.

```sh
git clone https://github.com/RatterAU/tenfold.git
open tenfold/index.html
```

Quotes come from CNBC's public quote service every 3 seconds, slowing to every 30 if it stops answering. The service is unofficial and could change without notice. To use another source, replace `quotes()`, the only function that touches the network.

To test the maths, run `tenfoldCheck()` in the browser console. It returns `ok` or a list of what failed.

---

The recording and screenshots are the real page, playing back made-up ticks around the 22 December close.

I built this for myself. It isn't financial advice and the quotes can be wrong, so check the strike on your broker before you send an order. [MIT licensed](LICENSE).
