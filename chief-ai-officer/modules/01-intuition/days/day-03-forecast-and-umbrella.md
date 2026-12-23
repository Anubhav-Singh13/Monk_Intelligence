# Day 3 — The Forecast and the Umbrella

> **Today's one idea:** A prediction has value only when it changes a decision.
> **Reading time:** ~50 min · **Prereqs:** Day 2
> **Primary source for today:** Agrawal, Gans & Goldfarb, *Power and Prediction* (2022), Chapter 4, "To Decide or Not to Decide"
> **Before you start:** Without looking, say why the route explainer at 96% was worth less than the address checker at 50%. Name the concept that sets the limit.

## The hook (2–4 min)

Two neighbours get the same excellent weather forecast each morning.

Asha walks to work. If rain is likely, she carries an umbrella; if not, she leaves it at home. Ben keeps a tiny umbrella permanently in his bag. He never takes it out, and he never thinks about it.

The forecaster now releases a new model, twice as accurate. How much is it worth to Asha? How much is it worth to Ben?

For Ben it's worth nothing. Not "a little less": nothing. Every morning, whatever the forecast says, he does exactly the same thing. **The forecast is identical. The value is in what happens next.**

## Building the intuition (10–15 min)

Give Asha some numbers. Carrying the umbrella is a nuisance she'd pay £2 to avoid. Getting soaked is an unpleasantness she'd pay £10 to avoid.

If the chance of rain is 50%, leaving the umbrella costs her £5 on average, so she takes it. At 5%, leaving it costs 50p on average, so she leaves it. The tipping point is **20%**, where the risk of a soaking (20% × £10) equals the £2 nuisance.

Now watch what forecasts are worth to her:

| Old belief | New forecast | Old action | New action | Worth anything today? |
| --- | --- | --- | --- | --- |
| 5% | 15% | Leave it | Leave it | No |
| 60% | 95% | Take it | Take it | No |
| 15% | 25% | Leave it | **Take it** | **Yes** |

The biggest jump in the table, 60% to 95%, is useless. The small step from 15% to 25% is valuable because it **crosses the line**.

**Now a factory.** An invented plant has 100 machines. Inspecting one costs £100 and prevents a failure that would cost £1,000. By the same reasoning, inspect whenever the chance of failure is above 10%.

Without a model, the plant knows only that about 5% of machines fail each month. Every machine looks like 5%, which is below the line, so nobody inspects anything. Expected cost: 100 × 5% × £1,000 = **£5,000 a month**.

A new model sorts the machines: 20 have a 21% chance of failing, and 80 have a 1% chance. The average is still 5%. Predict what changes before reading on.

- Inspect the 20 risky ones: 20 × £100 = £2,000
- Accept the risk on the other 80: 80 × 1% × £1,000 = £800
- Expected cost: **£2,800 a month**

The model saves **£2,200 a month**.

Now one more fact: the plant's only two technicians are fully booked until spring. Nobody can inspect anything.

The model is just as accurate, the dashboard is just as red, and the saving is **£0**. The plant is now in Ben's position: whatever the forecast says, it does the same thing.

## The formal picture (10–15 min)

It helps to split a decision into parts that AI people often blur together:

```mermaid
flowchart LR
    D["Data"] --> P["Prediction<br/>How likely is it?"]
    J["Judgement<br/>How much does each outcome matter?"] --> C
    P --> C{"Decision"}
    C --> A["Action"]
    A --> O["Outcome"]
    classDef ai fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef human fill:#fef3c7,stroke:#92400e,color:#78350f
    class P ai
    class J human
```

- **Prediction** fills in something you don't know: a 21% chance of failure.
- **Judgement** is knowing what the outcomes are worth: £100 against £1,000. The model doesn't supply this. Someone in the business must.
- **Action** is what someone, or something, does differently.

When acting fully prevents the loss, you should act if:

```math
p \times L > C \quad\Longrightarrow\quad p > \frac{C}{L}
```

Here $p$ is the probability of the bad outcome, $L$ is the loss if it happens, and $C$ is the cost of acting. The ratio $C/L$ is the **decision threshold**: £2 ÷ £10 = 20% for Asha, and £100 ÷ £1,000 = 10% for the factory.

The **value of a prediction** is then a comparison:

```math
\text{value} = \text{(expected cost of your best decision without it)} - \text{(expected cost with it)}
```

If the best decision is the same either way, the two terms are equal and the value is zero. That covers Ben, the 60% to 95% forecast, and the plant with no spare technicians.

This gives you a powerful opening question for any AI proposal: **"Who will do what differently, and what stops them?"**

## Where it breaks / what it is not (3–5 min)

**"More accuracy is always more valuable."** Only where it moves cases across the threshold. Improvements far from the line change nothing.

**"Then insight and reassurance are worthless."** Be careful. Reassurance can change a decision: a clear scan means no surgery. But if someone says a dashboard "provides insight", ask for the last decision it changed. If nobody can name one, you have your answer.

**"What about generative AI? It writes; it doesn't predict."** Same test, slightly wider. A drafted reply is valuable if someone sends it, or sends it sooner. If staff rewrite every draft from scratch, the action hasn't changed.

**"The threshold is the model's setting."** The threshold comes from costs, so it's a business choice. If your data scientists chose it alone, they have quietly made a business decision for you. Day 8 returns to this.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **COO:** "We've bought the model. Why no savings?" | "Adoption needs time." | "It flags 20 machines a month and we have capacity to inspect none. Two technicians cost £7,000 and would release about £2,200 a month per plant, so we need four plants to justify them." |
| **Board:** "How accurate is our AI?" | "94%." | "Accurate enough to change 200 decisions a month. The next improvement worth paying for is speed, because a third of alerts arrive too late to act on." |

