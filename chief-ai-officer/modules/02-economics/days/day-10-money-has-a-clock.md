# Day 10 — Money Has a Clock

> **Today's one idea:** When cash arrives matters as well as how much.
> **Reading time:** ~70 min, or two sittings (stop before *Where it breaks*) · **Prereqs:** Day 6, Day 9
> **Primary source for today:** Andrew Lo, *15.401 Finance Theory I* (MIT OpenCourseWare, Fall 2008), "Present Value Relations", Parts I and II
> **Before you start:** Without looking, explain how the retailer's £15,000 benefit became £5,000. What was the missing comparison?

## The hook (2–4 min)

A trustworthy friend offers you a choice: **£1,000 today, or £1,000 in three years.**

You take it today, of course. Now they sweeten the later offer. £1,100 in three years? £1,300? £2,000? Somewhere you hesitate. That point of hesitation is personal, but everyone has one.

You've just done finance. You've put an exchange rate between *now* and *later*. Today's money can be used, invested or kept for emergencies. Later money can't, and it might never arrive.

Every AI project offers this trade: certain money now for uncertain money later.

## Building the intuition (10–15 min)

You have £100,000 and two proposals. The figures are net benefits in thousands of pounds, after running costs.

| Year | Project Quick | Project Slow |
| --- | --- | --- |
| Today | −100 | −100 |
| 1 | 60 | 20 |
| 2 | 60 | 60 |
| 3 | 0 | 90 |
| **Simple total** | **+20** | **+70** |

**First clock: when do I get my money back?**

- Quick returns 60 in year 1 and needs 40 of year 2's 60. That's about **1.7 years**.
- Slow has returned 80 after two years and needs 20 of year 3's 90. That's about **2.2 years**.

On this clock, Quick wins. But the clock stops as soon as you're repaid. It never notices that Quick then dies while Slow is just getting going.

**Second clock: what is each future payment worth today?**

Suppose your company could earn 10% a year on other uses of its money. Then £100 today could become £110 in a year. Turn that round: £110 in a year is worth £100 today, and £100 in a year is worth about £91.

So shrink each future payment by 10% for every year you wait:

| Year | Quick | Worth today | Slow | Worth today |
| --- | --- | --- | --- | --- |
| 1 | 60 | 54.5 | 20 | 18.2 |
| 2 | 60 | 49.6 | 60 | 49.6 |
| 3 | 0 | 0 | 90 | 67.6 |
| **Total worth today** | | **104.1** | | **135.4** |
| Less the 100 spent | | **+4.1** | | **+35.4** |

Quick's comfortable-looking +20 shrinks to about +4. Slow, even after its late money is marked down, is worth far more.

**The two clocks disagree, and both are telling the truth.** The first is about safety: how long are we exposed? The second is about worth: are we better off?

**Now for the thing that happens to real AI projects.** Slow is delayed by a year. The benefits are the same, just later: 0, 20, 60, 90. Predict the damage.

Its value falls from +35.4 to **+23.1**. That's £12,300 gone. No cost overran and no benefit was lost; the only thing that changed was the calendar.

## The formal picture (10–15 min)

**Payback period:** the time until cumulative cash returns to zero. You met the steady version on [Day 5](../../01-intuition/days/day-05-weather-report-or-flight-plan.md).

**Present value** is what a future payment is worth today:

```math
PV = \frac{CF_t}{(1 + r)^t}
```

Here $CF_t$ is the cash flow arriving in year $t$, and $r$ is the **discount rate**, the yearly return the company requires. At 10%, your friend's £1,000 in three years is worth £1,000 ÷ 1.1³ ≈ **£751** today.

**Net present value (NPV)** adds up every year, including today's spending, which is negative:

```math
NPV = \sum_{t=0}^{T} \frac{CF_t}{(1 + r)^t}
```

