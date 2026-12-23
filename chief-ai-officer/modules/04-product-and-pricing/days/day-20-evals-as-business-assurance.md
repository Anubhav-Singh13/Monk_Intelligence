# Day 20 — Evals as Business Assurance

> **Today's one idea:** A quality threshold should come from the cost of failure.
> **Reading time:** ~65 min · **Prereqs:** Day 8, Day 19
> **Primary source for today:** Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (2023)
> **Before you start:** Without looking, explain the difference between a commitment and a bet on a roadmap, and what you should promise a date for.

## The hook (2–4 min)

A new road bridge is ready to open. The mayor asks the engineer, "Is it safe?"

"It scored 94% in our tests," says the engineer.

The mayor waits. "94% of *what*?"

No one would accept that answer about a bridge. You'd want to hear: "It carries 40 tonnes. The heaviest legal lorry weighs 44, so there's a sign saying 'Max 30' and a barrier that stops anything heavier. We inspect it every six months. Here's who closes it if we find a crack."

That's a different kind of sentence. It covers what the bridge must bear, where the limit is, what enforces it, and who acts. The first answer is a test result. The second is **assurance**.

You already know how to test AI systems better than most people alive. Today is about turning the first kind of answer into the second.

## Building the intuition (15 min)

An invented travel company has an assistant that answers customer questions, 20,000 a month. The team reports a score of **97%** on its test set. Can it launch?

Start at the other end. Forget the score. What happens when an answer is wrong?

| Kind of mistake | Example | Cost each |
| --- | --- | --- |
| **Minor** | Clumsy wording, a missing detail | £2: customer asks again |
| **Serious** | Wrong refund amount | £60: refund, call, goodwill |
| **Unacceptable** | "You don't need a visa" when they do | Not a price. A ruined trip, and perhaps a court case |

And when it's right, it saves about **£3** of staff time.

Now the business can speak. If one answer in twenty is *seriously* wrong (5%), the losses are 5% × £60 = £3 per answer, and the assistant's whole value has gone. So 5% is the **break-even**. It isn't the target.

What should the target be? Say leadership wants to keep at least 80% of the value. Then serious errors may cost at most 20% × £3 = 60p per answer, so the limit is 60p ÷ £60 = **1%**.

That's the number: **no more than 1 serious error in 100 answers.** It came from the value, the cost and a leadership choice. The engineers didn't pick it, and neither did an industry benchmark.

And visas? They don't enter the sum. That's a **limit**: visa questions go to an official source or a person, always. No accuracy score buys an exception.

Now look back at the 97%. Three in a hundred answers were wrong. But *which kind* of wrong? If all were clumsy wording, launch tomorrow. If all were refund amounts, you'd lose £1.80 of every £3. **The score that everybody has been discussing can't answer the only question that matters.**

One more comparison that teams forget: what do your *staff* get wrong today? Suppose it's 1.5%. Then a 1% limit is already stricter than the present. Knowing this changes the tone of the discussion.

## The formal picture (20–25 min)

### From cost to threshold

```math
e_{\max} = \frac{(1 - k) \times v}{c}
```

Here $e_{\max}$ is the highest acceptable rate of a given error, $v$ is the value of a good result, $c$ is the cost of that error, and $k$ is the share of the value you insist on keeping. With $k = 0.8$, $v$ = £3 and $c$ = £60, it's 1%. Setting $k = 0$ gives the break-even, 5%.

With several kinds of priced error, their costs share that 60p allowance between them. Unacceptable errors never enter the formula.

### How much testing is enough?

You test 300 answers and find **no** serious errors. Is the true rate zero? Of course not. A handy result, the **rule of three**, says that with no failures in $n$ cases, you can be about 95% confident that the true rate is below $3/n$. So 300 clean cases support the claim "under 1%", and just barely.

| Serious errors found in 300 | Best estimate | 95% confident it's below |
| --- | --- | --- |
| 0 | 0% | **1.0%** |
| 3 | 1.0% | **2.6%** |

If you find 3, your estimate sits exactly on the limit, but you can't promise the board "under 1%". You need more cases, or a better system.

This is why a 50-question test set, however carefully made, can't support a launch decision on rare, costly errors. The number of cases you need comes from the *limit*, and not from what feels thorough.

