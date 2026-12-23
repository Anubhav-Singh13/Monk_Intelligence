# Day 11 — The Iceberg Budget

> **Today's one idea:** Building is only the visible part of an AI system's cost.
> **Reading time:** ~55 min · **Prereqs:** Day 7, Day 10
> **Primary source for today:** Sculley et al., "Hidden Technical Debt in Machine Learning Systems" (NIPS 2015)
> **Before you start:** Without looking, name Day 10's two clocks and say what each one tells you that the other can't.

## The hook (2–4 min)

A friend offers you a free puppy.

It really is free. Then come the vaccinations, the food, the bed, the bed after he eats the first bed, the insurance, and somebody to look after him every time you travel. In ten years you'll have spent thousands, and you'll have planned every holiday around a dog.

You may still want the puppy. But "free" was the price of *getting* him. It was never the price of *having* him.

AI pilots are puppies. They arrive cheaply, everyone wants to hold them, and nobody asks who'll be feeding them in year three.

## Building the intuition (10–15 min)

An invented company wants an assistant that reads incoming contracts and pulls out the key terms. The team presents its budget:

> *"£100,000 to build. £24,000 a year in model usage. It saves £240,000 a year."*

On those figures, it looks wonderful. Discounting three years at 10%, as on [Day 10](day-10-money-has-a-clock.md), gives a net present value of about **+£437,000**.

Now look below the waterline. First, the other things you pay for once:

| One-off cost | Why it exists | £ |
| --- | --- | --- |
| Build | The part everyone sees | 100,000 |
| Data preparation | Old contracts are scanned, mislabelled and in four formats | 25,000 |
| Integration | The results must reach the systems people already use | 30,000 |
| Rollout | Training, new procedures, a few weeks of confusion | 15,000 |
| **Total** | | **170,000** |

Then the things you pay for every year it's alive:

| Yearly cost | Why it exists | £ |
| --- | --- | --- |
| Model usage | The meter | 24,000 |
| Human review | Somebody checks the uncertain ones | 30,000 |
| Monitoring and evaluation | You need to know when quality slips | 20,000 |
| Upkeep | Models are retired, prompts break, contract formats change | 36,000 |
| Security and compliance | Audits, access reviews, records | 10,000 |
| User support | Questions, new starters, complaints | 15,000 |
| **Total** | | **135,000** |

Redo the sum. Each year brings £240,000 − £135,000 = £105,000. Over three years, discounted, that's worth about £261,000. Take away £170,000 and you have about **+£91,000**.

It's still a good project. It's also worth about **a fifth** of what the first slide claimed.

Over three years you'd spend £170,000 + 3 × £135,000 = **£575,000**. The £100,000 build is about **17%** of it. The iceberg is a tired metaphor because it keeps being accurate.

**Notice what fills the hidden part.** Very little of it is the model. It's data, plumbing, checking and people. These are precisely the things an architect knows about and a first budget tends to leave out.

## The formal picture (15–20 min)

**Total cost of ownership (TCO)** is everything you pay because you own the system, over its whole life:

```math
TCO = I + \sum_{t=1}^{T} O_t + X
```

Here $I$ is all one-off cost, $O_t$ is the cost of running it in year $t$, $T$ is the number of years you keep it, and $X$ is the cost of retiring it: moving data out, replacing it, ending contracts.

### What makes AI upkeep different

Ordinary software mostly keeps doing what it did yesterday. AI systems decay while nobody touches them:

| Cause | What happens | Who usually notices first |
| --- | --- | --- |
| **The world changes** | Inputs drift away from what you tested on | Customers |
| **The model changes** | Your provider retires or updates a version | Your evaluation suite, if you have one |
| **The surroundings change** | A source system alters a field | Nobody, for weeks |
| **Expectations rise** | "Good enough" at launch isn't good enough a year later | Sales |

So put a line in every AI budget for **re-evaluation when the model changes**. You don't control the timing of it. Your provider does.

### Fully loaded or avoidable?

At CAIO level, you'll have several products sharing one platform, and a harder question: *whose cost is that?*

Suppose a product earns £120,000 a year of benefit and has £70,000 of its own running costs. The shared AI platform costs £240,000 a year, divided equally among three products: £80,000 each.

| View | Calculation | Result |
| --- | --- | --- |
| **Fully loaded** | 120 − 70 − 80 | **−£30,000** |
| **Avoidable** | 120 − 70 | **+£50,000** |

Finance shows you the first line and suggests closing the product. Should you?

If you close it, the platform still costs £240,000. The other two products now carry £120,000 each, and the company is **£50,000 a year worse off**. Then one of *them* starts to look unprofitable, and gets closed as well.

