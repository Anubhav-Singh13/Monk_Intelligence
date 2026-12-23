# Day 1 — The Lemonade Stand With a Meter

> **Today's one idea:** When each use costs you money, growth can increase your losses.
> **Reading time:** ~50 min · **Prereqs:** None
> **Primary source for today:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), Chapter 9, "The Many Forms of Profit"

## The hook (2–4 min)

You open a lemonade stand and offer a deal: **£10 a month, drink all you like.** Each cup costs you 50p in lemons, sugar and ice.

Your first customer drinks 10 cups. That costs you £5, so you keep £5. Lovely.

Then a runner joins. It's a hot month, and she drinks 40 cups. She tells everyone your lemonade is the best in town. She has cost you £20, and she paid you £10.

Your most enthusiastic customer is your worst customer. If her running club signs up too, your sales double, your reviews glow, and you go broke faster.

What went wrong? The lemonade is good and the price seemed fair. Before reading on, take a guess.

## Building the intuition (10–15 min)

Imagine a small meter on the lemonade jug. Every pour ticks it up by 50p. Your customers can't see the meter; they see "all you like". Only you see it.

| Customer | Cups a month | They pay | The meter reads | You keep |
| --- | --- | --- | --- | --- |
| Occasional sipper | 10 | £10 | £5 | £5 |
| Regular | 20 | £10 | £10 | £0 |
| Runner | 40 | £10 | £20 | −£10 |

What you collect is flat. What you spend climbs with every cup. Somewhere the two must cross, and here it's at 20 cups.

**Now swap lemonade for software.** In much traditional software, one more click costs almost nothing. The meter exists but barely moves, so heavy users are nearly free, and "get more people using it more" is excellent advice.

AI products are different. Each request uses computing power that someone bills for. The meter is ticking again.

Consider an invented writing assistant:

- Price: £20 per user per month
- Cost: 4p per request

| User type | Requests a month | Meter reads | You keep |
| --- | --- | --- | --- |
| Light | 100 | £4 | £16 |
| Typical | 300 | £12 | £8 |
| Heavy | 1,000 | £40 | −£20 |

You have 100 users: 50 light, 40 typical and 10 heavy.

- You collect 100 × £20 = **£2,000**
- The meter reads 27,000 requests × £0.04 = **£1,080**
- You keep **£920**

Your team improves the product. People love it. A year later you still have 100 users, but now 20 are light, 40 are typical and 40 are heavy.

Predict the result before looking at the next line.

- You collect **£2,000**
- The meter reads 54,000 requests × £0.04 = **£2,160**
- You keep **−£160**

Nobody left. Satisfaction rose. The dashboard shows usage doubling. And a £920 monthly surplus became a loss.

An architect's report would say "usage up 100%". A business leader would ask one more question: **"What does the meter say?"**

## The formal picture (10–15 min)

Four names for things you already understand:

- **Variable cost:** a cost that grows with each use. The lemons; the 4p per request.
- **Fixed cost:** a cost you pay regardless of use over the period. The rent on the stand; most salaries.
- **Contribution:** what a customer pays minus the variable cost they cause. The "You keep" column.
- **Break-even usage:** the usage at which contribution hits zero.

For a flat price:

```math
\text{contribution} = P - c \times u
```

Here $P$ is the price per customer per month, $c$ is the variable cost of one use, and $u$ is the number of uses per month. Set contribution to zero and you get:

```math
u_{\text{break-even}} = \frac{P}{c}
```

For the lemonade, £10 ÷ £0.50 = 20 cups. For the writing assistant, £20 ÷ £0.04 = 500 requests.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1e40af, #b91c1c"}}}}%%
xychart-beta
    title "Flat price, rising meter (writing assistant)"
    x-axis "Requests per month" [0, 250, 500, 750, 1000]
    y-axis "Pounds per user" 0 --> 40
    line [20, 20, 20, 20, 20]
    line [0, 10, 20, 30, 40]
```

The flat blue line is what the user pays. The rising red line is the meter. Left of the crossing you earn; right of it you pay for the privilege of serving them.

Here is the same model as code you can change:

```python
PRICE = 20.00
COST_PER_REQUEST = 0.04
REQUESTS = {"light": 100, "typical": 300, "heavy": 1000}


def monthly_contribution(users: dict[str, int]) -> float:
    revenue = PRICE * sum(users.values())
    requests = sum(count * REQUESTS[kind] for kind, count in users.items())
    return revenue - requests * COST_PER_REQUEST