Here $T$ is the last year you count. If NPV is above zero, the project beats the company's required return *if the estimates hold*.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1e40af, #b91c1c"}}}}%%
xychart-beta
    title "Project Slow: cumulative cash (thousands of pounds)"
    x-axis ["Today", "Year 1", "Year 2", "Year 3"]
    y-axis "Cumulative cash" -100 --> 80
    line [-100, -80, -20, 70]
```

This shape is worth drawing for every project. How deep it goes tells you **how much money you must be able to find**. Where it crosses zero is payback. How high it ends is the prize, before discounting.

```python
def npv(rate: float, cash_flows: list[float]) -> float:
    return sum(cf / (1 + rate) ** year for year, cf in enumerate(cash_flows))


def payback_years(cash_flows: list[float]) -> float | None:
    total = 0.0
    for year, cf in enumerate(cash_flows):
        if total < 0 <= total + cf:
            return year - 1 + (-total / cf)
        total += cf
    return None


projects = {
    "Quick": [-100, 60, 60, 0],
    "Slow": [-100, 20, 60, 90],
    "Slow, a year late": [-100, 0, 20, 60, 90],
}
for name, flows in projects.items():
    print(f"{name}: NPV {npv(0.10, flows):.1f}, payback {payback_years(flows):.1f} years")