### Averages hide people

Overall serious error rate: 1.5%. Close! But split it:

| Type of question | Share of volume | Serious error rate |
| --- | --- | --- |
| Everything else | 95% | 0.9% |
| **Changes for disabled travellers** | 5% | **12%** |

A small group is getting dreadful service, and the average hides it well. Report your results by slice, and choose slices by *who would be harmed* as well as by volume. Set a limit for each important slice, not only for the total.

### When a model marks the homework

With 20,000 answers a month, people can't read them all, so many teams use a language model as the judge. The research behind today's source found that strong judge models agreed with human preferences over 80% of the time, about as often as humans agreed with each other. It also found biases: a judge may prefer the answer in a certain **position**, a **longer** answer, or one from a model **like itself**.

So a judge is a measuring instrument, and instruments need calibrating. Take a sample that experts have marked and see what the judge does:

- Of answers that experts called bad, it flags **70%** (and misses 30%).
- Of answers that experts called fine, it flags **3%** by mistake.

It now flags 4% of all answers. What's the true rate?

```math
\text{true rate} \approx \frac{\text{flagged} - \text{false flags}}{\text{caught} - \text{false flags}} = \frac{0.04 - 0.03}{0.70 - 0.03} \approx 1.5\%
```

Most of what it flags is fine, and it misses nearly a third of what isn't. You can still use it, *with the correction*. Uncalibrated, "4%" would have caused a panic, and "96% pass" might have caused a launch.

A caution: when the true rate is as small as the false-flag rate, this correction is shaky. Use the judge to find suspicious cases and track trends. For the launch decision on serious errors, have people read a sample.

```python
def error_limit(value: float, cost: float, keep: float) -> float:
    return (1 - keep) * value / cost


def corrected_rate(flagged: float, caught: float, false_flags: float) -> float:
    return (flagged - false_flags) / (caught - false_flags)


def clean_cases_needed(limit: float) -> int:
    return round(3 / limit)


limit = error_limit(value=3, cost=60, keep=0.8)
print(f"Break-even {error_limit(3, 60, 0):.0%}, limit {limit:.0%}")
print(f"Clean cases needed: {clean_cases_needed(limit)}")
print(f"True rate behind a 4% flag rate: {corrected_rate(0.04, 0.70, 0.03):.1%}")
```

### The assurance table

This is the document leadership signs. One page, no model names:

| Risk | Limit | How we know | How often | Owner | If it's breached |
| --- | --- | --- | --- | --- | --- |
| Wrong refund | Under 1% | People read 300 a month | Monthly | Head of Service | Refund answers go to staff within 1 hour |
| Poor service to a group | No slice above 2% | Same, by slice | Monthly | Head of Service | That slice goes to staff |
| Visa or legal advice | Never by AI | Blocked by design; 200 trick questions | Every release | Legal | Assistant paused |
| Quality slips unnoticed | Found within 1 week | Reference set | Daily | AI lead | Return to previous version |

The final column is what makes it assurance. A limit with no action attached is a hope with a decimal point.

### Opening in stages

```mermaid
flowchart LR
    A["Test on past cases<br/>300+ per serious risk"] --> B["Shadow<br/>AI answers, staff send"]
    B --> C["Small share live<br/>5% of customers"]
    C --> D["Full release"]
    D --> E["Reference set daily<br/>sample monthly"]
    E -- "limit breached" --> B
    classDef safe fill:#dcfce7,stroke:#166534,color:#14532d
    classDef live fill:#fef3c7,stroke:#92400e,color:#78350f
    class A,B safe
    class C,D,E live
```

Each stage exposes more customers and shows you something the previous one couldn't. Past cases don't contain tomorrow's questions. Shadowing doesn't show how customers react.

## Where it breaks / what it is not (5 min)

**"We scored higher than the benchmark."** Public benchmarks help you make a shortlist of models. They know nothing about your refunds. Passing someone else's exam isn't assurance.

**"The threshold is what the model can achieve."** This is the most common failure, and it happens quietly. The model reaches 97%, so the target becomes 97%. Write the limit down *before* you see the score, as with Day 15's thresholds.

**"One quality score keeps it simple."** It keeps it meaningless. You can fix clumsy wording and raise the score while refund errors get worse. Keep the kinds of error apart.

