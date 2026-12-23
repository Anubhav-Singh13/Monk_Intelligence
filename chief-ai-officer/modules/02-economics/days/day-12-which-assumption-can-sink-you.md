# Day 12 — Which Assumption Can Sink You?

> **Today's one idea:** A model's main use is finding the assumption that matters most.
> **Reading time:** ~60 min · **Prereqs:** Day 10, Day 11
> **Primary source for today:** Hubbard, *How to Measure Anything* (3rd ed., 2014), Chapter 7, "Quantifying the Value of Information"
> **Before you start:** Without looking, explain why closing a product that "loses £30,000" could leave the company £50,000 worse off.

## The hook (2–4 min)

In the game of Jenga, a tower of wooden blocks stands on the table, and you take turns pulling blocks out. Most slide out easily and nothing happens. Then somebody touches one near the bottom, and everyone stops breathing.

Every block looks the same. You find out which ones are holding up the tower only by **pushing gently on each**.

A business case is a tower of assumptions. Most could be quite wrong without much harm. One or two are holding everything up, and on the slide they look just like the others.

## Building the intuition (10–15 min)

Go back to the contract assistant. Its £240,000 yearly benefit came from somewhere: 10,000 contracts a year, **60%** of them actually processed through the assistant, **£40** saved on each. With £135,000 of yearly running cost and £170,000 up front, the case is worth about **+£91,000** over three years.

(We'll keep running cost the same whatever the volume. It's a simplification; a fuller model would let usage and review rise with use.)

How sure is the team about each number? Ask them for a low and a high they'd be surprised to go beyond:

| Assumption | Low | Expected | High |
| --- | --- | --- | --- |
| Share of contracts processed | 35% | 60% | 75% |
| Saving per contract | £30 | £40 | £45 |
| Yearly running cost | £120,000 | £135,000 | £170,000 |
| One-off cost | £150,000 | £170,000 | £220,000 |

Which would you worry about? Most technical teams say the one-off cost. It's the number they're responsible for, and the one that gets them into trouble.

Now push gently on each block. Change one input, leave the others alone, and see where the value lands.

| Assumption | Value at worst | Value at best | Swing |
| --- | --- | --- | --- |
| **Share processed** | **−£158,000** | £240,000 | **£398,000** |
| **Saving per contract** | **−£58,000** | £166,000 | **£224,000** |
| Yearly running cost | £4,000 | £128,000 | £124,000 |
| One-off cost | £41,000 | £111,000 | £70,000 |

The number everybody argues about is the *least* important. Even a £50,000 overrun leaves the project comfortably worthwhile. But if people don't use it, no amount of delivery discipline can save it.

Now ask the most useful question in finance: **how wrong would we have to be?** Work backwards to the point where the value is zero:

> The project breaks even at about **51%** of contracts processed.

The entire case comes down to one question: *will at least half of our contracts go through this?* You can picture that. You can go and find out.

## The formal picture (20 min)

**Sensitivity analysis** means changing inputs and watching the result. Sorted by swing and drawn as bars, it makes a **tornado chart**, wide at the top and narrow at the bottom.

```mermaid
flowchart LR
    I["List the inputs"] --> R["Get a low and high<br/>for each"]
    R --> S["Change one at a time,<br/>record the swing"]
    S --> B["Find the break-even<br/>for the largest"]
    B --> Q{"Could it really<br/>be that bad?"}
    Q -- "Yes" --> T["Test it before<br/>committing"]
    Q -- "No" --> G["Go, and monitor it"]
    classDef act fill:#dcfce7,stroke:#166534,color:#14532d
    class T,G act
```

**Break-even value** is the input level at which NPV is zero. Here, with $a$ as the share processed:

```math
(400{,}000 \times a - 135{,}000) \times 2.487 - 170{,}000 = 0 \quad\Rightarrow\quad a \approx 0.51
```

The 400,000 is 10,000 contracts × £40, and 2.487 is the three-year discount factor at 10%.

### The expected case isn't the expected value

Here's a subtlety that separates a careful case from a hopeful one. Suppose the team believes:

| Share processed | Probability | Value |
| --- | --- | --- |
| 35% | 30% | −£158,000 |
| 60% | 50% | +£91,000 |
| 75% | 20% | +£240,000 |

The slide says +£91,000, because 60% is the *most likely* outcome. But weigh every outcome by its probability:

```math
0.3 \times (-158) + 0.5 \times 91 + 0.2 \times 240 \approx +46
```

The **expected value** is about **£46,000**, half the headline. The bad outcomes are worse than the good ones are good. This is the usual shape of technology projects, so a case built only from most-likely numbers tends to flatter.

### What is it worth to find out?

If you could learn the true share before committing, you'd avoid the bad outcome and lose nothing. That would be worth:

```math
0.3 \times 158 \approx £47{,}000
```

