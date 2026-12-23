# Day 23 — Who Pays for the Heavy User?

> **Today's one idea:** The price metric decides who carries usage risk.
> **Reading time:** ~65 min · **Prereqs:** Day 7, Day 12, Day 22
> **Primary source for today:** Ramanujam & Tacke, *Monetizing Innovation* (2016), Chapter 7, on choosing a pricing model
> **Before you start:** Without looking, explain why £300 beat £200 for care homes, although both brought in the same revenue.

## The hook (2–4 min)

Three restaurants serve the same food.

The first is all-you-can-eat for £20. The rugby team books every Friday. The second charges by weight. Diners put down their forks early and glance at the scales. The third says, "Pay what you think it was worth." Some leave £30. Some leave £3 and an explanation.

Nothing in the kitchen differs. But in the first, the *owner* worries about appetite. In the second, the *diner* does. In the third, they argue about whether dinner was a success.

Choosing what to charge **for** is choosing who does the worrying. The size of the number comes second.

## Building the intuition (15 min)

An invented company sells an AI assistant that completes admin tasks for small firms. Each task costs the company **10p** to run. Every customer has ten staff. There are 100 customers of three kinds:

| | Light (50 firms) | Typical (40) | Heavy (10) |
| --- | --- | --- | --- |
| Tasks a month | 100 | 500 | 3,000 |
| Cost to serve | £10 | £50 | £300 |

Four ways to charge:

- **Per seat:** £25 per person, so £250 a firm
- **Per use:** 40p a task
- **Per outcome:** 60p per task done *successfully* (80% are)
- **Hybrid:** £150 a month including 500 tasks, then 30p each

What's left from each customer after the cost to serve?

| | Light | Typical | Heavy | **All 100 firms** |
| --- | --- | --- | --- | --- |
| **Seat** | £240 | £200 | **−£50** | £19,500 |
| **Use** | £30 | £150 | £900 | £16,500 |
| **Outcome** | £38 | £190 | £1,140 | £20,900 |
| **Hybrid** | £140 | £100 | £600 | £17,000 |

Per-seat pricing looks healthy, with one small red mark. The runner is back, and there are only ten of her. Leave it?

Now let a year pass. The assistant gets better and does things by itself: one request becomes four steps. **Each customer's tasks quadruple, but the work they get done is the same.** Costs quadruple with it. Predict what happens to each row.

| | Light | Typical | Heavy | **All 100 firms** |
| --- | --- | --- | --- | --- |
| **Seat** | £210 | £50 | **−£950** | **£3,000** |
| **Outcome** | £8 | £40 | £240 | **£4,400** |
| **Hybrid** | £110 | £400 | £2,400 | £45,500 |
| **Use** | £120 | £600 | £3,600 | £66,000 |

Seat and outcome pricing have nearly wiped you out. You promised a fixed price for something whose cost you didn't control.

And the winners? A typical customer on per-use pricing sees the bill rise from £200 to **£800** for the same work. They didn't ask for four steps. They'll ring you up, or simply leave. That £66,000 exists only on your spreadsheet.

So neither is "right". Under one group of metrics **you** carry the risk. Under the other, **they** do. Someone has to be holding it when the meter speeds up.

## The formal picture (20 min)

The **price metric** is the unit you charge for. The **price level** is how much. Teams spend months on the level and a few minutes on the metric, although the metric matters more and is harder to change.

| Metric | Who carries usage risk | Customers like | Goes wrong when |
| --- | --- | --- | --- |
| **Seat** | You | A predictable bill | Usage grows, or AI *reduces the number of staff* |
| **Use** | Customer | Pay for what you use | Bills surprise them, so they use it less |
| **Outcome** | You, plus performance risk | Pay only for results | You disagree about what counts as a result |
| **Hybrid** | Shared | A stable base, room to grow | It gets too complicated to explain |

### The seat trap