**"It passed, so we're done."** It passed for that model, with those instructions, on last month's questions. All three will change. An eval is a smoke alarm, not a certificate.

**"More evaluation is always better."** It costs money and time. Spend it where errors are expensive and hard to reverse. For an internal brainstorming tool, a quick look may be enough.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "Is it ready?" | "It's at 97% accuracy." | "On refunds, yes: under 1 serious error in 100, where staff make 1.5. On changes for disabled travellers, no. I propose launching without those, and sending them to staff until we've fixed it." |
| **Board:** "Can you guarantee it won't give wrong advice?" | "The model is very reliable." | "No, and I'd distrust anyone who did. It can't answer visa questions at all. For the rest, we've agreed limits, we check them monthly, and we can switch it off in an hour." |
| **CFO:** "Why are we paying people to read 300 answers a month?" | "It's best practice." | "They cost about £600 a month. Without them, a refund fault could run for weeks at up to £10,000 a week before customers told us." |
| **Sales:** "A competitor's already live. Can we drop the shadow stage?" | "Process is process." | "We can shorten it to one week if we start with 2% of customers. What I won't skip is the refund check. That's the one that would be in the papers." |

(£600 is 300 answers at 5 minutes each, at £24 an hour. £10,000 a week is about 4,600 answers with roughly 1 in 28 seriously wrong, at £60.)

**Three harder trade-offs**

1. **Better than people, but wrong in new ways.** An assistant may halve the total number of errors and still make some that no person would. Customers and regulators may forgive the first kind and not the second. Compare *types* of error with today's process, as well as rates.
2. **Launch now for most, or later for all?** Leaving out a poorly served group protects them from bad answers, and also gives them slower service. If that group is already disadvantaged, "we'll add them later" needs a date, a budget and an owner. Otherwise it's a polite way of saying never.
3. **Who may overrule the limit?** Some day a big customer will be waiting and the result will be 1.3%. Decide *now* who can approve an exception, that it must be written down, and when it expires. If the answer is "nobody", people will find a way round it. If it's "the person whose bonus depends on the launch", you have no limit at all.

**Your unfair advantage.** Most executives can't judge an evaluation, and most evaluators can't speak to a board. You can do both. This may be the quickest route from "the person who explains the technology" to "the person whose *yes* we rely on".

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. Explain where the 1% limit came from, why visas had no percentage, and what the rule of three says.

<details>
<summary>Hint</summary>

Value of a good answer, cost of a bad one, and a leadership choice.
</details>

<details>
<summary>Worked solution</summary>

A good answer is worth £3 and a serious error costs £60, so 5% is the break-even. Leadership wants to keep 80% of the value, which leaves 60p an answer for errors: 60p ÷ £60 = 1%. Visa mistakes can't be priced acceptably, so they're blocked by design and not traded off. The rule of three: no failures in $n$ cases means that you can be about 95% confident the true rate is under $3/n$. If you said that the limit came from what the model could achieve, that's the trap this page is about.
</details>

**Exercise 2: Direct application.** A supermarket uses AI to write 50,000 product descriptions a month, saving 80p each. A typo costs about 10p. A wrong size costs £12 in returns. A wrong allergen could kill someone. (a) Find the break-even and the limit for wrong sizes, if you keep 90% of the value. (b) How many clean cases would you need? (c) What do you do about allergens? (d) Write the assurance table's row for wrong sizes. Or do all of this for your own product, which is better.

<details>
<summary>Hint</summary>

Sizes: value 80p, cost £12. Allergens: don't reach for the calculator.
</details>

<details>
<summary>Worked solution</summary>

(a) Break-even: £0.80 ÷ £12 = **6.7%**. Limit: 10% × £0.80 ÷ £12 ≈ **0.67%**.

(b) 3 ÷ 0.0067 ≈ **450 clean cases**.

(c) AI doesn't write allergen information. It's copied from the supplier's verified data by ordinary software, shown separately, and checked. The text generator should also be stopped from *mentioning* allergens at all, because "nut-free recipe idea!" is just as dangerous.

(d) *Wrong size | under 0.67% | compare the text with the product database automatically, and people check 450 at launch, then 100 a month | monthly | Head of Online | descriptions for that category are withdrawn the same day.*

