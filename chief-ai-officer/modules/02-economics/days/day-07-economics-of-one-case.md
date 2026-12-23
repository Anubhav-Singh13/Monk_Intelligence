# Day 7 — The Economics of One Case

> **Today's one idea:** Profitability is easiest to see one customer or transaction at a time.
> **Reading time:** ~70 min, or two sittings (stop before *Where it breaks*) · **Prereqs:** Day 6
> **Primary source for today:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), Chapter 8, "Costs and Expenses: No Hard-and-Fast Rules"
> **Before you start:** Without looking, say what gross margin tells you, and give one AI cost that belongs in cost of revenue and one that doesn't.

## The hook (2–4 min)

A taxi company's owner can't work out why he isn't making money. Revenue is fine. Fuel looks reasonable. He stares at the monthly accounts for a week.

Then he rides along on one trip. The fare is £12, and fuel is £2. Easy money? But the driver first crossed town empty to reach the passenger. Then he waited nine minutes. The card fee took 40p. And one trip in ten ends in a complaint and a refund.

The monthly accounts knew all this, blended into totals. **Only a single trip showed him what was going on.**

Today you ride along with one case.

## Building the intuition (10–15 min)

An invented company translates business documents with AI and charges **£6 per document**. Ask the engineering team what a document costs, and they'll tell you truthfully: "The model call is about 10p."

Six pounds against 10p sounds like a gold mine. Now follow one average document from arrival to delivery.

| Step | What really happens | Cost per document |
| --- | --- | --- |
| Model calls | Three on average: translate, check, retry | £0.30 |
| Storage and processing | Every document | £0.10 |
| Human review | 30% need 6 minutes at £24 an hour (£2.40) | £0.72 |
| Redoing errors | 5% come back, costing £8 each | £0.40 |
| Customer support | Spread over all documents | £0.28 |
| **Total** | | **£1.80** |

The document costs £1.80, not 10p. It's still a good business, since £4.20 is left. But look at what you'd have missed: **the famous 10p model call is about 6% of the cost.** The largest item is people.

Two improvements are on the table. Which would you choose?

- **A:** negotiate model prices down by half.
- **B:** cut the share of documents needing review from 30% to 15%.

Option A saves 15p a document. Option B saves 36p. Your team may well be excited about A, because it's visible on a bill. B is hidden in someone's working day.

**One more trap.** Suppose 20% of documents turn out to be unreadable scans. You do the work, fail, and don't charge. The cost of an *attempt* is still £1.80, but only 80 out of 100 attempts earn anything. The cost of each *successful* document is £1.80 ÷ 0.8 = **£2.25**.

Always ask: cost per *what*?

## The formal picture (10–15 min)

**Unit economics** means the revenue and cost of one unit. You choose the unit, and the best one is usually **what the customer thinks they're buying**: a translated document, a resolved question, a completed booking. It's rarely a token or an API call.

The **cost to serve** is an expected value. Each step has a chance of happening and a cost when it does:

```math
c_{\text{attempt}} = \sum_i q_i \times c_i
```

Here $i$ runs over the steps, $q_i$ is how often step $i$ happens per attempt, and $c_i$ is its cost each time. $q_i$ can exceed 1: three model calls means $q = 3$.

If only a share $r$ of attempts succeed, and failures earn nothing:

```math
c_{\text{success}} = \frac{c_{\text{attempt}}}{r}
```

```mermaid
flowchart LR
    A["Case arrives"] --> M["AI does the work<br/>£0.30 + £0.10"]
    M --> Q{"Needs review?"}
    Q -- "30%" --> H["Person checks<br/>£2.40"]
    Q -- "70%" --> D["Delivered"]
    H --> D
    D --> E{"Comes back?"}
    E -- "5%" --> F["Redo<br/>£8.00"]
    E -- "95%" --> S["Done"]
    classDef ai fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef human fill:#fef3c7,stroke:#92400e,color:#78350f
    class M ai
    class H,F human
```

You draw process and architecture diagrams already. This one has two additions: **how often each path is taken, and what it costs.** That small change turns an architecture into an economic model.

```python
def cost_to_serve(steps: dict[str, tuple[float, float]]) -> float:
    return sum(frequency * cost for frequency, cost in steps.values())


PRICE = 6.00
steps = {
    "model calls": (3, 0.10),
    "storage": (1, 0.10),
    "human review": (0.30, 2.40),
    "redo errors": (0.05, 8.00),
    "support": (1, 0.28),
}

base = cost_to_serve(steps)
cheaper_model = cost_to_serve({**steps, "model calls": (3, 0.05)})
less_review = cost_to_serve({**steps, "human review": (0.15, 2.40)})

print(f"Cost {base:.2f}, contribution {PRICE - base:.2f}")
print(f"Cheaper model saves {base - cheaper_model:.2f}")
print(f"Less review saves {base - less_review:.2f}")
print(f"Cost per success at 80%: {base / 0.8:.2f}")
```