```

In a spreadsheet, watch out for one thing: in Excel, `NPV()` assumes the first value arrives a year from now. Keep today's spending outside it: `=-100 + NPV(10%, B2:D2)`.

## Going deeper: too many good projects (10–15 min)

NPV tells you whether one project is worth doing. Leadership's usual problem is different: ten are worth doing, and there's money for three.

### When money is short

You have £200,000. Four projects all have positive NPVs (£000):

| Project | Cost | NPV | NPV per £1 spent |
| --- | --- | --- | --- |
| A | 200 | **60** | 0.30 |
| B | 100 | 40 | **0.40** |
| C | 100 | 35 | 0.35 |
| D | 50 | 10 | 0.20 |

A has the highest NPV, and it would use up everything. B and C together cost the same and bring **75**. So rank by value per pound, called the **profitability index**, and not by value alone:

```math
PI = \frac{NPV}{\text{initial investment}}
```

It's Day 7's rule again: maximise the return on whatever is scarce. Check it honestly, though. Often the scarce thing isn't money but **senior engineers**, or the one operations manager everyone needs. Then rank by value per engineer-month.

### When projects last different lengths

Project P is worth £30,000 over two years. Project Q is worth £45,000 over four. Q looks better. But if you could do another P after the first, the fair comparison is value *per year*. Spread each NPV evenly over its life at 10%:

| | NPV | Years | Equivalent per year |
| --- | --- | --- | --- |
| **P** | £30,000 | 2 | **£17,300** |
| Q | £45,000 | 4 | £14,200 |

This **equivalent annual value** is NPV divided by the discount factor for that many years (1.736 for two, 3.170 for four). P wins, *provided* there's a second P. That's a real question in AI, where short projects also leave you free to change direction as models improve.

### What the ranking can't see

Three things sit outside the formula, and you should raise them yourself:

1. **Dependencies.** If C only works after B's data clean-up, they're one project.
2. **Correlation.** Five bets that all rely on one supplier, or on one department changing its habits, can fail together.
3. **Must-dos.** Security and legal work has no NPV worth calculating. Take it off the top, then rank what's left.

## Where it breaks / what it is not (3–5 min)

**"I'll choose the discount rate."** Ask finance. Most companies have one, and using theirs removes an argument. If you use your own, someone will question it, and you'll spend the meeting there.

**"A precise NPV is an accurate NPV."** An NPV of £35,387 built on guesses is a guess with decimals. Round it, and give a range. Day 12 shows which guess to worry about.

**"Risky project, so raise the discount rate."** Companies do this, but it buries the risk inside one number. It's often clearer to show what happens if adoption is half what you expect, or six months late.

**"We've already spent £40,000, so we have to finish."** Money already spent is gone whichever way you decide. It's a **sunk cost**. Only future costs and future benefits count. Exercise 3 has one.

**"Payback is for amateurs."** It ignores later value, but it answers a fair question about exposure. In a field where models and rivals change every few months, "how long until we're safe?" is a sensible thing to ask. Bring both.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "What's the return?" | "NPV of £35,387." | "About £35,000 over three years at your 10% rate, with payback a little after two years. Most of the value arrives in year three, so I'd worry about delay more than about cost." |
| **CFO:** "What if we need 20%?" | "The project still has merit." | "Slow is then worth about £10,000, and Quick loses about £8,000. At 30% neither one works." |

**The rate decides more than you'd think.** Here are both projects at three rates:

| Discount rate | Quick | Slow |
| --- | --- | --- |
| 10% | +£4,000 | +£35,000 |
| 20% | −£8,000 | +£10,000 |
| 30% | −£18,000 | −£8,000 |

A high required return favours quick, small wins and quietly kills anything whose benefits come late. That's most platform and transformation work. If your company insists on 30% for everything, it has chosen a strategy, perhaps without noticing.

**How far ahead can you see?** Three years is a long time in AI. Before counting year-three benefits, ask: will this model still be available, will a rival's off-the-shelf product do the same thing, and will customers still pay extra? A fair approach is to count three years for benefits that rest on your own data or process, and fewer for benefits that rest on a feature anyone could buy.

**What NPV leaves out.** Some projects open doors: a clean data set, a trained team, a tested platform. You can't always price that, but don't wave it through as "strategic value" either. Name the door, say what going through it would be worth and what else it would need, then ask, "Would we pay £X for this option alone?" If nobody would, it isn't worth £X.

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. Name the two clocks, say what question each answers, and explain how they could disagree about Quick and Slow.

<details>
<summary>Hint</summary>

One stops when you're repaid.
</details>

<details>
<summary>Worked solution</summary>

Payback asks, "How long until we get our money back?" Net present value asks, "Counting all the money, and marking down what comes later, are we better off?" Quick repays sooner, so it wins on payback. Slow earns much more after payback, which payback ignores, so it wins on NPV. If you said NPV "adds up the profits", you missed the discounting: later money counts for less.
</details>

**Exercise 2: Direct application.** In your workbook, evaluate this project at a 10% rate: £50,000 today, then net benefits of £15,000, £25,000 and £30,000. Find the payback and NPV. Then write the money line of a recommendation in one or two sentences, without the term "NPV".

<details>
<summary>Hint</summary>

After two years you've recovered £40,000. How much of year 3 do you need?
</details>

<details>
<summary>Worked solution</summary>

- **Payback:** £10,000 ÷ £30,000 = 0.33, so about **2.3 years**
- **Worth today:** £13,636 + £20,661 + £22,539 = £56,837
- **NPV:** about **+£6,800**

"We'd spend £50,000 now and have it back in a little over two years. Over three years, it beats the 10% return we require by about £7,000 in today's money, which is a thin margin."

"Thin" matters. A case that only just clears the bar should be presented as one.
</details>

**Exercise 3: Stretch.** (a) Take the project in Exercise 2. Which hurts more: all benefits arriving a year late, or year 3 coming in at £20,000 instead of £30,000? (b) A different project has used £40,000 and needs £30,000 more to finish. Its future benefits are worth £25,000 today. A director says, "We can't waste £40,000." What do you recommend?

<details>
<summary>Hint</summary>

(a) Calculate both. (b) Cross out the money you can't get back.
</details>

<details>
<summary>Worked solution</summary>

(a) A year late: £0 + £12,397 + £18,783 + £20,490 = £51,670, so NPV is about **+£1,700**. Weaker year 3: £13,636 + £20,661 + £15,026 = £49,323, so NPV is about **−£700**. The weaker third year hurts slightly more, but each on its own nearly wipes out the case. If both happened, it would clearly fail.

(b) Stop. From today, you'd pay £30,000 to get £25,000. The £40,000 is spent either way. You might say, "The £40,000 is gone whatever we choose. The decision is whether to spend another £30,000 to get £25,000 back." Then add what was learned, and whether any part can be reused, so that stopping doesn't sound like blame.
</details>

**Exercise 4: Spaced callback (Day 5).** On Day 5 you asked for £30,000 to extend a support assistant that would bring in £8,000 a month and cost £3,000 to run, with payback in six months. Now be realistic: for the first four months, while the new team learns, you pay the running cost and get no benefit. What are the most cash you'll have out at once and the new payback? Rewrite the money line.

<details>
<summary>Hint</summary>

Add four months of running cost to the £30,000. Then recover the total at £5,000 a month.
</details>

<details>
<summary>Worked solution</summary>

- Deepest point: £30,000 + 4 × £3,000 = **£42,000**
- Recovery: £42,000 ÷ £5,000 = 8.4 months, after the first 4, so about **12.4 months**

"We'd have up to £42,000 committed by month four, and be repaid in about a year." That's twice the original six months, from one realistic assumption about learning time.

The Day 5 recommendation may still be right. But you want to find this yourself rather than have the CFO find it for you.
</details>

**Exercise 5: CFO challenge.** You have £300,000. Costs and NPVs in £000, with the senior engineers each project needs:

| Project | Cost | NPV | Engineers |
| --- | --- | --- | --- |
| W | 180 | 63 | 6 |
| X | 120 | 48 | 5 |
| Y | 150 | 45 | 4 |
| Z | 60 | 27 | 2 |
| V | 90 | 18 | 3 |

(a) Pick projects by profitability index, highest first, until the money runs out. (b) Can you beat that? (c) You have only 9 senior engineers. Now what? (d) What would you tell the CFO about the engineers?

<details>
<summary>Hint</summary>

The index is a good guide, not a guarantee, when projects come in lumps. For (b), try combinations that spend everything.
</details>

<details>
<summary>Worked solution</summary>

(a) The indexes are Z 0.45, X 0.40, W 0.35, Y 0.30, V 0.20. Take Z and X (£180,000). W and Y no longer fit, but V does. Total: £270,000, **NPV 93**.

(b) Yes: **W + X** costs exactly £300,000, for an **NPV of 111**. Projects can't be bought in fractions, so check the combinations.

(c) W + X needs 11 engineers. The best combination within 9 is **X + Y**: £270,000, 9 engineers, **NPV 93**.

(d) "Our limit is people, not money. Two more senior engineers would let us run W and X, worth £18,000 more, *and* spend £30,000 more doing it. £18,000 probably won't justify two hires for one round of projects, but if we face this every year, it might." Knowing the *value of removing a constraint* is one of the most useful numbers a leader can bring.
</details>

**Transfer — apply it (all levels):**

> Take a project you know. Sketch its cumulative cash line, then write: *"At its deepest we'd have about ______ out, in month ______, and we'd be back to zero around ______."* If you've never seen this line drawn for your project, draw it before someone asks.

## Connect it back

You've gone from one lemonade to a full project timeline: what's left after delivery, what one case costs, what mistakes cost, what you really caused, and when the money arrives. The benefit side is in good shape. The cost side still has a hole in it. We've written "£100,000 today" as if building were the whole bill. Tomorrow we look below the waterline.

**The question you can now answer:** how can a project lose £12,300 of value without spending an extra pound?

## Suggested readings for today

**Required if you have 15 extra minutes:** Andrew Lo, *15.401 Finance Theory I*, ["Present Value Relations"](https://ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/pages/video-lectures-and-slides/present-value-relations), Part I (MIT OpenCourseWare, Fall 2008). *He defines an asset as a sequence of cash flows, which makes today's formula feel inevitable. Watch the first 15 minutes; Part II goes on to net present value.*

**If you want the deep version:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), the part on return on investment. *It explains how managers use payback and net present value in real budget discussions.*

---

## Navigation

← **Previous:** [Day 9 — Compared to What?](./day-09-compared-to-what.md)  
→ **Next:** [Day 11 — The Iceberg Budget](./day-11-iceberg-budget.md)