This is the **value of perfect information**: the most you should ever pay to remove this uncertainty. A £15,000 pilot looks sensible. A £60,000 study doesn't, however rigorous it is.

Notice that you'd pay almost nothing to pin down the one-off cost. No value in its range changes the decision, so by [Day 3's test](../../01-intuition/days/day-03-forecast-and-umbrella.md) better information about it is worthless. **Measure what could change your mind, not what's easy to measure.**

### Buying the right to stop

You can also change the *shape* of the commitment. Suppose the £170,000 can be split: £50,000 for a first phase that reveals real usage, then £120,000 to finish.

| | 35% use | 60% use | 75% use | Expected value |
| --- | --- | --- | --- | --- |
| **Commit to everything** | −158 | +91 | +240 | **+£46,000** |
| **Stage it, stop if 35%** | −50 | +91 | +240 | **+£79,000** |

Nothing about the technology improved. You gained about £32,000 of expected value and cut the worst loss by two-thirds, just by **arranging to decide later**. (This assumes that phase one gives a clear answer and causes no delay. In practice both cost you something.)

That's the financial argument for staged funding. It isn't timidity; it's worth money.

```python
FACTOR = sum(1 / 1.10**t for t in (1, 2, 3))


def value(share=0.60, saving=40, running=135, one_off=170) -> float:
    return (10 * share * saving - running) * FACTOR - one_off


ranges = {
    "share": (0.35, 0.75),
    "saving": (30, 45),
    "running": (170, 120),
    "one_off": (220, 150),
}
for name, (worst, best) in ranges.items():
    low, high = value(**{name: worst}), value(**{name: best})
    print(f"{name:8} {low:7.0f} to {high:4.0f}  swing {high - low:.0f}")

beliefs = [(0.35, 0.3), (0.60, 0.5), (0.75, 0.2)]
commit = sum(p * value(share=s) for s, p in beliefs)
perfect = sum(p * max(0, value(share=s)) for s, p in beliefs)
staged = sum(p * max(-50, value(share=s)) for s, p in beliefs)
print(f"Commit {commit:.0f}, staged {staged:.0f}, worth of knowing {perfect - commit:.0f}")
```

## Where it breaks / what it is not (5 min)

**"Change everything by ±10%."** That measures the arithmetic and ignores reality. Your office rent isn't uncertain by 10%, and adoption may be uncertain by 50%. Use honest ranges, or the tornado will point at the wrong block.

**"One at a time covers it."** Inputs move together. If the assistant is mediocre, people use it less *and* each use saves less. Exercise 3 shows two modest disappointments combining into a disaster.

**"Three scenarios: good, base and bad."** Common, and often empty. Everyone looks at base. If you use scenarios, tell a *story* for each ("the largest office refuses to adopt it") and give it a probability.

**"The probabilities are made up."** They're judgements, stated openly. The alternative isn't a case with no probabilities. It's a case that silently assumes 100% for the version on the slide.

**"More detail makes a better model."** Beyond a point it only makes a longer one. If an input can't change the decision, simplify it. An executive should be able to follow the model in five minutes.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "How confident are you in this number?" | "Very. We were conservative." | "The £91,000 is the most likely outcome. Allowing for the chance of low use, I'd call it £46,000. It fails if fewer than about half our contracts go through it." |
| **CEO:** "Just tell me, is it a yes?" | "It depends on several factors." | "Yes to £50,000 now. In 10 weeks we'll know real usage. If it's under 50%, I'll recommend stopping, and we'll have lost £50,000 and not £158,000." |
| **Board:** "What are you most worried about?" | A list of twelve risks. | "One thing: whether the regional teams change how they work. It matters more than cost and technology combined, and here's how we're testing it." |
| **CFO:** "Your costs will overrun. They always do." | "We've added contingency." | "Suppose they do, by £50,000. We're still ahead by £41,000. I'd rather spend our time on adoption, where the downside is about five times larger." |

**The trap to avoid:** when leaders learn sensitivity analysis, some use it to look rigorous while changing nothing. The test is simple. *Did the analysis alter the plan?* If the tornado says adoption and the project plan has forty tasks about technology and one called "communications", nobody has read the tornado.

**A habit worth building:** put your break-even in the first paragraph of every proposal. "This works if at least 51% of contracts go through it." It shows you understand your own case, and it invites the people who know the answer to speak up.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Explain why the team worried about the wrong number, what a break-even value is, and why the expected value was only half the most likely value.

<details>
<summary>Hint</summary>

Push gently on each block. Then weigh the outcomes.
</details>

<details>
<summary>Worked solution</summary>

They worried about the one-off cost because it was theirs to control, but across its whole range it never changed the decision. Usage swung the result by nearly £400,000. A break-even value is how far an assumption can fall before the case stops being worthwhile: here, about 51% of contracts. The expected value was lower because a 30% chance of a large loss pulls the average down, while the "most likely" figure ignores it.
</details>

