# Day 9 — Compared to What?

> **Today's one idea:** Value is the difference from what would have happened anyway.
> **Reading time:** ~70 min, or two sittings (stop before *Where it breaks*) · **Prereqs:** Day 8
> **Primary source for today:** Gertler et al., *Impact Evaluation in Practice* (2nd ed., 2016), Chapter 3, "Causal Inference and Counterfactuals"
> **Before you start:** Without looking, explain how a system that flags nothing could be 99% accurate, and why the cheapest system wasn't the most accurate.

## The hook (2–4 min)

The rooster crows, and the sun comes up. It has worked every single day. The rooster has excellent data.

You smile, but consider the last business case you read. "We launched the assistant in October. Sales rose in November." Perhaps the assistant did it. Perhaps it was November.

The rooster's mistake is a missing comparison. To claim the sunrise, he needs to know what the sun does on a morning when he sleeps in.

## Building the intuition (10–15 min)

An invented retailer gives sales staff an AI assistant in half of its regions. In those regions, the share of enquiries that become sales rises from 10% to **13%**.

They handle 10,000 enquiries a month, and each sale is worth £50 after costs. So the team reports:

> 3 percentage points × 10,000 = 300 extra sales × £50 = **£15,000 a month**

The assistant costs £6,000 a month to run. A clear win!

Then someone looks at the regions *without* the assistant. Over the same months, their rate rose from 10% to **12%**. There had been a product launch, and it was the busy season.

| | Before | After | Change |
| --- | --- | --- | --- |
| With the assistant | 10% | 13% | +3 points |
| Without it | 10% | 12% | +2 points |
| **Probably due to the assistant** | | | **+1 point** |

If the assistant regions would have risen by 2 points anyway, only 1 point belongs to the assistant:

> 1 point × 10,000 = 100 extra sales × £50 = **£5,000 a month**

Against a £6,000 running cost, the "clear win" **loses £1,000 a month**.

Nobody lied. Every number in the first report was correct. It just answered "What happened?" when the question was "What did *we* cause?"

**The quieter version.** An AI note-taker "saves each manager 30 minutes a day". Suppose that's true. What happens to the 30 minutes?

| Where the time goes | Is it money? |
| --- | --- |
| A planned hire is no longer needed | Yes, a cost avoided |
| Overtime falls | Yes, a cost removed |
| More customers are served, and they pay | Yes, extra revenue |
| Important work is done better | Real value, but hard to count |
| It disappears into the day | No |

Saved time is a **possibility**. It turns into money only when somebody makes a decision with it. That's Day 3 again, wearing a suit.

## The formal picture (10–15 min)

What would have happened without your change is the **counterfactual**. Value is measured against it:

```math
\text{impact} = Y_{\text{with}} - Y_{\text{without}}
```

Here $Y$ is the result you care about, for the same people over the same period, with and without the change. You can never observe both, because those people lived through only one version. So you need a stand-in, called a **baseline** or comparison group.

Stand-ins vary in quality:

| Method | How it works | Main weakness |
| --- | --- | --- |
| **Before and after** | Compare with last quarter | Gives you credit for seasons, launches and luck |
| **Volunteers against the rest** | Compare users with non-users | Keen people were probably already better |
| **Matched comparison** | Subtract the change in a similar group | The group may not be as similar as you hope |
| **Staggered rollout** | Launch in random order, compare early with late | Needs patience and planning |
| **Random assignment** | Toss a coin for who gets it | Strongest, but not always practical or fair |

The retailer used the third. Subtracting one change from the other is called **difference-in-differences**:

```math
\text{impact} \approx (13 - 10) - (12 - 10) = 1 \text{ point}
```

It relies on one assumption: without the assistant, both groups would have moved in parallel. Say that aloud whenever you use it.

```mermaid
flowchart TD
    C["Claimed benefit"] --> Q1{"Compared with<br/>a similar group?"}
    Q1 -- "No" --> W["Treat as a story,<br/>not a number"]
    Q1 -- "Yes" --> Q2{"Does it become<br/>cash or output?"}
    Q2 -- "Yes" --> H["Hard benefit<br/>put it in the case"]
    Q2 -- "Not yet" --> S["Soft benefit<br/>report separately, and say<br/>what decision would convert it"]
    classDef good fill:#dcfce7,stroke:#166534,color:#14532d
    classDef soft fill:#fef3c7,stroke:#92400e,color:#78350f
    classDef bad fill:#fee2e2,stroke:#991b1b,color:#7f1d1d
    class H good
    class S soft
    class W bad
```

The cheapest time to get a good baseline is **before launch**. Record the old numbers, and keep one group waiting. A week after everyone has it, the chance has gone.

## Going deeper: is the pilot big enough to prove anything? (10–15 min)

The retailer's assistant raised conversion by about 1 point, from 10% to 11%. How many enquiries do you need to be reasonably sure that's not luck?

A widely used rule of thumb for comparing two groups is:

```math
n \approx \frac{16 \, p (1 - p)}{\Delta^2}
```

Here $n$ is the number of cases **in each group**, $p$ is the average rate, and $\Delta$ is the smallest difference you want to detect. (The 16 gives you an 80% chance of spotting a real effect of that size, at the usual 5% significance level.)

