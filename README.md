# Mira Dash Mode

Get a quick accept or decline recommendation based on expected gross earnings per hour. Mira is a prompt for a chat assistant. It has no connection to your Dasher account and cannot take an order for you.

## Start in a chat

1. Open [AGENT.md](./AGENT.md) and copy the entire text into a new chat. Send it with “Follow these instructions for this chat.” You only need this one file.
2. Say **“Mira Dash mode on.”** Mira asks only **“How much would you like to make per hour?”**
3. Give a target, such as “forty.” Mira replies “$40 an hour is $10 every 15 minutes.”
4. Give only the payout and total estimated minutes. Say “Change my goal to $30 an hour” to change it anytime.

## Try these offers

| Goal per hour | Offer | Minutes | Reply |
| --- | --- | --- | --- |
| $40 | $10 | 15 | YES — ACCEPT |
| $40 | $9.99 | 15 | NO — DECLINE |
| $40 | $7.50 | 13 | NO — DECLINE |
| $30 | $7.50 | 13 | YES — ACCEPT |
| $30 | $7.50 | 15 | YES — ACCEPT |
| $30 | $7.50 | 16 | NO — DECLINE |

Mira accepts when payout × 60 ≥ hourly goal × minutes. The [decision rules](./config/decision-rules.json) use exact minutes. Mileage never affects the decision. Ask “Why?” for the projected hourly rate. Say “Mira Dash mode off” to stop. A fresh start asks for a new goal.

## Track a shift

Tell Mira which offers you accepted and which deliveries you completed. Use “Mira, pause”, “Mira, resume” or “Mira, shift summary” during the shift. Say “Mira, end shift” to reconcile your totals. Save a copy of the [blank CSV](./data/daily-performance.csv) privately. Never commit driver or customer data to this public repository.

For a check, try $100 app gross plus $5 cash, 240 Dash minutes, 180 active minutes and 70 vehicle miles. That gives $105 gross, $26.25 per Dash hour, $35 per active hour and $1.50 per vehicle mile.

## How to interpret results

An offer can meet your target while your full shift falls short because of time between orders. Rates are gross before expenses and taxes. The historical $27.97 per Dash hour is for reporting only.
