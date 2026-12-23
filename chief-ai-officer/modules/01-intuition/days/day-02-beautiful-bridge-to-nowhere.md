# Day 2 — The Beautiful Bridge to Nowhere

> **Today's one idea:** A working solution is worthless if the problem doesn't matter.
> **Reading time:** ~50 min · **Prereqs:** Day 1
> **Primary source for today:** Ramanujam & Tacke, *Monetizing Innovation* (2016), Chapter 2, "Feature Shocks, Minivations, Hidden Gems and Undeads"
> **Before you start:** Without looking, say in one sentence why the runner at the lemonade stand was a problem even though she loved the lemonade.

## The hook (2–4 min)

A town builds a bridge. It is a marvel: elegant, on budget, able to carry a thousand cars an hour. Engineers visit to photograph it.

It leads to an island where one family lives. They have a boat. They like the boat.

Is it a good bridge? Ask an engineer and the answer is yes. Ask the town treasurer and you'll get a long silence.

Now look around your own field for bridges. An assistant that answers questions nobody asks. A dashboard opened twice. A model with superb accuracy on a task that took someone three minutes a month.

None of them failed technically. That's what makes them dangerous: **every progress report was green.**

## Building the intuition (10–15 min)

You are advising an invented delivery company with two AI ideas.

**Idea A: the route explainer.** Dispatchers can ask why the planning system chose a route. The prototype is right 96% of the time, and the demo is wonderful.

**Idea B: the address checker.** It flags addresses likely to cause a failed delivery. It's dull, and it would prevent only about half of the failures.

Which would you build? Most technical people feel the pull of A. Now ask four plain questions about each.

| Question | A: route explainer | B: address checker |
| --- | --- | --- |
| Who has the problem? | 20 dispatchers | The delivery operation |
| How often? | About once a month each | 40 failed deliveries a day |
| What do they do today? | Phone a colleague for 3 minutes | Send the driver again |
| What does each occurrence cost? | 3 minutes, about £1.50 | About £12 |

Imagine each solution working **perfectly**.

- **A, perfect:** 20 dispatchers × 1 call × £1.50 = **£30 a month**
- **B, perfect:** 40 failures × 22 working days × £12 = **£10,560 a month**

These numbers are ceilings. No amount of engineering can lift idea A above £30 a month, because there isn't any more problem to solve.

Now put quality back in:

- **A at 96%:** about **£29 a month**
- **B at 50%:** about **£5,280 a month**

The mediocre solution to a big problem beats the superb solution to a tiny one by more than 180 to 1.

Notice something uncomfortable. Moving A from 96% to 99% would be real, difficult and admirable work. It would be worth less than £1 a month.

## The formal picture (10–15 min)

The **problem ceiling** is the most that a perfect solution could be worth:

```math
\text{ceiling} = N \times f \times k
```

Here $N$ is the number of people or units affected, $f$ is how often it happens to each of them in the period, and $k$ is the cost of each occurrence.

What you actually deliver is a share of that ceiling:

```math
\text{value} = \text{ceiling} \times s
```

Here $s$ is the share of the problem your solution really removes, between 0 and 1. It isn't model accuracy: an accurate output that nobody uses gives $s = 0$.

The two factors belong to different kinds of work:

```mermaid
flowchart LR
    P["Problem ceiling<br/>people × frequency × cost"] --> V["Value delivered"]
    S["Share solved<br/>quality × real use"] --> V
    D["Found by talking to customers"] -.-> P
    E["Improved by building"] -.-> S
    classDef discover fill:#dcfce7,stroke:#166534,color:#14532d
    classDef build fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    class P,D discover
    class S,E build
```

Architects are trained on the blue half. Product leadership starts with the green half, because it sets the limit on everything the blue half can achieve.

A usable **problem statement** has the same ingredients, written as a sentence:

> *When [situation], [a specific person] has to [current workaround], which happens [how often] and costs [how much].*

"Dispatchers lack visibility into routing decisions" sounds like a problem. Try to fill in the frequency and cost, and it shrinks to £30.

## Where it breaks / what it is not (3–5 min)

**"The CEO asked for it, so the problem is real."** The request is real. A request is usually a solution someone already has in mind. Ask what they saw that prompted it, then work out the ceiling of *that*. You are testing the problem, not the CEO.

**"The market is worth billions."** That describes how much money moves through an industry. The ceiling is about one problem, for people you can reach.

**"We can't estimate it, so let's build and see."** Building is usually the most expensive way to find out. A rough ceiling needs only a handful of conversations. If your guess runs from £10,000 to £100,000, that range is already enough to reject a £500,000 project.

**"Not everything valuable is a pain."** True. Some products create a new ability or delight rather than removing a cost, and the ceiling formula will undervalue them. Exercise 3 takes this on.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "Our competitor launched one. Where's ours?" | "We can match it by summer." | "I've sized the problem it solves: about £30 a month per customer. The one they haven't touched is worth £10,000. I'd rather lead there." |
| **CFO:** "Is this a big problem or an interesting one?" | "It's a key pain point." | "At most £10,560 a month for this customer, from 40 failures a day at £12. The £12 is from their own accounts; the 40 is a two-week count." |

**Ceilings at portfolio level.** Rank every current initiative by ceiling, then by money spent. The two lists rarely match, and the gap between them is the most useful page you can show a leadership team. Expect to find at least one well-staffed project with a tiny ceiling and an influential sponsor.