| Real improvement | Needed in each group |
| --- | --- |
| 10% → 12% | about 3,900 |
| 10% → 11% | about **15,000** |

**Halving the effect quadruples the sample.** This is the most useful fact about pilots, and few people in the room will know it. With 10,000 enquiries a month split in two, detecting one point takes about three months. A four-week pilot can't do it, however well it's run.

So decide the smallest effect *worth having* (from the running cost), work out the sample, and see if the pilot is feasible **before** you promise a date. If it isn't, you can:

- run it longer or in more places;
- measure something that moves more, such as time per task;
- or accept that you're testing usability and not value, and say so.

One caution: enquiries handled by the same salesperson aren't independent. If only 20 people are in the pilot, you have something closer to 20 observations than 10,000. Ask a statistician early. It's a cheap conversation.

### The benefits register

At portfolio level, honesty needs bookkeeping. Keep one table, agreed with finance:

| Claim | Owner | Baseline | Method | Hard or soft | Claimed a month | Finance accepts |
| --- | --- | --- | --- | --- | --- | --- |
| Sales assistant: 100 sales | Sales ops | Regions without it | Matched comparison | Hard | £5,000 | £5,000 |
| New website: 150 sales | Marketing | Last quarter | Before and after | Hard | £7,500 | Under review |
| Pricing tool: 120 sales | Finance | Random split | Experiment | Hard | £6,000 | £6,000 |

The claims add up to 370 extra sales. If the company sold only 250 more than the market trend explains, then 120 are being counted twice. The register shows you where to look: the claim with the weakest method, which here is the website. **The total has to reconcile with reality.** Once your colleagues know that it will, claims get more careful by themselves.

## Where it breaks / what it is not (3–5 min)

**"Without the change, things stay as they are."** The world moves without you. Sometimes it declines: if everyone else's sales fell 5% and yours were flat, you may have created real value that a before-and-after chart hides completely.

**"A small pilot can't have a control group."** Often it can. If you have 20 users to start, pick 20 at random from 40 candidates. Small groups give noisy answers, so treat them as evidence and not proof.

**"Our pilot users were the enthusiasts, and they loved it."** Then you've measured enthusiasts. Results usually shrink with a wider audience.

**"Being this strict will kill every project."** It kills weak claims. A smaller number that survives the CFO's first question is worth more than a large one that doesn't. When a claim collapses, the rest of your case tends to go with it.

**"The baseline is doing nothing."** Sometimes the fair comparison is a cheaper fix. Exercise 4 tries one.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "How do I know the AI caused this?" | "Results improved right after launch." | "I don't, fully. Similar regions improved by two points without it, so I'm claiming one. We'll know better in March, when the last regions get it, in random order." |
| **CEO:** "The vendor says 40% productivity gains." | "Let's run a pilot." | "Measured against what, and for whom? In our test, new staff gained a lot and experienced staff almost nothing. Most of our staff are experienced." |

**Gains are rarely even.** An average can hide a large gain for some people and a loss for others. Always ask to see results by experience, region and case type. It can turn a disappointing rollout into a well-targeted one: give it to the new starters.

**Double counting.** At portfolio level, three teams may each claim the same improvement. The pricing team, the sales assistant and the new website all "raised conversion by two points", and conversion rose by three in total. Keep one benefits register with finance. Every claim gets an owner, a baseline and a hard or soft label, and the total must reconcile with the company's actual results.

**When you can't measure cleanly.** Sometimes there's no comparison group, as with a company-wide launch or a one-off event. Don't pretend. Say what you'd expect to see if the AI worked and what you'd expect if it didn't, then look for the difference. If effects appear only in the tasks the tool touches and only after people start using it, that's decent evidence. State your confidence in words, and don't put a decimal point on it.

**The incentive problem.** People who ran the project will be measuring the project. Agree the metric, the baseline and the review date with finance before launch, and let somebody else do the sums.

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. Explain the rooster's mistake, then explain how £15,000 became £5,000.

<details>
<summary>Hint</summary>

What happened in the regions without the assistant?
</details>

<details>
<summary>Worked solution</summary>

The rooster never compared mornings with and without his crowing. The retailer counted the full 3-point rise, but similar regions without the assistant rose by 2 points in the same period. Only the extra 1 point can reasonably be credited, so 100 sales and not 300. Value is the difference from what would have happened anyway.
</details>

**Exercise 2: Direct application.** A warehouse introduces an AI packing checker. Packing errors fall from 8% to 5% of orders. A similar warehouse without it goes from 8% to 6%. The first handles 20,000 orders a month, each error costs £15, and the checker costs £2,000 a month. Calculate the claimed benefit, the likely benefit and the net. Then write the two sentences you'd say to a CFO, including the assumption.

<details>
<summary>Hint</summary>

Errors in the comparison warehouse fell too. By how much?
</details>

<details>
<summary>Worked solution</summary>

- **Claimed:** 3 points × 20,000 = 600 errors × £15 = **£9,000 a month**
- **Likely:** 1 point × 20,000 = 200 errors × £15 = **£3,000 a month**
- **Net:** £3,000 − £2,000 = **£1,000 a month**

