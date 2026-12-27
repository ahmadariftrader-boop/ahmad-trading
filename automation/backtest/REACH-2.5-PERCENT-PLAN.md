# 2.5% Monthly Tak Pohanchne Ka Plan — Research

Date: 2026-12-27. Monday live plan unchanged — ye sirf research hai.

Base: random combo 12 setups + Daily Bias/H4, Jul–Dec 2026, overlap+NY,
$10,000 start, $25 risk, max 2 open, -$50 daily stop, halal close.
Base result: 138 trades, +1.27%/month average, final $10,773.
Overlap-only: +1.39%/month, final $10,850.

## Variants (Jul–Dec 2026, fixed definitions)

| Variant | Trades | Avg %/mo | Worst month % | Worst day $ | Max DD $ | Final $ |
|---|---:|---:|---:|---:|---:|---:|
| Base | 138 | +1.27 | -1.79 | -59 | 255 | 10,773 |
| Overlap only | 112 | +1.39 | -1.56 | -54 | 231 | 10,850 |
| Ranging-day setups add | 272 | -0.21 | -1.68 | -73 | 407 | 9,871 |
| Cap 3 open | 162 | +1.28 | -2.18 | -76 | 294 | 10,779 |
| Risk $35 | 145 | +1.68 | -2.49 | -142 | 461 | 11,022 |
| Risk $40 | 145 | +1.91 | -2.80 | -163 | 527 | 11,168 |
| Risk $50 | 145 | +2.38 | -3.38 | -203 | 658 | 11,460 |
| Overlap + risk $40 | 114 | +2.07 | -2.38 | -163 | 382 | 11,279 |
| Overlap + ranging + cap3 | 242 | +0.56 | -1.99 | -81 | 289 | 10,334 |
| Quality filter (prior month) | 99 | +0.48 | -1.60 | -59 | 335 | 10,285 |

Ranging setups tested: GS-059, GS-060, GS-065, GS-066, GS-069, GS-078,
GS-081, GS-126, GS-128, GS-130, GS-132 on ranging-bias days only, wins
capped at 1.35R approximation, losses unchanged (conservative).
Partial TP / breakeven: stored trades have no MFE path, not honestly
testable from saved records — not modelled.

## Verdict

2.5%/month average is data mein kisi edge variant se nahi aaya.
Ranging setups ne nuqsan diya, quality filter ne bhi, cap3 se average
nahi barha sirf drawdown barha. Sirf risk size barhane se % barhta hai:
$40 risk par +1.91%/mo, $50 par +2.38%/mo — lekin worst day -$203 aur
max drawdown $658, jo Muhammad ki -$50 daily hadd ke khilaf hai.

Matlab lever edge nahi, risk size hai. 2.5%/month ke liye ya to
~$52+ risk/trade chahiye (drawdown dugna), ya aisa edge jo abhi
unseen data mein sabit nahi hua. Selection bias warning: base combo
aur bias definition isi period ke aas paas test hue thay.