Did you notice that sizes can be checked by software against the database, on every single item? Whenever a cheap, certain check exists, use it and keep human eyes for what it can't cover.
</details>

**Exercise 3: Stretch.** Version 2 of the travel assistant is ready. Overall it's better: serious errors fall from 1.5% to 1.1%. On changes for disabled travellers, errors rise from 12% to 16%. The team wants to ship. The product lead argues, "It's better for 95% of customers." What do you decide, and what do you ask for?

<details>
<summary>Hint</summary>

Does it have to be all or nothing? And was version 1 acceptable for that group in the first place?
</details>

<details>
<summary>Worked solution</summary>

Neither version is acceptable for that slice: 12% was already six times the 2% limit. So the first action has nothing to do with version 2. **Send those requests to staff today.**

With that done, version 2's effect on the slice no longer reaches customers, and you can consider the rest. For everything else, errors fell from about 0.9% to about 0.3% (1.1% overall, less 5% × 16% = 0.8 points, spread over the other 95%). That's an improvement, so ship it for them.

Then ask for three things: why the slice got worse (often there's too little of it in the test data), a fix with an owner and a date, and a rule that no release goes out if *any* protected slice gets worse without a named person's approval.

"Better for 95%" is how a system ends up reliably failing the same 5%. If those people share a characteristic protected by law, it's also a legal question, which Day 35 takes up.
</details>

**Exercise 4: Spaced callback (Days 15 and 6).** (a) Day 15 said that 30 cases were enough for the tenant test. Why isn't 30 enough here? (b) The evaluation programme costs £3,000 a month. Some of it checks live answers, and some compares new models. Where does each part go in the P&L, and what do you say to someone who wants to cut it to protect the margin?

<details>
<summary>Hint</summary>

(a) What were you trying to tell apart? (b) Delivery today, or building tomorrow?
</details>

<details>
<summary>Worked solution</summary>

(a) The tenant test had to tell 40% from 70%: a big gap in something common. Here you want to rule out something that happens once in a hundred. In 30 cases at a true rate of 3%, three times the limit, you'd see *no* errors about 40% of the time (0.97³⁰ ≈ 0.40). The rarer the event, the more cases you need.

(b) Checking live answers is part of delivering the service, so it's normally a **cost of revenue**. Comparing new models is development, so it's an **operating expense**. Agree the split with finance.

To the person cutting it: "It costs £3,000 a month, on a service that's worth about £48,000 a month after errors, as long as errors stay under the limit. This spending is how we know that they do. If you want to save money, let's automate the checks that software can do, and keep the ones it can't." (£48,000 is 20,000 × £3 × 80%.)
</details>

**Transfer — apply it (all levels):**

> For an AI system you're responsible for: *"A good result is worth ______. The worst mistake that we can price costs ______, so we can accept it at most ______% of the time. The mistake we can't price is ______, and what stops it is ______."* If that last blank says "the model is good", keep going.

## Connect it back

Day 8 gave each error a price. Today that price became a limit, a test, an owner and an action, and your evals became something a board can rely on. Still, at a 1% limit, 200 travellers a month will get a seriously wrong answer. What happens to *them*, in the minute after it arrives, isn't decided by the model or the eval. It's decided by design, and that's tomorrow.

**The question you can now answer:** when someone asks "Is it accurate enough?", what are the three numbers you need before you can reply?

## Suggested readings for today

**Required if you have 15 extra minutes:** Lianmin Zheng and colleagues, ["Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena"](https://arxiv.org/abs/2306.05685) (2023), the section on the judge's limitations. *Read it for position, verbosity and self-enhancement bias. If your team uses a model as a judge, ask which of the three they've checked.*

**If you want the deep version:** NIST, [*AI Risk Management Framework 1.0*](https://doi.org/10.6028/NIST.AI.100-1) (2023), the Measure function. *It puts today's work in a wider governance picture, which Day 34 builds on.*

---

## Navigation

← **Previous:** [Day 19 — Roadmaps Made of Outcomes](./day-19-roadmaps-made-of-outcomes.md)  
→ **Next:** [Day 21 — Designing for the Wrong Answer](./day-21-designing-for-the-wrong-answer.md)