Look again at that first row. If your assistant works brilliantly, a customer needs six admin staff instead of ten. They cut four seats, and your revenue from them falls by 40%. **The better your product, the less you earn.** Per-seat pricing suited software that helped people work. It fits badly with software that does the work.

### Testing a metric

Ask four questions of any candidate:

1. **Does it rise as the customer gains more value?** Completed tasks, yes. Tokens, no: nobody ever wanted a token.
2. **Does it cover your cost as usage grows?**
3. **Can the customer predict their bill?** If they can't guess within about 20%, their finance team will object.
4. **Can both sides count it without arguing?**

Seats do well on 3 and 4 and badly on 1 and 2. Outcomes do best on 1 and worst on 4. Hybrids are popular for AI because they do *acceptably* on all four.

### Protecting the margin

Whatever you choose, build in limits before launch. Added later, they feel like a punishment:

| Control | Example | Side effect |
| --- | --- | --- |
| **Allowance** | 500 tasks included | Must be easy to see |
| **Alert and cap** | Email at 80%; stop at a limit they set | They may run out mid-job |
| **Tiers** | Basic, Plus, Enterprise | People choose the cheapest that's just enough |
| **Routing** | Small model for simple tasks | Needs evals for each route (Day 20) |
| **Fair-use clause** | "Up to 5,000 tasks" | Useless if you never enforce it |

### Stress-test it, always

This is Day 12 applied to pricing. Before launch, change one thing at a time: usage × 4, success rate down to 60%, supplier price doubled, heavy customers twice as common. A pricing model that survives only today's averages isn't ready.

```python
MIX = {100: 50, 500: 40, 3000: 10}  # tasks a month: number of firms
COST = 0.10


def price(metric: str, tasks: float, done: float) -> float:
    return {
        "seat": 250,
        "use": 0.40 * tasks,
        "outcome": 0.60 * done,
        "hybrid": 150 + 0.30 * max(0, tasks - 500),
    }[metric]


def contribution(metric: str, steps: int = 1, success: float = 0.8) -> float:
    total = 0.0
    for jobs, firms in MIX.items():
        tasks = jobs * steps
        total += firms * (price(metric, tasks, jobs * success) - COST * tasks)
    return total


for metric in ("seat", "use", "outcome", "hybrid"):
    row = [contribution(metric), contribution(metric, steps=4), contribution(metric, success=0.6)]
    print(f"{metric:8}" + "".join(f"{x:10,.0f}" for x in row))
```

The columns are today, four times the steps, and a success rate of 60%. In the last, only *outcome* moves (to £14,300), because it's the only metric that makes **you** pay for poor quality.

```mermaid
quadrantChart
    title Who worries about what?
    x-axis "Customer carries usage risk" --> "You carry usage risk"
    y-axis "Customer carries quality risk" --> "You carry quality risk"
    quadrant-1 "You carry both"
    quadrant-2 "You carry quality"
    quadrant-3 "They carry both"
    quadrant-4 "You carry usage"
    "Per use": [0.12, 0.15]
    "Hybrid": [0.42, 0.25]
    "Per seat": [0.88, 0.2]
    "Per outcome": [0.85, 0.88]
```

## Where it breaks / what it is not (5 min)

**"Outcome pricing is the future of AI."** It's attractive where outcomes are clear, quick and mainly your doing: a resolved question, a recovered payment. It's painful where they take a year or depend on others. It also makes you a gambler on your own quality, so know your success rate before you offer it.

**"Usage pricing is fairest."** It can be, and it also teaches customers to use your product less. Every "Shall I ask the AI?" becomes a small spending decision, just when you want a habit to form.

**"Credits solve it."** Credits (100 credits for £50; tasks use 1 to 10) let you adjust costs without changing prices. They also hide the price. If a customer can't work out what a task costs, they'll assume the worst.

**"Copy the market leader."** Their costs, customers and cash aren't yours. They may be able to lose money on heavy users for three years.