**The harder judgement: ceilings that move.** A ceiling is measured in today's world. If AI makes something ten times cheaper, people may do far more of it, and a small ceiling becomes a large one. Cheap translation doesn't only replace translators; it gets documents translated that nobody would have paid for. So ask two questions: "What is this worth now?" and "What would people do if it were nearly free?" Fund on the first. Explore on the second, with small money and a date.

## Try it yourself (10–15 min)

**Exercise 1: Retrieval.** Close the page. State today's idea, then name the three numbers that make up a problem ceiling.

<details>
<summary>Hint</summary>

Who, how often, how much.
</details>

<details>
<summary>Worked solution</summary>

A working solution is worthless if the problem doesn't matter. The ceiling is people affected × frequency × cost per occurrence. If you included model accuracy, you mixed up the two halves: accuracy affects the share you solve, never the size of the problem.
</details>

**Exercise 2: Direct application.** A hotel has two proposals. Calculate each ceiling and the value delivered, then write the two-sentence message you'd send its general manager.

- **AI concierge:** 200 guests a month ask a simple question. Each takes staff 4 minutes, at £18 an hour. It would handle 90% of them.
- **No-show predictor:** 30 rooms a month are lost to no-shows, at £90 each. It would prevent 20% of them.

<details>
<summary>Hint</summary>

Convert the concierge minutes to hours before multiplying by the hourly cost.
</details>

<details>
<summary>Worked solution</summary>

- **Concierge:** 200 × 4 = 800 minutes ≈ 13.3 hours × £18 = **£240 ceiling**. At 90%, **£216 a month**.
- **No-shows:** 30 × £90 = **£2,700 ceiling**. At 20%, **£540 a month**.

A good message: "Even a perfect concierge saves about £240 a month, while no-shows cost us £2,700. I recommend we test the no-show idea first, because preventing just one in five is worth more than the concierge's best case." It compares *ceilings* first, which stops a debate about accuracy.

A strong answer also asks whether faster replies make guests happier or more likely to return. That could raise the concierge's ceiling, but it's a claim to test, not to assume.
</details>

**Exercise 3: Stretch.** Someone proposes a product that lets small shops design their own advertising videos. Today these shops make no videos, so they have no workaround and no cost. By the formula, the ceiling is zero. Is the idea worthless? What evidence would you ask for?

<details>
<summary>Hint</summary>

If there's no money being lost today, what else might people give up that would show they care?
</details>

<details>
<summary>Worked solution</summary>

Not necessarily. The formula measures an existing pain, and this is a new ability. But "no workaround" is still a warning, because people who badly want something usually try *something*.

Look for signs of sacrifice: shops that paid an agency once and stopped because of the price, owners who spend evenings making clumsy videos on their phones, or shops willing to pay a deposit for an early version. If you find none after ten conversations, take the zero seriously. Day 22 builds this into a method for measuring willingness to pay.
</details>

**Exercise 4: Spaced callback (Day 1).** The address checker costs 4p per address and must check 10,000 addresses a day, 22 days a month. Combine this with the £5,280 monthly value. Should the company still build it?

<details>
<summary>Hint</summary>

Read the meter.
</details>

<details>
<summary>Worked solution</summary>

The meter reads 10,000 × 22 × £0.04 = **£8,800 a month**, against £5,280 of value. As designed, it **loses £3,520 a month**.

But the design can change. If a simple rule picks out the 1,000 riskiest addresses a day, the cost drops to £880. If those still contain most of the failures, the idea works again. A big problem earns you the right to look for a solution; it doesn't guarantee that every solution pays.
</details>

**Transfer — apply it (all levels):**

> Take the last AI feature you helped deliver. Write: *"When ______, ______ has to ______, about ______ times a month, costing about ______ each time."* Multiply it out. Mark each blank **K** (known) or **G** (guess). If most are G, you've found the first questions for your next customer conversation.

## Connect it back

Yesterday's meter told you what a product costs each time it's used. Today's ceiling tells you the most it could be worth. Together they can reject an idea before anyone writes code. Yet there's a gap between them: even with a big problem and an accurate model, value can still be zero if nobody does anything differently. Tomorrow an umbrella will show us why.

**The question you can now answer:** how can a project be on time, on budget, technically excellent, and still a mistake?

## Suggested readings for today

**Required if you have 15 extra minutes:** Ramanujam & Tacke, *Monetizing Innovation* (2016), Chapter 2, "Feature Shocks, Minivations, Hidden Gems and Undeads". *It names four ways new products fail commercially. "Undeads", products nobody wants, are today's bridge.*

**If you want the deep version:**

- Marty Cagan, *Inspired* (2nd ed., 2017), Chapter 6, "The Root Causes of Failed Product Efforts". *It walks through the request-to-roadmap process that builds bridges to nowhere.*
- Teresa Torres, *Continuous Discovery Habits* (2021), Chapter 3, "Focusing on Outcomes over Outputs". *It gives you the alternative to counting features shipped.*

---

## Navigation

← **Previous:** [Day 1 — The Lemonade Stand With a Meter](./day-01-lemonade-stand-with-a-meter.md)  
→ **Next:** [Day 3 — The Forecast and the Umbrella](./day-03-forecast-and-umbrella.md)
