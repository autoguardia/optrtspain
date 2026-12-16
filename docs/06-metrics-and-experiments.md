# Metrics and experiments

## North-star metric
Verified contribution margin from delivered orders — not views, followers or gross checkout alone.

## Acquisition
Views/reach by content ID; 3-second hold; average watch; completion; saves; shares; profile visits; link clicks; WhatsApp starts.

## Sales
Leads by country/source; qualified leads; offers sent; checkout opens; verified payments; paid amount/currency; payment failures; fulfilment time; delivered orders; refunds/chargebacks; repeat orders.

## Funnel definitions
- Profile visit rate = profile visits / reach.
- Lead rate = attributable leads / profile visits.
- Qualified rate = qualified leads / leads.
- Checkout rate = checkout opens / offers sent.
- Checkout conversion = verified payments / checkout opens.
- Delivery rate = delivered orders / verified paid orders.
- On-time rate = paid orders delivered within SLA / paid orders due.
- Contribution = collected proceeds less fees, taxes, FX leakage, reader compensation, fulfilment and refunds.

Keep reporting windows consistent; don't mix platform views, reach and impressions.

## Experiment register

| ID | Hypothesis | Change one variable | Primary metric | Guardrail |
|---|---|---|---|---|
| E01 | Clear deliverables increase intent | Recommended offer + exact deliverable instead of dense table | offer-to-checkout | refund/complaint rate |
| E02 | Local payment explanation removes friction | Explain methods by country before link | checkout-to-paid | failure/refund rate |
| E03 | Entry offer reduces first-purchase barrier | One-question offer vs current bundles | contribution per lead | fulfilment time |
| E04 | Editorial context improves reach quality | Presenter clip + explanatory contribution | qualified leads per view | retention/originality |
| E05 | Product demo sells better than generic CTA | Show actual journal/deck/book contents | clicks and paid orders | disclosure/refund |

Do not change price, copy, format and channel simultaneously. Record hypothesis, dates, audience, baseline, result and decision.

Use templates/daily-metrics.csv. Separate gross order value, affiliate commission, provider payout and net contribution.