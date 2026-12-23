# Day 16 — From Quotes to Numbers

> **Today's one idea:** Evidence becomes money through frequency, cost, reach and confidence.
> **Reading time:** ~65 min, or two sittings (stop before *Where it breaks*) · **Prereqs:** Day 9, Day 13, Day 15
> **Primary source for today:** Hubbard, *How to Measure Anything* (3rd ed., 2014), Chapter 7; interview method from Torres, *Continuous Discovery Habits* (2021), Chapter 5
> **Before you start:** Without looking, say why the team tested whether tenants would reply before testing the model's questions.

## The hook (2–4 min)

Two people come back from the same customer visits.

The first says, "It was powerful. One woman's ceiling came down. She cried. We have to fix this."

The second says, "I estimate it's worth £2.4 million a year." Someone asks where that came from. There's a pause. "It's a top-down estimate."

The first has truth without a number. The second has a number without any truth in it. The leadership team can't use either, so it does what it usually does and goes with the CEO's instinct.

Today you learn to be the third person: "It's worth roughly £230 to £370 a month to a customer like Priya. Here's each step, here's how I know it, and here's the step I trust least."

This is the skill the course is built around. Take your time over it.

## Building the intuition (15 min)

Imagine a chain made of links. At one end is something that happened to a person. At the other is a sum of money. Each link is one small claim, and **the chain is only as trustworthy as its weakest link**.

Let's build it for the property managers. Here's everything we've gathered since Day 13:

- Eight interviews. Seven describe vague messages leading to trouble.
- A count of 200 real repair requests: **68** were too vague to act on.
- We traced those 68. **17** led to a wasted contractor visit, at about **£70** each.
- The test, after one change to the message: tenants sent useful details in **19 of 30** cases.
- Priya handles about **100** requests a month.

Start with one customer and one month. Don't think about the market yet.

| Link | Value | Running result |
| --- | --- | --- |
| Requests a month | 100 | 100 requests |
| Share too vague | 34% (68 of 200) | 34 vague requests |
| Share of those causing a wasted visit | 25% (17 of 68) | 8.5 wasted visits |
| Cost of a wasted visit | £70 | £595 a month |
| Share our fix would prevent | about 50% | **about £300 a month** |

Where did the 50% come from? Tenants gave useful details 63% of the time (19 of 30). Even with good details, some visits will still be wasted. We assume that four out of five would be avoided, and 63% × 80% ≈ 50%. **That 80% is a guess**, and we say so.

So the honest first answer is: *about £300 a month for a customer like Priya.*

Now notice what we left out. The £1,400 ceiling! It's the most vivid thing anyone told us, and it isn't in the sum. We have two such events from one customer, which isn't enough to give a frequency. So it goes in a note: "Serious damage also happens; not yet counted." The story still matters. It just doesn't get to pretend to be a statistic.

## The formal picture (20 min)

### The value chain

```math
V = N \times f \times k \times s
```

