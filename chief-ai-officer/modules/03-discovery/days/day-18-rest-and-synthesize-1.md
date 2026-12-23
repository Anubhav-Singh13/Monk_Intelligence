# Day 18 — Rest & Synthesize I

> **Today:** No new concepts. Only consolidation of the arc from problem to value (Days 1–17).
> **Format:** Re-state → Re-derive → Full run → Quiz
> **Reading time:** ~45 min (longer if gaps surface — that's the point)
> **Prereqs:** [Days 1–17](../../../README.md)

So far you've learned what AI costs, what it's worth, and how to find out from real people. Next comes product and pricing, which assumes all of it. Today checks that it's there.

Close all previous pages. Work from memory first.

---

## Step 1 — Re-state the 16 ideas (10 min)

> **Why this table is not in day order:** Recalling Day 1 first, then Day 2, lets you use sequence as a cue — which is how you memorised it, not how you'll use it. The scrambled order below forces you to retrieve each concept on its own merits. This discomfort is the point.

Write one sentence for each without looking anything up. Do them in the order given.

| Concept (Day N) | Your sentence |
| --- | --- |
| From quotes to numbers (Day 16) | |
| The forecast and the umbrella (Day 3) | |
| The iceberg budget (Day 11) | |
| The economics of one case (Day 7) | |
| Ask about last Tuesday (Day 13) | |
| The lemonade stand with a meter (Day 1) | |
| Compared to what? (Day 9) | |
| Weather report or flight plan? (Day 5) | |
| The cheapest way to be wrong (Day 15) | |
| The price of being wrong (Day 8) | |
| Which assumption can sink you? (Day 12) | |
| The menu with 200 dishes (Day 4) | |
| Money has a clock (Day 10) | |
| The beautiful bridge to nowhere (Day 2) | |
| Mapping the opportunity (Day 14) | |
| Reading the P&L (Day 6) | |

<details>
<summary>Compare to these</summary>

1. **From quotes to numbers (16):** evidence becomes money through frequency, cost, reach and confidence.
2. **The forecast and the umbrella (3):** a prediction has value only when it changes a decision.
3. **The iceberg budget (11):** building is only the visible part of an AI system's cost.
4. **The economics of one case (7):** profitability is easiest to see one customer or transaction at a time.
5. **Ask about last Tuesday (13):** past behaviour is better evidence than opinions about the future.
6. **The lemonade stand with a meter (1):** when each use costs money, growth can increase losses.
7. **Compared to what? (9):** value is the difference from what would have happened anyway.
8. **Weather report or flight plan? (5):** an update describes; a recommendation asks for a decision.
9. **The cheapest way to be wrong (15):** test the riskiest assumption before building the product.
10. **The price of being wrong (8):** different errors have different costs, so accuracy isn't value.
11. **Which assumption can sink you? (12):** a model's main use is finding the assumption that matters most.
12. **The menu with 200 dishes (4):** direction means choosing what not to do.
13. **Money has a clock (10):** when cash arrives matters as well as how much.
14. **The beautiful bridge to nowhere (2):** a working solution is worthless if the problem doesn't matter.
15. **Mapping the opportunity (14):** separate the outcome, customer problems and solutions.
16. **Reading the P&L (6):** gross margin shows what is left to run and grow the business.

Mark each: ✔ had it, ~ partly, ✘ blank. Reread only the ✘ pages, and only *after* finishing today.
</details>

---

## Step 2 — Re-derive the end-to-end flow (10 min)

Copy this onto paper and fill in the eight blanks. Each blank is one idea or tool from the course so far.

```mermaid
flowchart TD
    A["A person describes<br/>(1) what kind of event?"] --> B["Sort into<br/>(2) which three trays?"]
    B --> C["Choose the riskiest<br/>(3) what?"]
    C --> D["Run a cheap test with<br/>(4) what fixed in advance?"]
    D --> E["Value per customer =<br/>(5) which four links?"]
    E --> F["Subtract<br/>(6) what would have...?"]
    F --> G["Subtract full cost:<br/>(7) which two groups?"]
    G --> H["Test the case by finding<br/>(8) which value?"]
    H --> I["Recommendation"]
```

<details>
<summary>Filled-in diagram</summary>

```mermaid
flowchart TD
    A["A person describes<br/>a specific past event"] --> B["Sort into outcome,<br/>problem, solution"]
    B --> C["Choose the riskiest<br/>assumption"]
    C --> D["Run a cheap test with<br/>a threshold fixed in advance"]
    D --> E["Value per customer =<br/>events × share × cost × share prevented"]
    E --> F["Subtract what would have<br/>happened anyway"]
    F --> G["Subtract full cost:<br/>one-off and running"]
    G --> H["Test the case by finding<br/>the break-even value"]
    H --> I["Recommendation"]
```
</details>

**Questions to answer without looking:**

1. A model is accurate, the problem is large, and value is zero. Name two different causes.
2. Why can a cheaper model make each case more expensive?
3. Why might the most likely outcome and the expected value differ?
4. What's the difference between closing a product that's unprofitable *fully loaded* and one that's unprofitable on *avoidable* cost?
5. Why does halving the effect you hope to detect make a pilot four times as big?

<details>
<summary>Answers</summary>

1. Nobody can act on it, like the factory with no spare technicians. Or the output doesn't cross the threshold, so the decision stays the same. A third: it would have happened anyway.
2. It fails more often, so more cases go to people, whose time costs more than the model. The cost that matters is per *completed* case.
3. Outcomes are lopsided. A small chance of a big loss drags the average down, and the "most likely" figure ignores it.
4. Fully loaded includes shared costs that remain after closing, so closing may leave the company worse off. If it loses money on avoidable cost alone, closing it helps.
5. The sample needed grows with 1 ÷ (difference)². Half the difference means four times the cases.
</details>

---

## Step 3 — Run it (15 min)

**Check your workbook.** Can you do each of these in under two minutes?

- [ ] Change the price of a model call and see the contribution per case move
- [ ] Change one error cost and see whether the best model changes
- [ ] Show payback and NPV for one project
- [ ] Show one-off and yearly costs separately
- [ ] Find the break-even value of the most important assumption
- [ ] Point to a ledger with a source for each number

Any box you can't tick is your repair job. Fix it today, because Module 4 adds pricing on top.

**Then explain the whole arc in 200 words,** aloud or on paper, to a colleague who has asked: *"How do you decide whether an AI idea is worth doing?"* Don't use the words *NPV*, *counterfactual*, *sensitivity* or *stakeholder*.

<details>
<summary>One version to compare with</summary>

"I start with people who have the problem and ask about the last time it happened. I want an event, a cost, and whatever they do now to cope. Then I count how often it happens in their records, since memory exaggerates.

Before building, I look for the belief that would sink the idea if it were wrong, and find a cheap way to check it. I write down beforehand what result would make me stop.

If it survives, I work out what one customer gains in a month, and take off whatever would have improved without us. Then I add up the full cost: not just building it, but checking it, maintaining it and supporting people for as long as we keep it.

That gives me a range. I look for the one number that matters most, and ask how wrong it could be before the idea stops being worthwhile. If that's close to where we are now, I go and learn more. If it's far away, I ask for the money, and say when I'd give up."
</details>

---

## Step 4 — Quiz (10 min)

> **Why the questions jump around:** Questions in day order let you answer by position. The questions below deliberately cross concept boundaries. Answer each cold.

1. A colleague multiplies four links, each "slightly optimistic" at 20% too high. How far out is the answer, and what would you ask for in place of a single number?
2. A supplier improves its predictions from 60% to 95% certainty on the cases you already act on. What's it worth?
3. A model that does nothing scores 99%. What must be true about the cases? What table would you ask for?
4. A team's map shows the problem "we have no AI assistant", and its P&L shows AI usage growing faster than revenue. What's wrong with the first, and why does it make the second worse?
5. **Cross-concept:** A pilot "succeeded": users love it, errors fell from 6% to 4%, and payback is 5 months on build cost. Name the five questions you'd ask before approving a rollout, and say which one you'd ask first.

<details>
<summary>Answers</summary>

1. 1.2⁴ ≈ 2.07, so it's about **twice** too high. Ask for a ledger: a low, likely and high for each link, with its source, and then a combined range. *(Day 16)*
2. Nothing, if you'd act on them all anyway. It has value only if it changes a decision, for example who goes first when capacity is limited. *(Day 3)*
3. The thing you're looking for is rare, about 1% of cases. Ask for misses and false alarms separately, with the cost of each. *(Day 8)*
4. It's a solution disguised as a problem, because only one thing would solve it. With no real problem behind it, nobody can say what the assistant's usage is *worth*, so the meter runs with no value to set against it. Start from what customers struggle with, then ask whether the usage helps. *(Days 14 and 6)*
5. In rough order:
   - *Compared with what?* Did errors also fall where the tool wasn't used? **(Ask this first. If the improvement would have happened anyway, nothing else matters.)**
   - *How many cases?* Is a fall from 6% to 4% more than luck?
   - *Who was in the pilot?* If they were volunteers, expect less from everybody else.
   - *What's the full cost?* Payback on build cost alone ignores review, upkeep and support.
   - *What adoption is assumed, and where's the break-even?* "Love it" is rung 0. Who has committed something?

   If you asked about model accuracy first, notice the old habit.
</details>

---

## What's ahead

| Day | Topic | What you'll decide or build |
| --- | --- | --- |
| 19 | Roadmaps Made of Outcomes | What to commit to, in what order, and what to leave open |
| 20 | Evals as Business Assurance | The quality level at which a product may launch |
| 21 | Designing for the Wrong Answer | How users find and recover from mistakes |

Today closes the gap between *knowing the tools* and *using them together*. What it opens is the next question: with many valuable problems and one team, what comes first?

---

## Connect it back

You began this arc able to say what an AI system does. You can now say what it's worth, how you know, and what would change your mind. That's enough to win a single argument about a single idea. But direction means choosing among many, over time, with people waiting on your answer. Carry this question into Module 4: **if you could promise leadership only one result this year, what would it be?**

---

← [Day 17 — Drill I: Evidence to Money](./day-17-drill-evidence-to-money.md) &nbsp;|&nbsp; [Day 19 — Roadmaps Made of Outcomes →](../../04-product-and-pricing/days/day-19-roadmaps-made-of-outcomes.md)
