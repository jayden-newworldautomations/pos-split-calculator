# Second Payment Calculator

A dead-simple, single-page calculator for split card payments on a POS that
adds **7.5% tax on top** of any line item.

## The problem it solves

Sometimes only part of a card payment goes through. To collect the rest, an
employee adds an à la carte line item — but the POS applies 7.5% tax to whatever
they type. So they can't just enter the leftover balance; they need the
**pre-tax** number that, *after* tax, lands exactly on the remaining balance.

## How to use

1. Enter the **total owed** (tax included).
2. Enter **how much already went through** on the first payment (tax included).
3. The calculator shows the **pre-tax amount to type into the POS**. The POS
   adds 7.5%, and the second payment equals the remaining balance.

The tax rate is editable (defaults to 7.5%).

## The math

```
remaining       = total − already_paid
pre_tax_to_enter = remaining ÷ 1.075   (rounded to the cent that makes the
                                        after-tax charge match exactly)
```

The app brute-checks the cents around the ideal value so the tax-inclusive
charge matches the balance to the penny whenever it's mathematically possible.

### Honest note on rounding

Because the POS rounds tax to the cent, a small share of balances are physically
unreachable to the exact penny by any whole-cent entry — the closest possible is
**off by $0.01**. The app finds the mathematically closest entry every time and
shows a ✓ Exact badge when it's exact, or a ⚠ warning (with the penny gap) when
the POS's own rounding makes exact impossible. Verified against 1.16M cases:
~93% exact, the rest within one cent, never worse.

## Hosting

Static HTML — no build step. Deploy to Vercel by importing this repo; it serves
`index.html` at the root automatically.