print(f"Break-even: {PRICE / COST_PER_REQUEST:.0f} requests per user")
print(f"Launch: {monthly_contribution({'light': 50, 'typical': 40, 'heavy': 10}):.2f}")
print(f"Loved:  {monthly_contribution({'light': 20, 'typical': 40, 'heavy': 40}):.2f}")
```

## Where it breaks / what it is not (3–5 min)

**"So heavy users are bad?"** No. They may renew more, recommend you, or accept a higher price. The problem is the mismatch: income is flat while cost climbs. Fix the mismatch, not the enthusiasm.

**"Model prices keep falling, so this solves itself."** Perhaps. But the meter is *price per unit × units per request × requests*. If a cheaper model tempts you into longer inputs and multi-step agents, the second and third numbers can outrun the first. Watch cost per completed task, not the provider's price list.

**"We made a contribution, so we made a profit."** Not yet. £920 still has to pay for salaries, rent and everything else fixed. Contribution is what is left *to pay for* those things.

**"Losing money on each customer is always foolish."** It can be a deliberate, time-limited investment. It's foolish when nobody noticed.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "Usage has doubled. Good news?" | "Yes, adoption is ahead of plan." | "Good for retention, but costs doubled and income didn't. Users above 500 requests now lose us money. I'll bring pricing options next week." |
| **CFO:** "What happens if every customer behaves like our heaviest one?" | "That won't happen." | "We'd lose £20 per user per month. We have three controls: a fair-use limit, a cheaper model for simple requests, and a higher tier." |

**Three levers, three owners.** You can lower the cost per use (engineering), change how use is charged (pricing), or shape what people use it for (product). Each has a side effect: cheaper models can hurt quality, usage charges can discourage adoption, and limits annoy your best customers. An architect reaches for the first by habit. A CAIO puts all three on the table with their side effects.

**The strategic version.** Sometimes you accept a loss per user on purpose, to win a market or to learn. Then say so in advance: how much, for how long, and what must become true by the end. "We'll subsidise heavy users up to £60,000 this year; by December, cost per request must halve or we change the price." Without those three numbers, it isn't a strategy. It's a leak.

## Try it yourself (10–15 min)

**Exercise 1: Retrieval.** Close the page. Say today's idea in your own words, then explain why the runner is a problem even though she loves the product.

<details>
<summary>Hint</summary>

Two lines: one flat, one climbing.
</details>

<details>
<summary>Worked solution</summary>

When each use costs money, more use can mean more loss. The runner pays the same £10 as everyone else but causes £20 of cost. A flat price means her extra enthusiasm raises your costs and not your income. If you only said "AI is expensive", you missed the main point: the issue is that cost follows usage while price does not.
</details>

**Exercise 2: Direct application.** A meeting-notes product charges £30 a month. Each meeting costs 60p to transcribe and summarise. Three customers use it for 12, 40 and 75 meetings. In a spreadsheet, find the break-even usage, each contribution, and the total as a percentage of revenue. Then write one sentence for a chief executive.

<details>
<summary>Hint</summary>

Divide the price by the cost per meeting first. That tells you who is in trouble before you calculate anything else.
</details>

<details>
<summary>Worked solution</summary>

- Break-even: £30 ÷ £0.60 = **50 meetings**
- 12 meetings: £30 − £7.20 = **£22.80**
- 40 meetings: £30 − £24.00 = **£6.00**
- 75 meetings: £30 − £45.00 = **−£15.00**
- Total: **£13.80** on £90 revenue, or about **15%**

A good sentence: "We lose money on any customer with more than 50 meetings a month, so before we push usage we should decide how to charge heavy users." It names the threshold, the consequence and the decision. "Our average margin is 15%" is true but hides the problem.
</details>

**Exercise 3: Stretch.** The writing assistant's provider halves its price. Your team celebrates by adding a feature that triples the computing used per request. What is the new break-even, and what happens to typical and heavy users?

<details>
<summary>Hint</summary>

Work out the new cost per request first: half the unit price, three times the units.
</details>

<details>
<summary>Worked solution</summary>

New cost per request: £0.04 × ½ × 3 = **£0.06**. Break-even falls from 500 to £20 ÷ £0.06 ≈ **333 requests**. A typical user (300 requests) now costs £18 and leaves **£2** instead of £8. A heavy user (1,000 requests) costs £60 and loses you **£40** instead of £20.

The supplier's price fell by half and your economics got worse. Architecture decisions are pricing decisions in disguise.
</details>

**Transfer — apply it (all levels):**

> Pick an AI feature you know. Write one sentence: *"One use is ______, it costs us roughly ______, the customer pays ______, so we stop making money at ______ uses."* If you don't know a figure, write the name of the person who does. That name is your first useful finding.

## Connect it back

You came in knowing what makes an AI system expensive to run. You now have the reason a chief executive should care: the meter decides whether success helps or hurts. But a cheap, well-metered product can still be worthless. Tomorrow we meet a magnificent bridge that nobody needs to cross.

**The question you can now answer:** how can a product's usage double, its customers be delighted, and its business get worse?

## Suggested readings for today

**Required if you have 15 extra minutes:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), Chapter 9, "The Many Forms of Profit". *It shows that "profit" has several meanings, which protects you from celebrating the wrong one.*

**If you want the deep version:** Ramanujam & Tacke, *Monetizing Innovation* (2016), Chapter 1, "How Innovators Leave Billions on the Table". *It makes the case for thinking about price before building, which Days 22–23 develop.*

---

## Navigation

← **Back to course overview:** [README](../../../README.md)  
→ **Next:** [Day 2 — The Beautiful Bridge to Nowhere](./day-02-beautiful-bridge-to-nowhere.md)