"Errors fell by three points, but our other warehouse improved by two without the system, so I credit it with one point, worth about £3,000 a month against a cost of £2,000. That assumes the two warehouses would have improved at the same rate, so I'd like to test it at a third site before we commit further."

At £1,000 net, the case is thin. Saying so yourself is how you earn trust for the next one.
</details>

**Exercise 3: Stretch.** A writing tool saves 40 staff half an hour a day each. At £20 an hour over 20 working days, the vendor claims savings of £8,000 a month. The department was about to hire one more person at £3,000 a month and now won't. What number goes in the business case?

<details>
<summary>Hint</summary>

Sort the £8,000 into hard and soft.
</details>

<details>
<summary>Worked solution</summary>

The sum is right: 40 × 0.5 × 20 × £20 = £8,000 of *time*. But the staff are still paid the same, so most of it isn't cash.

Put **£3,000 a month** in the case as a hard benefit, provided the manager confirms in writing that the hire is cancelled. Report the remaining time separately: "about £5,000 a month of freed capacity, not counted."

Then ask the manager, "What will you do with the rest?" If they commit to something specific, such as clearing a backlog or taking on a new client, part of it can move into the hard column.
</details>

**Exercise 4: Spaced callback (Day 4).** An AI system for prioritising repairs brings in £5,000 a month and costs £2,000. A simple rule in a spreadsheet would bring in £4,000 and cost £200. The AI team says, "We deliver £3,000 net." What is the AI really worth, and how does the 200-dish menu apply?

<details>
<summary>Hint</summary>

Compare the AI with the best alternative, not with nothing.
</details>

<details>
<summary>Worked solution</summary>

- AI: £5,000 − £2,000 = **£3,000 net**
- Rule: £4,000 − £200 = **£3,800 net**

Compared with nothing, the AI is worth £3,000. Compared with the rule, it adds £1,000 of benefit for £1,800 of extra cost, so it's **£800 a month worse**.

From Day 4: a team at full capacity can only swap. Building the AI also means *not* building something else. The spreadsheet rule frees the team for a problem where AI has a real edge. Recommending "no AI here" is one of the most convincing things an AI leader can do.
</details>

**Exercise 5: CFO challenge.** A vendor's four-week pilot covers 1,500 invoices in each group. Errors are 4.1% without the tool and 3.3% with it. "A 20% reduction in errors!" says the vendor. (a) Roughly how many invoices per group would you need to detect a fall from 4% to 3%? (b) The margin of error on the pilot's difference is about ±1.4 points. What did it show? (c) What do you tell the CFO?

<details>
<summary>Hint</summary>

(a) Use p = 3.5% and Δ = 1 point. (b) The measured difference is 0.8 points. What's the range?
</details>

<details>
<summary>Worked solution</summary>

(a) 16 × 0.035 × 0.965 ÷ 0.01² ≈ **5,400 per group**. The pilot had 1,500.

(b) The true effect could plausibly be anywhere from about 2.2 points better to **0.6 points worse**. The pilot is consistent with a great tool, a useless one, or a slightly harmful one.

(c) "The result is encouraging and proves nothing yet. The pilot was about a quarter of the size it needed to be. At 1,500 invoices a month per group, we need roughly three and a half months in total. I suggest we extend it on the same terms, and agree now that we'll buy if errors fall by at least a point."

Don't say "The tool doesn't work." Failing to prove an effect isn't proof that there's none. And note who chose the pilot's length. It's worth deciding that yourself next time.
</details>

**Transfer — apply it (all levels):**

> Take a benefit your team has claimed. Write: *"We said ______. Without us, ______ would probably have happened anyway, so the difference is about ______."* If you can't fill in the middle, write down who or what could still act as a comparison.

## Connect it back

You now have an honest benefit: priced by unit, adjusted for errors, and compared with what would have happened anyway. It's smaller than the one you started with, and far harder to knock down. But we've been treating a pound next month and a pound in three years as the same thing. They aren't, and tomorrow we give money a clock.

**The question you can now answer:** how can every number in a business case be correct and the conclusion still be wrong?

## Suggested readings for today

**Required if you have 15 extra minutes:** Paul Gertler, Sebastian Martinez, Patrick Premand, Laura Rawlings and Christel Vermeersch, *Impact Evaluation in Practice* (2nd ed., World Bank, 2016), Chapter 3, "Causal Inference and Counterfactuals". Free online from the [World Bank](https://doi.org/10.1596/978-1-4648-0779-4). *Read the part on "counterfeit" estimates: before-and-after and volunteers-against-the-rest are the two traps in today's table. Its examples come from public programmes, and they carry over well.*

**If you want the deep version:** the same book's chapter on difference-in-differences. *It covers the method the retailer used, including how to check whether two groups were moving in parallel.*

---

## Navigation

← **Previous:** [Day 8 — The Price of Being Wrong](./day-08-price-of-being-wrong.md)  
→ **Next:** [Day 10 — Money Has a Clock](./day-10-money-has-a-clock.md)
