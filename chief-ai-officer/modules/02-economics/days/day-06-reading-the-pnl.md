# Day 6 — Reading the P&L

> **Today's one idea:** Gross margin shows what is left to run and grow the business.
> **Reading time:** ~70 min, or two sittings (stop before *Where it breaks*) · **Prereqs:** Day 1
> **Primary source for today:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), Chapter 6, "Cracking the Code of the Income Statement"
> **Before you start:** Without looking, name the five parts that turn an update into a recommendation.

## The hook (2–4 min)

Two bakeries on the same street each take £1,000 a day.

The first sells bread. Flour, yeast and energy cost £300. The second sells gold-leaf cakes. Ingredients cost £800.

Both owners tell friends, "We're a thousand-pound-a-day business." But one has £700 left to pay staff, rent and herself. The other has £200. Same sales, completely different lives.

Which bakery could afford to hire someone? Which could survive a slow week? You answered without any accounting. You looked past the sales to **what was left after making the thing**.

## Building the intuition (10–15 min)

Think of a company's money as water running down a series of steps. Revenue pours in at the top. At each step some is drawn off. Whatever reaches the bottom is profit.

The *order* of the steps matters. First comes the cost of delivering what customers bought. Next comes the cost of running and growing the company.

Here is an invented software company for one month, in thousands of pounds:

| Step | £000 | Running total |
| --- | --- | --- |
| **Revenue** | 1,000 | 1,000 |
| Hosting | −80 | |
| AI usage by customers | −120 | |
| Customer support | −100 | |
| **Left after delivering** | | **700** |
| Engineering and product | −300 | |
| Sales and marketing | −250 | |
| Finance, HR, offices | −100 | |
| **Left at the bottom** | | **50** |

Out of every £1 that comes in, 70p survives delivery. That 70p has to pay for everything the company does to have a future.

**Now let it grow.** Next year revenue is up 50%, to 1,500. Hosting and support grow in line. The team also ships popular AI features, and AI usage *triples*. The cost of running the company rises modestly, from 650 to 780.

Predict: does profit rise by more or less than 50%?

| £000 | Today | AI usage triples | AI usage grows with revenue |
| --- | --- | --- | --- |
| Revenue | 1,000 | 1,500 | 1,500 |
| Hosting | 80 | 120 | 120 |
| AI usage | 120 | 360 | 180 |
| Support | 100 | 150 | 150 |
| **Left after delivering** | **700** | **870** | **1,050** |
| As a share of revenue | 70% | 58% | 70% |
| Running the company | 650 | 780 | 780 |
| **Left at the bottom** | **50** | **90** | **270** |

Same customers, same revenue, same salaries. One line, the lemonade meter from [Day 1](../../01-intuition/days/day-01-lemonade-stand-with-a-meter.md), decided whether the company had £90,000 or £270,000 left.

This is why a CFO's eyes go to an AI product's delivery costs before anything else. They aren't being negative. They're checking how much water reaches the next step.

## The formal picture (10–15 min)

The page is called an **income statement** or **profit and loss statement (P&L)**. The names for its steps:

| Name | What it means | Example |
| --- | --- | --- |
| **Revenue** | What customers paid for delivered products or services in the period | 1,000 |
| **Cost of revenue** (also COGS) | The cost of delivering what they bought | 300 |
| **Gross profit** | Revenue − cost of revenue | 700 |
| **Gross margin** | Gross profit ÷ revenue | 70% |
| **Operating expenses** | The cost of building, selling and running the company | 650 |
| **Operating profit** | Gross profit − operating expenses | 50 |

```math
\text{gross margin} = \frac{R - C}{R}
```

Here $R$ is revenue and $C$ is cost of revenue.

```mermaid
sankey-beta

Revenue,Cost of revenue,300
Revenue,Gross profit,700
Cost of revenue,Hosting,80
Cost of revenue,AI usage,120
Cost of revenue,Support,100
Gross profit,Engineering and product,300
Gross profit,Sales and marketing,250
Gross profit,General and admin,100
Gross profit,Operating profit,50
```

**Where do AI costs go?** The same model provider's bill can belong in two places:

| AI cost | Usual place | Why |
| --- | --- | --- |
| Model usage when customers use the product | Cost of revenue | It's part of delivering what they bought |
| Experiments, evaluation, prototypes | Operating expenses | It's part of building the future |
| Staff who check outputs before customers get them | Cost of revenue | Without them, nothing is delivered |

That third row catches people out. If humans quietly repair your AI's output, their time is a delivery cost, and leaving it out makes the margin look better than it is.

Classification follows accounting rules and company policy, so your finance team has the final word. Your job is to make sure they know what each cost is *for*.