This is [Day 2's formula](../../01-intuition/days/day-02-beautiful-bridge-to-nowhere.md), now earned from evidence. $N$ is the number of events for one customer in a month, $f$ is the share that cause the problem, $k$ is the cost each time, and $s$ is the share you'd truly prevent, compared with what would have happened anyway.

### The evidence ledger

Keep this table beside every value estimate. It's the most important tool in the module.

| Link | Low | Likely | High | Source | Rung (Day 13) | How to improve it |
| --- | --- | --- | --- | --- | --- | --- |
| Share vague | 28% | 34% | 40% | Count of 200 | 4, observed | Count at a second customer |
| Causing a wasted visit | 18% | 25% | 34% | Traced 68 | 4, observed | Trace more |
| Cost per visit | £60 | £70 | £80 | Contractor invoices | 4, observed | None needed |
| **Share prevented** | **35%** | **50%** | **60%** | Test of 30, **plus a guess** | 2 to 4 | **Test on real visits** |

The ranges come from sample size and common sense. For a count, a rough margin is:

```math
\pm 2 \sqrt{\frac{p(1-p)}{n}}
```

Here $p$ is the share you saw and $n$ is how many you counted. For 68 of 200, that's about ±7 points. For 17 of 68, it's about ±10. Small counts give wide ranges, and that's information in itself.

### Combining the ranges

If every link sits at its low, you get about £106. All at their highs gives about £653. Neither is realistic, because everything would have to go wrong, or right, at once.

A better way is to let the computer draw each link at random from its range, thousands of times, and look at the spread. This is a **Monte Carlo simulation**. It sounds grand, and it's ten lines:

```python
import random

random.seed(1)


def one_customer() -> float:
    requests = 100
    vague = random.triangular(0.28, 0.40, 0.34)
    wasted = random.triangular(0.18, 0.34, 0.25)
    cost = random.triangular(60, 80, 70)
    prevented = random.triangular(0.35, 0.60, 0.50)
    return requests * vague * wasted * cost * prevented


results = sorted(one_customer() for _ in range(20_000))
low, middle, high = (results[int(20_000 * q)] for q in (0.10, 0.50, 0.90))
print(f"Likely range {low:.0f} to {high:.0f}, middle {middle:.0f} a month")
```

It gives roughly **£225 to £370, with a middle of £290**. In words: "I'd be surprised if it were outside £225 to £370." (`triangular` takes low, high and most likely, in that order.)

The draws here are independent. If two links share a cause, as on Day 12, the true range is wider.

### From the customer's value to your revenue

This is where most business cases quietly cheat. £300 a month is what the *customer* gains. You receive only a part of it.

```mermaid
flowchart TD
    A["Value per customer<br/>£300 a month"] --> B["Customers you can reach<br/>500"]
    B --> C["Share who adopt<br/>40%, so 200"]
    C --> D["Customer value created<br/>about £59,500 a month"]
    D --> E["Share you can charge<br/>25%"]
    E --> F["Your revenue<br/>about £14,900 a month"]
    classDef cust fill:#dcfce7,stroke:#166534,color:#14532d
    classDef us fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    class A,D cust
    class F us
```

That's about £178,500 a year, and *not* the £714,000 a year of value created. Both figures are true. Put the wrong one on a slide headed "Revenue", and your credibility goes with it.

Notice too that the two new links, **40% adoption** and **25% capture**, are the weakest of all. Nothing in our evidence supports them yet. Days 22 and 24 are about earning them. Until then, mark them as assumptions.

### Bottom-up before top-down

A top-down estimate starts from the market: "Property management is worth £X billion, and if we capture just 1%…" It can't be wrong in any useful way, because no link can be checked. Use it once, at the end, as a sanity check. If your bottom-up estimate implies a bigger share than any company in the field has ever had, look for your mistake.

## Where it breaks / what it is not (5 min)

**"We don't have the data."** You have more than you think, and you need less than you think. Counting 200 records takes an afternoon. A range with a source beats a blank, and a blank usually gets filled by someone's optimism.

**"The range is so wide it's useless."** Compare it with the decision. If you need £100 per customer and your range is £225 to £370, you're done. Width matters only when the range straddles the line.

**"One customer's numbers apply to all of them."** Priya may be unusual. The count of 200 may come from a wet winter. Say which customers your evidence covers, and check a second one before you multiply by 500.

**"Multiply enough reasonable numbers and you get a reasonable answer."** You get a precise-looking one. Four links, each 20% too hopeful, make the result more than twice too big (1.2⁴ ≈ 2.07). Optimism compounds just like interest.

**"The number is the point."** The number starts the conversation. The *ledger* is the point, because it shows people where to push.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "Where does £178,500 come from?" | "It's based on customer research." | "Two hundred customers at about £75 a month each. The £75 is a quarter of the £300 it saves them. The £300 I can defend link by link. The 200 customers and the quarter are assumptions that I'm testing next." |
| **CFO:** "What's the number you trust least?" | "We're comfortable with all of them." | "The share of wasted visits we'd actually prevent. It rests on 30 cases and a guess. At 35% it's worth £210 to a customer, and we'd still go ahead." |
| **CEO:** "Can't you just give me one figure?" | "It's complicated." | "£300 a month per customer. I'd be surprised by less than £225. Shall I show you the one thing that could change it?" |
| **Sales director:** "Customers tell me it's worth thousands." | "Our analysis says otherwise." | "For the ones who've had a ceiling collapse, it may be. Which customers said that? If there's a group with older buildings, they could be our first market, at a higher price." |

**Three harder judgements:**

1. **Averages hide your best customer.** If older buildings have three times as many vague requests, they gain perhaps £900, and new-build managers £100. A single product at £75 loses the first group's money and the second group's interest. Always split the chain by segment before settling on a price or a target.
2. **Hard money sells; soft money supports.** Wasted visits are invoices, so the customer's own CFO will accept them. Priya's evenings are real too, but nobody pays her for them. Lead with the invoices and mention the evenings.
3. **Say what would change your mind.** "If fewer than one in five vague requests turns into a wasted visit at the next customer, I'll drop this." It costs you nothing if you're right, and it makes everything else you say more believable.

**The bottleneck, named.** Three habits block most technical leaders here: waiting for perfect data, giving a single number with false confidence, or staying with the story because the number feels rude. All of them hand the decision to somebody else. A range with a ledger is how you take it back.

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. Draw the chain from "100 requests a month" to "our revenue", naming every link. Then say why the £1,400 ceiling was left out.

<details>
<summary>Hint</summary>

There are two halves: value to one customer, then reach and capture.
</details>

<details>
<summary>Worked solution</summary>

Events a month → share that cause the problem → share that lead to a cost → cost each time → share prevented = value per customer. Then: customers you can reach → share who adopt → share of value you can charge = your revenue.

The ceiling was left out because two events at one customer can't give a frequency. It's recorded as uncounted upside, not multiplied. If your chain ended at customer value, you missed the half that decides whether *your* company makes any money.
</details>

**Exercise 2: Direct application.** Build a ledger and a value range for this. A dental clinic has 800 appointments a month. In last month's log, 60 patients didn't turn up. The receptionist fills about a third of those gaps from a waiting list. An empty slot loses £85. In a test, 100 patients got a personal reminder call and 100 didn't: 5 and 8 failed to come. Give a likely monthly value, a range, the weakest link, and what one clinic might pay at 25% capture.

<details>
<summary>Hint</summary>

Reminders cut no-shows by 3 out of 8. How much would you bet on that, with numbers so small?
</details>

<details>
<summary>Worked solution</summary>

| Link | Likely | Source | Strength |
| --- | --- | --- | --- |
| No-shows a month | 60 | Full log, one month | Good; check another month |
| Left empty | two-thirds, so 40 | Receptionist's estimate | Medium; count it |
| Loss per empty slot | £85 | Clinic accounts | Good |
| Share prevented | 37.5% (3 of 8) | Test of 100 and 100 | **Very weak** |

Likely value: 40 × £85 × 37.5% = **£1,275 a month**.

The weakest link is the share prevented. One or two patients behaving differently would transform it. A fair range might be 10% to 50%, giving **£340 to £1,700**. At 25% capture, the clinic might pay roughly £320, but anywhere from £85 to £425.

Does the range matter? If it costs you £100 a month to serve a clinic, the low end loses money, so **run a larger test first**. By Day 9's rule, detecting a fall from 8% to 5% needs about 1,080 patients in each group: a few months at one clinic, or one month at three.
</details>

**Exercise 3: Stretch.** Your interviews and your data disagree. Six of eight managers say that vague messages cause wasted visits "about a third of the time". The traced records at one customer say 25%. At a second customer, the records say **9%**. What do you put in the ledger, and what do you do next?

<details>
<summary>Hint</summary>

Don't average. What might be different about the two customers?
</details>

<details>
<summary>Worked solution</summary>

First, records beat recollections, so the "third" is noted and not used. Bad visits stick in the memory.

Then resist the average of 25% and 9%. A 17% that describes nobody is worse than two numbers that each describe someone. Find out *why* they differ. Perhaps the second firm phones every tenant back, so it has a workaround: its wasted visits are low, but its staff costs are high. Or it manages newer buildings.

In the ledger, split the line: "Firms without call-back: 25%. Firms with call-back: 9%, plus the staff time." For the second group, the value lies in saved calls and not in visits, so it's a different chain.

Next step: ask six more customers one question, "Do you phone tenants back about unclear requests?" That tells you how many belong to each group. The disagreement wasn't noise. It was a segment introducing itself.
</details>

**Exercise 4: Spaced callback (Days 11 and 2).** The service would cost £80,000 to build and £90,000 a year to run. Each paying customer brings about £893 a year. (a) How many customers cover the running cost? What adoption rate is that? (b) And to repay the build within two years of steady operation? (c) Would you go ahead?

<details>
<summary>Hint</summary>

Reach is 500 customers. For (b), add half the build cost to each year.
</details>

<details>
<summary>Worked solution</summary>

(a) £90,000 ÷ £893 ≈ **101 customers**, or about **20%** adoption.

(b) £90,000 + £40,000 = £130,000 a year ÷ £893 ≈ **146 customers**, or about **29%**.

(c) We assumed 40%, so there's a margin, but adoption has no evidence behind it. By Day 12's logic, the break-even of 29% is the block holding up the tower. So: don't build yet. Ask 20 customers for a small commitment, such as a signed pilot at £75 a month. If 8 or more agree, continue. If fewer than 6 do, rethink the price or the segment.

From Day 2: the ceiling for one customer is £595 a month. Even a perfect product can't charge more than that, and most of the ceiling belongs to the customer.
</details>

**Transfer — apply it (all levels):**

> Take the best customer story you know. Write the chain: *"This happens ______ times a month, ______% of the time it causes ______, each costs £______, and we'd prevent about ______%."* Mark every blank *counted*, *told* or *guessed*. The first *guessed* is your next job.

## Connect it back

Sixteen days ago, a lemonade stand. Now you can start from one person's bad Tuesday and arrive at a defensible sum, showing every step. You've read how it's done, though, which isn't the same as being able to do it. Tomorrow there's no reading at all: seven problems, a timer, and no story to carry you.

**The question you can now answer:** when someone says "Where did that number come from?", why is that the best thing that could happen to you?

## Suggested readings for today

**Required if you have 15 extra minutes:** Douglas W. Hubbard, *How to Measure Anything* (3rd ed., 2014), the early chapters on what measurement is. *His argument that measurement means reducing uncertainty, and not removing it, will free you from waiting for perfect data.*

**If you want the deep version:** the same book's material on Monte Carlo simulation. *It shows today's ten-line program used on real business cases, including how to choose the ranges.*

---

## Navigation

← **Previous:** [Day 15 — The Cheapest Way to Be Wrong](./day-15-cheapest-way-to-be-wrong.md)  
→ **Next:** [Day 17 — Drill I: Evidence to Money](./day-17-drill-evidence-to-money.md)
