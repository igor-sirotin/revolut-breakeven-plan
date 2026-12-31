# When a Revolut plan begins to pay

A single-page calculator that answers one question: **at what savings balance does
each Revolut plan's higher interest rate finally cover its subscription fee?**

No build step, no dependencies, no tracking, no third-party requests. Static files only.

Live at **https://revolut-breakeven.igorsirotin.dev/**.

![The balance from which each plan leads, on annual billing](docs/screenshot.png)

## The idea

A paid plan pays a better rate on Savings, but costs a fixed fee. Over one year,
what you actually keep is:

```
net = balance × AER − yearly fee
```

Two plans break even where those lines cross:

```
balance = (feeB − feeA) / (aerB − aerA)
```

Ultra pays its top rate only up to £200,000 and a lower one above that, so its
line bends there. Walking upward from the free plan gives a **ladder** — the
balance at which each plan in turn takes the lead. Below the first rung, no paid plan
recovers its fee on interest alone.

With the published UK figures and monthly billing, that ladder is roughly:

| Balance | Best plan on interest alone |
| --- | --- |
| below ~£30,000 | Standard |
| ~£30,000 – £40,000 | Premium |
| above £40,000 | Metal |

Ultra never leads on monthly billing: it is still behind Metal at £200,000, and
above that it pays the same rate as Metal, so it never catches up. Annual billing
is cheaper, so every rung moves down and Ultra leads from ~£172,000. Toggle it on
the page.

Plus never appears: it pays the same AER as Standard, so on savings it is pure cost.

## Caveats

This models **interest only**. It deliberately ignores travel insurance, airport
lounges, FX allowances, partner subscriptions and everything else a plan bundles —
those are worth real money to some people and nothing to others, and there is no
honest way to put a single number on them. If you use the perks, your personal
break-even is lower than what this page shows.

Interest is also shown gross. The UK Personal Savings Allowance is used up at
roughly £32,000 of savings at these rates, after which tax reduces the gap between
plans and pushes the thresholds up.

Rates and prices change. Check them before acting on anything here.

**This is not financial advice, and it is not affiliated with, endorsed by, or
connected to Revolut Ltd.**

## Running it

It is plain static HTML — open `index.html`, or serve the folder:

```sh
python3 -m http.server 8000
```

## Updating the numbers

Everything that goes stale lives in [`rates.js`](rates.js): each plan's AER and its
monthly and annual price, any balance cap with the rate paid above it, plus a
`checked` date shown in the footnotes. Edit that
file and the whole ladder recalculates — no other file needs touching.

## Publishing

GitHub Pages from `main`, repository root (**Settings → Pages → Deploy from a branch →
`main` / `root`**), on the custom domain in [`CNAME`](CNAME). Merging to `main` publishes.
The DNS record (`revolut-breakeven` CNAME to `igor-sirotin.github.io`, DNS only) lives on
Cloudflare and is listed in the igorsirotin.dev repo's `infra/README.md`.

## Layout

```
index.html   markup and the fixed footnotes
privacy/     privacy policy; update it and its date when the page stores or sends something new
rates.js     plan data — the file to edit when rates change
app.js       break-even maths and rendering
styles.css   styling for this page
tokens.css   design tokens, copied verbatim from the Igor Sirotin Design System
base.css     shared base: self-hosted fonts, dark mode, buttons, labels
fonts/       Instrument Serif, Geist, Geist Mono (latin, woff2; SIL OFL 1.1)
logo.svg     logo and favicon
docs/        screenshot for this README
```

## Design

Follows the Igor Sirotin Design System, like [igorsirotin.dev](https://igorsirotin.dev):
grayscale only, hairlines, Instrument Serif for figures and titles, Geist for text,
Geist Mono for labels, dark mode from the OS. Re-copy `tokens.css` from the design
system when it changes rather than editing it here.

## License

[MIT](LICENSE)