**Fund the action, not just the prediction.** Many AI budgets cover the model and nothing downstream. Insist that every proposal names the person who acts, their spare capacity, their authority to act and the time they have. If any of the four is missing, the model is a cost.

**Who owns the judgement?** Prediction can move to a central AI team, but the payoffs belong to the business. If operations hasn't signed off the cost of a miss and the cost of a false alarm, your team has set business policy without a mandate, and will be blamed for it. Get those two numbers agreed in writing. It's a small document that prevents large arguments, and it's the seed of your governance process in Module 6.

## Try it yourself (10–15 min)

**Exercise 1: Retrieval.** Close the page. State today's idea. Then explain why the factory's model could be perfectly accurate and still save nothing.

<details>
<summary>Hint</summary>

What were the technicians doing?
</details>

<details>
<summary>Worked solution</summary>

A prediction has value only when it changes a decision. With no technicians free, no machine gets inspected whatever the model says, so the outcome is the same as having no model. The bottleneck was the ability to act, not the ability to predict. If you answered "the model might be wrong", reread the question: here it's right, and it still doesn't matter.
</details>

**Exercise 2: Direct application.** A subscription company can phone a customer who may leave. A call costs £15. If the customer was going to leave, the call has a 50% chance of saving them, and a saved customer is worth £120. Find the threshold. Then decide whether each new prediction is worth anything: (a) 10% → 20%, (b) 22% → 35%, (c) 70% → 90%. Explain (c) to a sceptical data scientist.

<details>
<summary>Hint</summary>

Acting no longer prevents the whole loss. What is a call worth, on average, if the customer really was leaving?
</details>

<details>
<summary>Worked solution</summary>

A call to a customer who really is leaving is worth 50% × £120 = £60. So call when p × £60 > £15, which means **p > 25%**.

- (a) 10% → 20%: no call before, no call after. **Worth nothing.**
- (b) 22% → 35%: crosses 25%. **Valuable.**
- (c) 70% → 90%: call before, call after. **Worth nothing.**

For the data scientist: "Your model got better, and we'd still make exactly the same call. Improvements near 25% are worth money; improvements at the top aren't, unless they change who we call first."

If you got 12.5% (£15 ÷ £120), you forgot that calls work only half the time. That's a very common way to overstate the value of AI.
</details>

**Exercise 3: Stretch.** The same company has 400 customers above the threshold, but the team can make only 50 calls a month. Does improving predictions from 70% to 90% matter now? What else could you invest in?

<details>
<summary>Hint</summary>

With limited capacity, the question changes from "should we call?" to "whom do we call first?"
</details>

<details>
<summary>Worked solution</summary>

Now it can matter. With only 50 calls, the best use is the customers most likely to leave, so better *ranking* at the top changes who gets called. The effective threshold is now set by capacity, not by the £15 cost.

But compare it with adding capacity. At least 350 worthwhile calls go unmade each month, so an extra caller, or a cheaper channel such as an automated offer, may beat any model improvement. The best investment in an "AI project" is sometimes not AI.
</details>

**Exercise 4: Spaced callback (Day 2).** A team builds an excellent model for choosing which city to open an office in. The company opens one office every two years. Which of the two ideas, today's or Day 2's, gives the stronger objection?

<details>
<summary>Hint</summary>

Does it change a decision? How often does that decision come around?
</details>

<details>
<summary>Worked solution</summary>

Today's test may pass, because the model could change the choice of city. Day 2's ceiling is the place to push: the **frequency** is once every two years. That doesn't kill the idea automatically, since a single bad office could be very costly, but it means the cost per occurrence has to be large enough to carry the case alone. A one-off analysis is probably better than a product.

Use both tests: Day 2 asks "does it matter?", and Day 3 asks "will anything change?"
</details>

**Transfer — apply it (all levels):**

> Pick an AI output in your organisation: a score, a summary, an alert. Complete: *"When it says ______, ______ now does ______ instead of ______. The thing most likely to stop them is ______."* If the "instead of" blank is hard to fill, you may have found a Ben.

## Connect it back

Day 2 gave you the size of the prize. Today showed that you collect it only when somebody acts differently. That turns a technical question, "How accurate is it?", into a leadership one: "What will change, and who will make it change?" But an organisation could change hundreds of things. Tomorrow we visit a restaurant that tried to offer them all.

**The question you can now answer:** why might a small accuracy gain be worth a fortune in one place and nothing in another?

## Suggested readings for today

**Required if you have 15 extra minutes:** Agrawal, Gans & Goldfarb, *Power and Prediction* (2022), Chapter 4, "To Decide or Not to Decide". *It looks at when making an active decision is worth the trouble at all, which is Ben's question.*

**If you want the deep version:**

- The same book, Chapter 3, "AI Is Prediction Technology". *It sets out the view of AI that today's page relies on.*
- Agrawal, Gans & Goldfarb, ["Prediction, Judgment, and Complexity"](https://www.nber.org/chapters/c14005.pdf) (2019), introduction. *This is the academic version of the split between prediction and judgement. Stop when the maths stops helping.*

---

## Navigation

← **Previous:** [Day 2 — The Beautiful Bridge to Nowhere](./day-02-beautiful-bridge-to-nowhere.md)  
→ **Next:** [Day 4 — The Menu With 200 Dishes](./day-04-menu-with-200-dishes.md)