**Exercise 2: Direct application.** Take Day 11's email-sorting system (NPV about −£5,300). Its £70,000 benefit is 3,500 hours saved × £20 an hour. Test: hours 2,000–4,500; hourly value £18–£22; yearly cost £40,000–£55,000; one-off cost £50,000–£75,000. Rank the swings, find the break-even hours, and write the single question you'd investigate first.

<details>
<summary>Hint</summary>

NPV = (hours × rate − yearly cost) × 2.487 − one-off cost.
</details>

<details>
<summary>Worked solution</summary>

| Assumption | Worst | Best | Swing |
| --- | --- | --- | --- |
| **Hours saved** | −£79,900 | +£44,400 | **£124,300** |
| Yearly cost | −£22,700 | +£14,600 | £37,300 |
| Hourly value | −£22,700 | +£12,100 | £34,800 |
| One-off cost | −£20,300 | +£4,700 | £25,000 |

Break-even is about **3,600 hours a year**, only 3% above the current estimate. So the case is balanced on a knife-edge, and hours saved is the block holding it up.

The question isn't "How many hours will we save?" but something you could observe: *"For two weeks, how long does each person really spend sorting email, and which part would the system remove?"* From Day 9, also ask what those hours would turn into.
</details>

**Exercise 3: Stretch.** For the contract assistant, suppose the share processed is 45% and the saving is £36. (a) Value each on its own, then both together. (b) What does the comparison teach you? (c) The staged plan's first phase will cost £65,000, not £50,000 (£185,000 in total), and will delay benefits. Without a full recalculation, how would you decide whether staging is still worth it?

<details>
<summary>Hint</summary>

For (c): staging paid off mainly by limiting the loss in the bad case. What are you giving up in the others?
</details>

<details>
<summary>Worked solution</summary>

(a) Share at 45%: **−£58,000**. Saving at £36: **+£31,000**. Both: 10,000 × 0.45 × £36 = £162,000, giving about **−£103,000**.

(b) A £36 saving on its own is survivable, and it adds £45,000 of *further* loss when use is low. A mediocre product causes both, so testing one input at a time understates the danger when the inputs share a cause.

(c) Compare what you gain in the bad case with what you pay in the others. Staging saves roughly £158,000 − £65,000 = £93,000 with 30% probability: about **£28,000**. It costs an extra £15,000 in the 70% of cases where you continue: about **£10,500**. The remaining £17,500 or so is what you can afford to lose to delay. From Day 10, estimate the delay. If it costs more than that, commit fully or design a cheaper first phase.
</details>

**Exercise 4: Spaced callback (Day 7).** In the translation service, each document cost £1.80. The review rate could be anywhere from 10% to 50% (£2.40 per review), and the model call price from 5p to 20p (three calls per document). Which uncertainty matters more? What does that say about a team that spends its month comparing model prices?

<details>
<summary>Hint</summary>

Find the swing in cost per document for each.
</details>

<details>
<summary>Worked solution</summary>

- Review: £0.24 to £1.20, a swing of **96p** per document
- Model price: £0.15 to £0.60, a swing of **45p** per document

Review matters about twice as much. The team comparing prices is pushing on the easier block, and it's a respectable one, since 45p isn't trivial. But the first month should go on understanding what sends a document to review. Better still, check whether they're linked: a cheaper model may raise the review rate, as it did in Day 7's Exercise 3.
</details>

**Transfer — apply it (all levels):**

> Take your most important current project: *"This works only if ______ is at least ______. We currently believe it's ______, because ______."* Read the "because" aloud. If it's an opinion, you know what to do next.

## Connect it back

Module 2 is complete. You can build a case from one unit upwards, count the hidden costs, discount the future, and find the assumption that holds everything up. And look what it turned out to be: *will people use it, and what is it worth to them?* No spreadsheet can answer that. The answers belong to other people, and you'll have to go and ask. Asking well is harder than it sounds.

**The question you can now answer:** if you could learn just one thing before committing the money, what should it be, and how much would you pay to know it?

## Suggested readings for today

**Required if you have 15 extra minutes:** Douglas W. Hubbard, *How to Measure Anything: Finding the Value of Intangibles in Business* (3rd ed., Wiley, 2014), Chapter 7, "Quantifying the Value of Information". *It works through expected loss and the value of measuring, the ideas behind today's £47,000.*

**If you want the deep version:** the same book, on giving calibrated estimates. *It argues that people can be trained to give honest ranges. Your tornado is only as good as the lows and highs you put in.*

---

## Navigation

← **Previous:** [Day 11 — The Iceberg Budget](./day-11-iceberg-budget.md)  
→ **Next:** [Day 13 — Ask About Last Tuesday](../../03-discovery/days/day-13-ask-about-last-tuesday.md)