## Going deeper: is the customer worth winning? (10–15 min)

One document earns £4.20. But first you had to win the customer. **Customer acquisition cost (CAC)** is all the sales, marketing and set-up spending in a period divided by the new customers it brought. Include salaries, and not just advertising.

The other side is how long customers stay. If a share $d$ of them leave each month (**churn**), the average customer lasts about $1/d$ months. So:

```math
LTV \approx \frac{m}{d} \qquad \text{CAC payback} = \frac{CAC}{m}
```

Here **LTV** is lifetime value, and $m$ is the monthly contribution per customer. Use contribution, never revenue. That one swap has flattered countless slides.

Now look at three kinds of customer for the translation service:

| | Law firms | Manufacturers | Archives |
| --- | --- | --- | --- |
| Documents a month | 200 | 50 | 80 |
| Cost per document | £1.20 | £1.80 | £4.90 (old scans) |
| **Contribution a month** | **£960** | **£210** | **£88** |
| CAC | £4,000 | £2,000 | £1,500 |
| Payback | 4 months | 9.5 months | **17 months** |
| Monthly churn | 2% | 3% | 5% |
| **LTV** | £48,000 | £7,000 | £1,760 |
| **LTV ÷ CAC** | 12 | 3.5 | **1.2** |

The sales team loves archives. They're cheap to win, they sign quickly and they send plenty of documents. They're also barely worth having: the average one takes 17 months to repay its cost, and stays about 20.

You'll hear that LTV ÷ CAC should be at least 3. It's a common rule of thumb, not a law. More important is how fragile the number is:

- If the manufacturers' churn is 6% and not 3%, their LTV halves to £3,500, and the ratio drops to 1.75.
- The formula adds up income for ever. A young product has no evidence for month 40. Count only the first 24 months, and £7,000 becomes about **£3,600**.

So for a new AI product, **trust payback more than LTV**. Payback rests on months you can already see.

## Where it breaks / what it is not (3–5 min)

**"The average case is the typical case."** Often it isn't. Seventy documents may sail through at about £1 while thirty cost over £3. Averages are fine for a total, but split simple from complex before you set a price.

**"Human time is free because we already employ them."** Their time could be used for something else, and at higher volume you'd have to hire. Count it. Day 9 looks at when saved time turns into real money.

**"Unit economics includes everything."** Not the fixed costs. £4.20 per document still has to cover engineers and offices. And it says nothing about what you spent to win the customer. A healthy unit can sit inside an unhealthy company.

**"A smarter design always lowers cost."** Adding a checking step raises model cost, and it's worth it only if it cuts review or errors by more. That trade-off is an economic question that architects are uniquely placed to answer.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "What does one more customer cost us?" | "Marginal cost is close to zero." | "About £90 a month at 50 documents, 40% of it human review. Above roughly 5,000 documents a month in total we'd need another reviewer, so the cost moves in steps." |
| **CEO:** "Can we cut prices to win the big account?" | "We have room; margins are 70%." | "At our average cost, yes. But their documents are scans, and those need review twice as often. I'd quote after costing a sample of 100." |

**Costs move in steps.** The model treats human review as smooth at 72p a document. In reality you employ whole people. Up to a point, extra volume is nearly free; past it, you hire. Know where your next step is, because a sales campaign can push you over it.

**Segment before you price.** The average of £1.80 may be £1 for clean documents and more than £3 for scans. Sell at one price and you'll attract the customers with the worst scans, since you're a bargain for them and not for anyone else. Customers choose you on your average and cost you their actual. Always run the unit model for your three most different customer types before you discuss a price list.

**Where the CAIO adds most.** Finance can compute the unit cost. Engineering can cut the technical part. Only someone who understands both can redesign the *path*: which cases skip review, which get the expensive model, which are refused at the door.

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. Explain why "10p a document" was both true and misleading. Name at least three costs it left out.

<details>
<summary>Hint</summary>

Follow the document, not the model.
</details>

<details>
<summary>Worked solution</summary>

One model call did cost 10p, but the customer was buying a finished document. That took three calls, storage, human review for 30%, redoing 5%, and support, for a total of £1.80. Today's idea: look at one complete case, and count everything it touches. If you listed only technical costs, you missed the largest one, which was people.
</details>

**Exercise 2: Direct application.** A support product charges £1.50 per conversation it *resolves*. Every conversation costs 12p in model usage and 3p in tools. It fails to resolve 25% of them; these go to a human, taking 8 minutes at £21 an hour, which you pay for and can't charge. Build the model in your workbook. Find the contribution per conversation, then repeat it with 15% going to a human.

<details>
<summary>Hint</summary>

Work per conversation *started*. Average revenue is 75% × £1.50. A human conversation costs £2.80.
</details>

<details>
<summary>Worked solution</summary>

| Per conversation started | 25% to a human | 15% to a human |
| --- | --- | --- |
| Revenue | 0.75 × £1.50 = £1.125 | 0.85 × £1.50 = £1.275 |
| Model and tools | £0.15 | £0.15 |
| Human time | 0.25 × £2.80 = £0.70 | 0.15 × £2.80 = £0.42 |
| **Contribution** | **£0.275** | **£0.705** |