Two rules keep you honest in both directions:

1. **To decide whether to stop one product,** count only the costs that would actually go away.
2. **To decide whether the platform deserves to exist,** require all products together to cover all of it. If every product is "worth keeping at the margin" but the total loses money, the platform is the problem.

Leaders get into trouble by using rule 1 for everything, because it makes every pet project look fine.

### The run-rate trap

Each launch adds a permanent cost. If your products resemble the contract assistant, five of them cost 5 × £135,000 = £675,000 a year just to *exist*. On a £1 million AI budget, **two-thirds is committed before you do anything new**.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1e40af, #b91c1c"}}}}%%
xychart-beta
    title "Share of a 1m yearly AI budget spent on running what you have"
    x-axis "Products in production" [1, 2, 3, 4, 5, 6, 7]
    y-axis "Percent of budget" 0 --> 100
    bar [13.5, 27, 40.5, 54, 67.5, 81, 94.5]
```

At seven products, innovation stops, and nobody ever decided to stop it. This is why **retiring things is a leadership job**. A portfolio without an exit route turns into a museum with a maintenance team.

```python
def npv(rate: float, one_off: float, yearly_net: float, years: int) -> float:
    return -one_off + sum(yearly_net / (1 + rate) ** t for t in range(1, years + 1))


BENEFIT = 240
first_slide = npv(0.10, one_off=100, yearly_net=BENEFIT - 24, years=3)
full_cost = npv(0.10, one_off=170, yearly_net=BENEFIT - 135, years=3)
tco = 170 + 3 * 135