## Going deeper: why did we miss the budget? (10–15 min)

Once a month, somebody will show you a table like this one (£000), and look at you:

| | Budget | Actual | Difference |
| --- | --- | --- | --- |
| Revenue | 1,000 | 1,050 | +50 |
| Hosting | 80 | 82 | +2 |
| **AI usage** | **120** | **190** | **+70** |
| Support | 100 | 103 | +3 |
| **Gross profit** | **700** | **675** | **−25** |
| Gross margin | 70% | 64% | |

Revenue *beat* the plan and gross profit fell. "AI cost more than expected" is true and useless. The question is whether you used **more** of it or paid **more for each use**, because those have different causes, owners and cures.

You need two more facts: the budget assumed 3.0 million requests at 4p, and the actual was 3.8 million at 5p.

```math
\text{volume effect} = (Q_a - Q_b) \times P_b \qquad \text{rate effect} = (P_a - P_b) \times Q_a
```

Here $Q$ is the number of requests, $P$ is the cost per request, and the small letters mean *actual* and *budget*.

- **Volume effect:** 0.8 million more requests × 4p = **£32,000**
- **Rate effect:** 1p more each × 3.8 million = **£38,000**

Together they make the £70,000. Now each half can be investigated:

- **Volume:** revenue grew 5%, but requests grew 27%. Either customers use it more without paying more (a pricing question), or something is calling the model needlessly (an engineering question).
- **Rate:** the price list didn't change, so each request got bigger. Perhaps a release doubled the instructions sent with every call. Someone made a £38,000-a-month decision in a code review.

**Then look ahead.** If usage per customer grows by 10% each quarter while prices stay flat, AI usage climbs from 12% of revenue to 12% × 1.1⁴ ≈ 17.6% in a year. Gross margin slides from 70% to about **64%** with nobody making a mistake. Show finance that slide *before* it happens, with the pricing or design decision that would stop it.

## Where it breaks / what it is not (3–5 min)

**"Gross margin is a percentage, so higher is always better."** You pay salaries with pounds, not percentages. A product that adds £40,000 of gross profit at a lower margin may still be worth having. Exercise 3 works through one.

**"We moved AI cost into R&D and the margin improved."** The label changed and the company didn't. The same cash left the building. When comparing two companies' margins, first check that they put the same things in the same place.

**"Profit means cash in the bank."** Not necessarily. A sale may be recorded before the customer pays. Day 10 deals with timing.

**"The numbers are facts."** Some are. Others depend on estimates, such as how long an asset will last or which period a sale belongs to. Asking "What's the assumption behind this line?" is a normal question, not an accusation.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "Why is our margin falling?" | "AI is expensive right now." | "AI usage went from 12% to 24% of revenue. About a third of that is one feature used by 5% of customers. Repricing it recovers most of the gap." |
| **Investor:** "What's your long-term gross margin?" | "We expect costs to fall." | "70% today, and 58% if AI usage triples while revenue grows by half. Keeping usage in line with revenue, through routing and usage tiers, holds it at 70%. Here are the assumptions." |

