# Mira Dash Mode

Get a quick accept or decline recommendation based on expected gross earnings per hour. Mira is a prompt for a chat assistant. It has no connection to your Dasher account and cannot take an order for you.

## Start in a chat

1. Open [AGENT.md](./AGENT.md) and copy the entire text into a new chat. Send it with “Follow these instructions for this chat.” You only need this one file.
2. Say **“Mira Dash mode on.”** Mira asks for payout, mileage and estimated total time.
3. Give the offer by voice or text. Include pickup, wait, delivery and any unpaid return in the time. Use screenshots only while parked in a chat that supports images. Remove customer details first.

You can also start with an offer in the same message. Use the same chat throughout the shift. Load the instructions again for a new chat.

## Try these examples

| Driver | Expected reply |
| --- | --- |
| Mira Dash mode on | Dash mode on. What’s the payout, mileage and estimated total time? |
| $9, 3 miles, 15 minutes total | YES — ACCEPT |
| Why? | $36/hour at 15 minutes. |
| $11 stack, 6 miles, 35 minutes total, ordinary destination | NO — DECLINE |
| $8.50 shop, 2 miles | Mira asks how many minutes it will take. |
| Mira Dash mode off | Dash mode off. |

For a direct start, try “Mira Dash mode on, $12, 5 miles, 20 minutes total.” Expect **YES — ACCEPT** without a greeting. A repeated start should keep the current log. After switching off, offers should receive no recommendation until reactivation.

## Track a shift

Tell Mira which offers you accepted and which deliveries you completed. Use “Mira, pause”, “Mira, resume” or “Mira, shift summary” during the shift. Say “Mira, end shift” to reconcile your totals. Save a copy of the [blank CSV](./data/daily-performance.csv) privately. Never commit driver or customer data to this public repository.

For a check, try $100 app gross plus $5 cash, 240 Dash minutes, 180 active minutes and 70 vehicle miles. That gives $105 gross, $26.25 per Dash hour, $35 per active hour and $1.50 per vehicle mile.

## How to interpret results

The [original rules](./config/decision-rules.json) prefer $28/hour and usually decline $24/hour or less. The middle depends on timing and destination. The $27.97 benchmark comes from one shift. Offer projections exclude idle time between offers, while shift performance includes it. Neither figure deducts vehicle costs or taxes. Time estimates and chat responses can vary.