print(f"First slide: {first_slide:.0f}k, full cost: {full_cost:.0f}k")
print(f"Three-year cost {tco}k, of which build {100 / tco:.0%}")
```

## Where it breaks / what it is not (5 min)

**"So we should buy, not build."** Buying moves the iceberg; it doesn't melt it. Integration, review, evaluation, security and support mostly remain yours. Exercise 3 compares the two properly.

**"Human review is temporary."** Perhaps. Ask for the date it ends, the quality level that ends it, and who decides. If there's no answer, budget for it permanently.

**"Upkeep is a fixed percentage of build cost."** You'll hear rules of thumb like this. They're fine for a first sketch and weak as evidence. AI upkeep follows how often the world and the model change, not what you spent building.

**"A bigger cost estimate will kill my project."** Some projects should die on a slide, where it's cheap. For the rest, a full budget protects *you*: the person who hid the yearly cost is the one who has to explain it in year two.

**"All of this can be known in advance."** It can't. Give ranges. Tomorrow you'll find out which of them deserves your attention.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "What's the run rate?" | "Mostly model usage, about £24,000." | "£135,000 a year, of which usage is £24,000. Review and upkeep are the largest parts. I expect review to halve once quality holds above target for two quarters, and I'll report on that." |
| **CFO:** "What happens if your model supplier puts prices up?" | "Prices are falling." | "A doubling adds £24,000 a year, or about 10% of the benefit. We'd still be positive. The bigger exposure is a forced model change, and we've budgeted for re-testing." |
| **Board:** "Can we get out of this?" | "We're confident we won't need to." | "Yes. Contracts and results are exportable, the notice period is 90 days, and I estimate £20,000 to exit." |
| **CEO:** "Can we do five more of these?" | "Yes, with more people." | "Each adds about £135,000 a year for as long as we keep it. Five more would absorb £675,000 annually. I'd rather do two and retire one." |

**The trade-off to master:** money spent on evaluation and tooling raises the fixed cost of your platform and lowers the running cost of every product on it. With one product it's extravagant. With ten it's essential. Your judgement about *how many products are really coming* decides whether a platform is an investment or an indulgence, and architects are inclined to assume that they're all coming.

## Try it yourself (10–15 min)

**Exercise 1: Retrieval.** Close the page. Explain why the contract assistant's value fell from £437,000 to £91,000. Then name four yearly costs other than model usage.

<details>
<summary>Hint</summary>

One group of costs was missing at the start, and another every year.
</details>

<details>
<summary>Worked solution</summary>

The first slide counted only the build and the model usage. It left out £70,000 of one-off work (data, integration, rollout) and £111,000 a year of running cost: human review, monitoring and evaluation, upkeep, security and compliance, and user support. Building is only the visible part. If you named only technical costs, you left out review and support, which cost £45,000 a year between them.
</details>

**Exercise 2: Direct application.** Build this in your workbook. An email-sorting system costs £40,000 to build, £12,000 to integrate and £8,000 for data labelling. Each year it needs £6,000 of usage, £18,000 of review, £9,000 of monitoring and £15,000 of upkeep. It saves £70,000 a year. Find the three-year TCO, the build's share of it, the payback and the NPV at 10%. Then recommend: go, stop or change?

<details>
<summary>Hint</summary>

The three-year discount factor at 10% is 0.909 + 0.826 + 0.751 = 2.487. Multiply the yearly net benefit by it.
</details>

<details>
<summary>Worked solution</summary>

- One-off: **£60,000**. Yearly: **£48,000**. Net benefit: £70,000 − £48,000 = **£22,000 a year**.
- Three-year TCO: £60,000 + £144,000 = **£204,000**. Build share: **about 20%**.
- Payback: £60,000 ÷ £22,000 = **about 2.7 years**.
- NPV: £22,000 × 2.487 − £60,000 = **about −£5,300**.

It narrowly fails. "Stop" is defensible, but "change" is better: review is the largest yearly cost. Halving it adds £9,000 a year, worth about £22,400 over three years, and moves NPV to about +£17,000. So: "Not as designed. I'd support it if a two-week test shows we can safely halve review."

The original budget would have said, "£40,000 to build, saves £70,000 a year." Payback in seven months!
</details>

**Exercise 3: Stretch.** A vendor offers a product equivalent to the contract assistant: £40,000 to set up and £110,000 a year. You'd still spend £30,000 a year on review, security and support. (a) Compare the three-year total with building. (b) What if the vendor raises its fee by 25% in year 3? (c) Name two reasons why you might still build, and one that sounds strategic but isn't.

<details>
<summary>Hint</summary>

Compare cost against cost, assuming the same benefit. Then ask what isn't the same.
</details>

<details>
<summary>Worked solution</summary>

(a) Buying: £40,000 + 3 × £140,000 = **£460,000**, against £575,000 to build. Buying is £115,000 cheaper.

(b) The rise adds £27,500, giving **£487,500**. That's still cheaper. But the fee is now higher for good, and leaving costs money, so look at years 4 and 5 before you sign.

(c) Good reasons: contract reading is what *your customers* pay you for, so owning it sets you apart; or the vendor can't meet a legal or data requirement. A weak reason dressed up as a strategic one: "It builds our AI capability." Ask, capability to do what, for whom, worth how much? If nobody can say, it's a training budget. That may be fine, but call it one. Day 28 takes this further.
</details>

**Exercise 4: Spaced callback (Day 6).** Suppose the company sells the contract assistant to customers for £240,000 a year. Which yearly costs belong in cost of revenue? What's the gross margin, and which line would you expect finance to argue about?

<details>
<summary>Hint</summary>

Which costs are part of delivering the service this month?
</details>

<details>
<summary>Worked solution</summary>

Usage (£24,000), human review (£30,000) and user support (£15,000) are clearly delivery: £69,000. Gross margin is (240 − 69) ÷ 240 = **about 71%**.

Monitoring is the debatable one. Watching the live service looks like delivery; evaluating a future model looks like development. If all £20,000 went into cost of revenue, the margin would be about 63%. Agree the split with finance once, write it down, and stick to it. A margin that moves because definitions moved is the quickest way to lose a CFO's trust.
</details>

**Transfer — apply it (all levels):**

> For a live or planned AI system, write: *"We budgeted ______ to build. Each year it will also need ______, ______ and ______, about ______ in total, and the person who pays for that is ______."* If the final blank is empty, you've found next year's argument early.

## Connect it back

You now have both sides of the case: an honest benefit from Days 7–10 and an honest cost from today. Together they make a model with perhaps a dozen inputs, nearly all of them estimates. You can't research a dozen numbers, and you don't need to. One or two of them decide everything, and tomorrow you'll find out which.

**The question you can now answer:** how can seven successful AI products bring a company's AI progress to a halt?

## Suggested readings for today

**Required if you have 15 extra minutes:** D. Sculley and colleagues, ["Hidden Technical Debt in Machine Learning Systems"](https://proceedings.neurips.cc/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf), *Advances in Neural Information Processing Systems 28* (2015). *Read the introduction, then find the figure of a whole ML system. It was written before language models, and you'll recognise nearly everything.*

**If you want the deep version:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), Chapter 8, "Costs and Expenses: No Hard-and-Fast Rules". *Useful background for the argument about where shared costs belong.*

---

## Navigation

← **Previous:** [Day 10 — Money Has a Clock](./day-10-money-has-a-clock.md)  
→ **Next:** [Day 12 — Which Assumption Can Sink You?](./day-12-which-assumption-can-sink-you.md)
