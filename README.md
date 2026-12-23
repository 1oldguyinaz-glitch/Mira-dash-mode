# Mira Dash Mode

Get a quick accept or decline recommendation based on expected gross earnings per hour. Mira is a prompt for a chat assistant. It has no connection to your Dasher account and cannot take an order for you.

## Start in a chat

1. Open [AGENT.md](./AGENT.md) and copy the entire text into a new chat. Send it with “Follow these instructions for this chat.” You only need this one file.
2. Say **“Mira Dash mode on.”** Mira asks only **“How much would you like to make per hour?”**
3. Give a target, such as “forty.” Mira replies “$40 an hour is $10 every 15 minutes.”
4. Give only the payout and total estimated minutes. Say “Change my goal to $30 an hour” to change it anytime.

## Switch replies mid-shift

Standard is the default. Say “Quick mode” for just the decision or “Standard mode” to hear the hourly rate again. Both remember the hourly goal. Corrections work automatically.

With a $30 hourly goal, try this sequence in order.

| Driver | Mira |
| --- | --- |
| $5 for 7 minutes | Yes. That averages $42.86 an hour. |
| Actually, 12 minutes | No. That averages $25.00 an hour. |
| Quick mode | Quick mode on. |
| I meant $6 | Yes. |
| New offer, $12.50 | How many minutes? |
| 28 minutes | No. |
| Standard mode | Standard mode on. |
| Actually, 25 minutes | Yes. That averages $30.00 an hour. |

Only explicit corrections reuse the other value. A new offer starts fresh.

## Try these offers in Quick mode

| Goal per hour | Offer | Minutes | Reply |
| --- | --- | --- | --- |
| $40 | $10 | 15 | Yes. |
| $40 | $9.99 | 15 | No. |
| $40 | $7.50 | 13 | No. |
| $30 | $7.50 | 13 | Yes. |
| $30 | $7.50 | 15 | Yes. |
| $30 | $7.50 | 16 | No. |

Mira accepts when payout × 60 ≥ hourly goal × minutes. The [decision rules](./config/decision-rules.json) use exact minutes. Mileage never affects the decision. Ask “Why?” for the projected hourly rate. Say “Mira Dash mode off” to stop. A fresh start asks for a new goal.

## Track a shift

Tell Mira which offers you accepted and which deliveries you completed. Use “Mira, pause”, “Mira, resume” or “Mira, shift summary” during the shift. Say “Mira, end shift” to reconcile your totals. Save a copy of the [blank CSV](./data/daily-performance.csv) privately. Never commit driver or customer data to this public repository.

For a check, try $100 app gross plus $5 cash, 240 Dash minutes, 180 active minutes and 70 vehicle miles. That gives $105 gross, $26.25 per Dash hour, $35 per active hour and $1.50 per vehicle mile.

## How to interpret results

An offer can meet your target while your full shift falls short because of time between orders. Rates are gross before expenses and taxes. The historical $27.97 per Dash hour is for reporting only.