Cutting handovers by ten percentage points makes each conversation worth about **2.6 times** as much. It helps twice: you charge for more conversations *and* pay for fewer rescues.

That's the sentence for leadership: "Our profit depends on the handover rate far more than on model prices."
</details>

**Exercise 3: Stretch.** An engineer proposes a model at half the price (6p, not 12p). Testing shows that handovers would rise from 25% to 30%. The engineer says, "We halve our biggest AI cost." Should you switch?

<details>
<summary>Hint</summary>

Rerun the first column of your table with two inputs changed.
</details>

<details>
<summary>Worked solution</summary>

- Revenue: 0.70 × £1.50 = £1.05
- Model and tools: £0.06 + £0.03 = £0.09
- Human time: 0.30 × £2.80 = £0.84
- Contribution: £1.05 − £0.93 = **£0.12**

Contribution falls from 27.5p to 12p, more than half gone, to save 6p. Don't switch.

The general lesson: a cheaper component can make a more expensive system. The better proposal might be to use the cheaper model only for the easy conversations. That needs a reliable way to tell which are easy, which is testable.
</details>

**Exercise 4: Spaced callback (Day 2).** Back to translation. A prospective customer has 50 documents a month and pays £9 each to have them translated by hand. Calculate their problem ceiling, what they'd save at your £6 price, and your monthly contribution. Winning and setting them up costs £2,000. Is this a good customer?

<details>
<summary>Hint</summary>

Ceiling = number × cost each. Your contribution per document is £4.20.
</details>

<details>
<summary>Worked solution</summary>

- **Their ceiling:** 50 × £9 = **£450 a month**
- **Their saving:** 50 × £3 = **£150 a month**
- **Your contribution:** 50 × £4.20 = **£210 a month**

You'd need £2,000 ÷ £210 ≈ **9.5 months** to recover the set-up cost. That's acceptable if they stay for years and poor if they leave after one. Also ask whether £150 a month is enough for them to bother changing. Small ceilings make for weak motivation. Better answers: find customers with more documents, or make set-up much cheaper.
</details>

**Exercise 5: CFO challenge.** The translation service can win manufacturers in two ways. *Direct:* CAC £2,000, contribution £210 a month, 3% churn. *Through a partner:* CAC £600, but the partner takes 20% of the £6 price and churn is 5%. (a) Compare payback, LTV and LTV ÷ CAC. (b) You have £12,000 to spend. Which channel? (c) When would the other be right?

<details>
<summary>Hint</summary>

The partner's share is £1.20 per document, on 50 documents. For (b), ask which resource is scarce.
</details>

<details>
<summary>Worked solution</summary>

(a)

| | Direct | Partner |
| --- | --- | --- |
| Contribution a month | £210 | (£4.20 − £1.20) × 50 = £150 |
| Payback | 9.5 months | 4 months |
| LTV | £7,000 | £3,000 |
| LTV ÷ CAC | 3.5 | 5.0 |
| LTV − CAC | **£5,000** | £2,400 |

(b) £12,000 buys 6 direct customers (net £30,000) or 20 through the partner (net **£48,000**). If cash is the limit, use the partner. You also get the money back sooner, so you can spend it again.

(c) If *customers* are scarce, say 100 suitable firms in the whole market, direct earns twice as much from each, so use direct. It also teaches you about them, which a partner may not share.

The ratio favours one channel and the amount favours the other. The tie-breaker is the constraint: maximise return **per unit of whatever you're short of**. That idea returns on Day 10 and Day 19.
</details>

**Transfer — apply it (all levels):**

> Pick one unit a customer would recognise in your product. Sketch its path, then write: *"One completed ______ costs us about ______, and the largest part is ______, not ______."* The final blank is whatever everyone usually talks about.

## Connect it back

Yesterday you read the company's page from the top down. Today you built it from the bottom up, one case at a time, and found that people and failures often outweigh the model. One line deserves a closer look: errors. We gave every mistake the same £8 price tag. Real mistakes aren't alike, and tomorrow that will overturn how you choose a model.

**The question you can now answer:** how can switching to a model at half the price more than halve your profit on each conversation?

## Suggested readings for today

**Required if you have 15 extra minutes:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), Chapter 8, "Costs and Expenses: No Hard-and-Fast Rules". *It shows that deciding which costs belong to delivery takes judgement, as you found with human review.*

**If you want the deep version:** Ramanujam & Tacke, *Monetizing Innovation* (2016), Chapter 2. *Reread it with a unit model in hand. Several of the failure types look different once you ask what one unit earns.*

---

## Navigation

← **Previous:** [Day 6 — Reading the P&L](./day-06-reading-the-pnl.md)  
→ **Next:** [Day 8 — The Price of Being Wrong](./day-08-price-of-being-wrong.md)