**"We'll sort out pricing at launch."** The metric decides what you have to measure. If you'll charge per successful task, the product needs to know what success is, count it, and show the customer. That's architecture.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "How predictable is this revenue?" | "Usage is growing nicely." | "Two-thirds is fixed base fees. The rest moves with usage, but so does our cost, so the *margin* on it is steady at about two-thirds. Pure usage pricing would earn more in a good month and make your forecast much harder." |
| **CEO:** "Why not charge per user, like everyone else?" | "AI is different." | "Because if it works, customers will need fewer users. Our best customer cut four seats last quarter, and we lost 40% of their revenue for doing a good job." |
| **Sales director:** "Customers want one simple price." | "We'll simplify." | "They want a bill that doesn't surprise them. £150 with 500 tasks included covers 90% of firms with one number. For the rest, we'll set a cap that they choose." |
| **Board:** "What's our exposure if usage takes off?" | "That's a good problem to have." | "On the old seat plan, four times the usage would cut our contribution from £19,500 to £3,000 a month. On the hybrid it would rise. I'd like to move new customers across now." |

(On today's hybrid: £15,000 of £22,500 is base fees. An extra task brings in 30p and costs 10p.)

**Three harder trade-offs**

1. **Moving existing customers.** Your heaviest user pays £250 and costs £300. On the hybrid they'd pay £900. It's fair, and it's more than three times the bill. Options: leave them on the old plan and accept the loss; give a year's notice with a cap; or offer something new with the change. Decide customer by customer for your top twenty, and never let them find out from an invoice.
2. **What are your salespeople paid for?** If commission comes from the first year's *signed* value, they'll sell large commitments that customers don't use, and those customers won't renew. If it comes from *usage*, they'll care about adoption but earn later. A new price metric with an old commission plan will fail, and the pricing will get the blame.
3. **When costs fall.** If model prices drop by 80%, who keeps the saving? On usage pricing, customers will ask for it. On seats or outcomes, you keep it until a rival gives it away. Decide in advance. A planned price cut that you announce looks generous; one that's forced on you looks weak.

**Architecture is pricing.** You're unusually well placed here. You know which tasks could run on a smaller model, where the retries come from, and what an agent does when it's confused. A pricing team without you will treat 10p as a fact of nature. You know it's a design decision.

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. For seat, use, outcome and hybrid, say who carries the usage risk. Then explain the seat trap in one sentence.

<details>
<summary>Hint</summary>

When usage quadrupled, whose stomach turned over?
</details>

<details>
<summary>Worked solution</summary>

Seat: you do. Use: the customer. Outcome: you do, along with the risk of failing. Hybrid: shared. The seat trap: if your AI does the work well, customers need fewer people, so they buy fewer seats and you earn less for succeeding. The price metric decides who carries usage risk, whatever the price level.
</details>

**Exercise 2: Direct application.** A contract-review product costs £1.50 per contract to run. Customers: 30 small firms (20 contracts a month), 15 medium (100) and 5 large (800). Compare a **flat** £300 a month, **per contract** at £5, and a **hybrid** of £120 including 30 contracts, then £3.50 each. Find the contribution per customer type and in total. Large firms have told you they'd refuse to pay more than £2,900 a month. Which do you recommend?

<details>
<summary>Hint</summary>

Work out what a large firm's bill would be under each, *before* you add up the totals.
</details>

<details>
<summary>Worked solution</summary>

| | Small | Medium | Large | Total on paper |
| --- | --- | --- | --- | --- |
| **Flat £300** | £270 | £150 | **−£900** | £5,850 |
| **Per contract** | £70 | £350 | £2,800 | **£21,350** |
| **Hybrid** | £90 | £215 | £1,615 | £14,000 |

A large firm's monthly bill would be £4,000 on per-contract pricing, and £2,815 on the hybrid. Their limit is £2,900. So on per-contract pricing the large firms leave, taking 5 × £2,800 = £14,000 with them. The real total is **£7,350**.

**Recommend the hybrid: £14,000**, with all three groups on board. The highest number in the table depended on customers who had already said no. This is why Day 22 comes before Day 23.

You might improve it: a volume rate for large firms on the per-contract plan, say £3 above 200 contracts, gives a bill of £2,800. Test it.
</details>

**Exercise 3: Stretch.** You offer outcome pricing: £2 for every support question the AI resolves. After a month, a customer says, "You're billing us for 5,000 resolutions. But 1,000 of those people phoned us the next day, and many others only asked for our opening hours." How should you have designed this, and what do you do now?

<details>
<summary>Hint</summary>

What does "resolved" mean, who decides, and when? Are all resolutions worth £2?
</details>

<details>
<summary>Worked solution</summary>

**Now:** credit the 1,000. If they phoned back, nothing was resolved. Do it quickly and without a fight, because £2,000 is cheap compared with the relationship.

**The design should have had:**

- **A definition both sides can count:** "No further contact about the same issue within 7 days."
- **Different prices for different value:** opening hours at 20p or free, refunds at £3.
- **A shared dashboard,** so that the customer sees the count daily and the invoice surprises nobody.
- **A sampling right:** they can check 50 a month, and errors are credited in proportion.
- **A minimum fee,** so you aren't running it at a loss while they reorganise.

Notice that you'd also have been paid more, honestly, for the valuable ones. Outcome pricing works when the definition of success is part of the product.
</details>

**Exercise 4: Spaced callback (Day 9).** The same customer adds: "We also rewrote our help pages last month. Some of those questions would never have reached us." Is that a reasonable argument for paying less? What baseline would you agree at the start of the next contract?

<details>
<summary>Hint</summary>

Compared to what? But also: did your AI do the work it's billing for?
</details>

<details>
<summary>Worked solution</summary>

Two things are getting mixed up. If you charge **per resolution**, you're paid for each question the AI actually handled. Better help pages mean *fewer questions arrive*, so your bill falls by itself. Nothing needs adjusting.

If you were paid for a **result**, such as "20% fewer phone calls", they'd have a fair point: part of the fall came from their own work, and you'd need a counterfactual. That could be a group of customers who don't get the AI, or a trend agreed beforehand.

So a lesson for the next contract: charge for things that **you do** and both can count, rather than for a change in the world with many causes. If the customer insists on a business result, agree the baseline, the comparison and the review date before starting. It's Day 9 again, with an invoice attached.
</details>

**Transfer — apply it (all levels):**

> For a product you know: *"We charge per ______. If usage quadrupled, ______ would be hurt. If it worked so well that customers needed fewer people, our revenue would ______."* If the last word is "fall", bring this page to your next pricing meeting.

## Connect it back

On Day 1, the runner drank you out of business, and you could only watch. Today you decided what she pays for. You have a product that's valuable, safe and priced, but no one has signed anything. Between a keen customer and a paying one lies the stretch where most AI products disappear, politely, one extended pilot at a time. Tomorrow you'll cross it.

**The question you can now answer:** if your AI made a customer twice as efficient, would your invoice go up or down?

## Suggested readings for today

**Required if you have 15 extra minutes:** Ramanujam & Tacke, *Monetizing Innovation* (2016), Chapter 7, on pricing models. *It argues that how you charge often matters more than how much. It was written before generative AI, so ask of each model it describes, "What happens when usage has a real cost?"*

**If you want the deep version:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), Chapter 7, "Revenue: The Issue Is Recognition". *Usage and outcome pricing change when you can count revenue. Read it before you propose either to a CFO.*

---

## Navigation

← **Previous:** [Day 22 — What Would They Give Up?](./day-22-what-would-they-give-up.md)  
→ **Next:** [Day 24 — From Pilot to Renewal](./day-24-from-pilot-to-renewal.md)