(12% is £120,000 of £1 million, and 24% is £360,000 of £1.5 million: the two columns in today's table.)

**Growth can cost margin and still be right.** Judge an AI feature on what it does to total gross profit *over time*, including customers it keeps. If a feature costs 3 points of margin and prevents cancellations worth more, defend it. But bring the retention evidence, with a comparison group, because "it helps retention" is the most overused sentence in software.

**Read the P&L for the question behind the question.** When a CFO asks about AI cost, they may be asking: is this predictable, who controls it, and will it surprise me at year end? Give them a forecast, a named owner and a monthly alert level. Predictability often matters to them more than the amount. A cost of £360,000 that you forecast is a line in a budget. A cost of £250,000 that you didn't is a crisis.

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. Draw the steps from revenue to operating profit, naming each. Then say today's idea in one sentence.

<details>
<summary>Hint</summary>

Two subtractions, two results.
</details>

<details>
<summary>Worked solution</summary>

Revenue − cost of revenue = gross profit. Gross profit − operating expenses = operating profit. Gross margin is gross profit ÷ revenue, and it shows how much of each pound is left to run and grow the business. If you went straight from revenue to profit, you skipped the step that tells you whether growth will help.
</details>

**Exercise 2: Direct application.** In a new workbook tab, turn this jumbled list (£000 a month) into a P&L, with gross margin and operating profit. Then write one sentence to the chief executive.

Revenue 400 · engineers 110 · hosting 30 · sales team 70 · model usage by customers 50 · office and finance 45 · support staff 40 · model usage for internal experiments 15

<details>
<summary>Hint</summary>

For each cost, ask: "If we delivered nothing this month, would we still pay this?" It's a rough test, but it sorts most of the list.
</details>

<details>
<summary>Worked solution</summary>

- Cost of revenue: 30 + 50 + 40 = **120**
- Gross profit: 400 − 120 = **280**, a gross margin of **70%**
- Operating expenses: 110 + 15 + 70 + 45 = **240**
- Operating profit: **40**, or 10% of revenue

A good sentence: "We keep 70p of each pound after delivery, but AI usage is already our largest delivery cost, so its growth decides whether that holds."

If you got a gross margin of 66%, you put the internal experiments in cost of revenue. Support staff are the weak spot in the hint's test: you'd probably pay them for a while with no customers, but their job is still delivery.
</details>

**Exercise 3: Stretch.** The company above considers an AI add-on with 100 of extra revenue at a 40% gross margin. A director objects: "It will drag our margin down." Are they right? Should you do it?

<details>
<summary>Hint</summary>

Calculate the new gross profit in pounds as well as the new percentage. Then ask what else the add-on costs.
</details>

<details>
<summary>Worked solution</summary>

They're right about the percentage. Gross profit becomes 280 + 40 = 320 on revenue of 500, so margin falls from 70% to **64%**.

But gross profit rises by **40**. If the add-on needs less than 40 of extra operating expenses, operating profit goes up. If it needs 60 of engineering and sales effort, it goes down.

So the percentage alone doesn't settle it. Still, take the objection seriously: investors and leaders often treat a falling margin as a sign that future growth will be worth less. A strong reply gives both numbers and says whether you expect 40% to improve, and why.
</details>

**Exercise 4: Spaced callback (Day 1).** A product has 100 customers paying £20 a month. Ninety cost £2 each to serve. Ten cost £42 each. What is the gross margin, and what does it hide?

<details>
<summary>Hint</summary>

Look for the runners.
</details>

<details>
<summary>Worked solution</summary>

Revenue is £2,000. Costs are 90 × £2 + 10 × £42 = £600. Gross margin is **70%**, which looks healthy.

It hides ten customers who each lose you **£22** a month. If they left, revenue would fall to £1,800 and gross profit would *rise* from £1,400 to £1,620. The P&L is an average over everybody, so it can't show you who the runners are. For that you need to look at one customer at a time, which is tomorrow's page.
</details>

**Exercise 5: CFO challenge.** Budget (£000): revenue 400, AI usage 60 (2.0 million requests at 3p). Actual: revenue 420, AI usage 65 (2.6 million at 2.5p). Your deputy writes, "AI spend is only £5,000 over, broadly in line." Split the difference, and write the note you'd send instead.

<details>
<summary>Hint</summary>

Two larger numbers are hiding behind the 5, pulling in opposite directions.
</details>

<details>
<summary>Worked solution</summary>

- Volume: 0.6 million × 3p = **+£18,000**
- Rate: −0.5p × 2.6 million = **−£13,000**
- Net: **+£5,000**

"AI spend is £5,000 over, but that hides a trend. Usage is up 30% against 5% revenue growth, which cost £18,000. A supplier price cut saved £13,000 and masked it. Without another cut, usage growth will show up in full next quarter. I'm finding out which feature is driving it, and I'll come back with a pricing or design option by the 20th."

The deputy's note was accurate. Yours warns of the problem a quarter early. A lucky price cut is not a cost-control strategy.
</details>

**Transfer — apply it (all levels):**

> For a product you work on, write: *"Out of every £1 of revenue, about ______ goes on delivery, and the largest delivery cost is ______."* If you can't fill it in, send finance this message: *"Could you show me our product's gross margin, and where AI usage and human review are recorded?"*

## Connect it back

Module 1 gave you a meter for one customer. Today you saw where that meter lives on the page leadership reads, and why it's near the top. But the P&L blends every customer and every case into one number. Tomorrow we zoom in until there's only one case left, and count everything it touches.

**The question you can now answer:** why can revenue grow by half while the money left over grows by far less than it should?

## Suggested readings for today

**Required if you have 15 extra minutes:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), Chapter 6, "Cracking the Code of the Income Statement". *It shows you how to find your way around a real one, where the layout is never as tidy as today's.*

**If you want the deep version:** the same book, Chapter 5, "Profit Is an Estimate". *It explains why the bottom line involves judgement, which helps you ask better questions without sounding hostile.*

---

## Navigation

← **Previous:** [Day 5 — Weather Report or Flight Plan?](../../01-intuition/days/day-05-weather-report-or-flight-plan.md)  
→ **Next:** [Day 7 — The Economics of One Case](./day-07-economics-of-one-case.md)
