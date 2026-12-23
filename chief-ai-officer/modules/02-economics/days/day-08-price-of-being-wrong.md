# Day 8 — The Price of Being Wrong

> **Today's one idea:** Different errors have different costs, so accuracy isn't value.
> **Reading time:** ~70 min, or two sittings (stop before *Where it breaks*) · **Prereqs:** Day 3, Day 7
> **Primary source for today:** Agrawal, Gans & Goldfarb, *Power and Prediction* (2022), Chapter 14, "Thinking Probabilistically"
> **Before you start:** Without looking, explain why "10p a document" was misleading, and name the largest cost in that example.

## The hook (2–4 min)

Your smoke alarm has made two kinds of mistake in its life.

Last Tuesday it screamed at your toast. You waved a tea towel and swore at it. The other kind of mistake is the one it hasn't made yet: staying silent during a fire.

Nobody would add these together and say, "It has been 99.7% accurate." One mistake costs you 20 seconds. The other could cost you everything. So alarm makers accept a lot of toast to avoid one silent fire.

Yet in AI meetings, people say "the model is 96% accurate" and everyone nods, as if every mistake cost the same.

## Building the intuition (10–15 min)

An invented factory makes 10,000 washing machines a month. **100** of them have a faulty seal. A camera system flags suspicious machines for a person to check.

- Checking a flagged machine costs **£10**.
- Missing a faulty one costs **£200**: a visit, a new seal and an annoyed customer.

(Fixing a caught seal costs a little too, but we'll ignore that to keep the picture clear.)

Four systems are offered. Rank them by accuracy first.

| System | Faults caught | Good machines flagged | Mistakes in total | Accuracy |
| --- | --- | --- | --- | --- |
| **A:** flags nothing | 0 | 0 | 100 | 99.0% |
| **B:** balanced | 90 | 400 | 410 | 95.9% |
| **C:** cautious to flag | 60 | 40 | 80 | **99.2%** |
| **D:** flags freely | 98 | 1,500 | 1,502 | 85.0% |

System A deserves a moment of appreciation. It does nothing whatsoever, and it's 99% accurate.

By accuracy, C wins, and B looks worse than doing nothing. Now put prices on the mistakes. Predict the winner before reading the last column.

| System | Machines checked | Cost of checks | Faults missed | Cost of misses | **Total** |
| --- | --- | --- | --- | --- | --- |
| A | 0 | £0 | 100 | £20,000 | **£20,000** |
| B | 490 | £4,900 | 10 | £2,000 | **£6,900** |
| C | 100 | £1,000 | 40 | £8,000 | **£9,000** |
| D | 1,598 | £15,980 | 2 | £400 | **£16,380** |

**B is the cheapest, and third out of four for accuracy.** It makes five times as many mistakes as C, but they're toast mistakes.

D shows that you can overdo it. It catches nearly everything, and drowns the inspectors.

## The formal picture (10–15 min)

There are four things that can happen to each case, and two of them are mistakes:

| | Really faulty | Really fine |
| --- | --- | --- |
| **Flagged** | Caught (true positive) | **False alarm** (false positive) |
| **Not flagged** | **Miss** (false negative) | Correctly left alone (true negative) |

You know this table. The business step is to put a price in each box and add up:

```math
\text{error cost} = n_{\text{flag}} \times c_{\text{check}} + n_{\text{miss}} \times c_{\text{miss}}
```

Here $n_{\text{flag}}$ is everything flagged, right or wrong, because each one gets checked; $c_{\text{check}}$ is the cost of a check; $n_{\text{miss}}$ is the number of misses; and $c_{\text{miss}}$ is the cost of a miss.

Now recall [Day 3's umbrella](../../01-intuition/days/day-03-forecast-and-umbrella.md): act when the probability exceeds cost ÷ loss. Here it's £10 ÷ £200 = **5%**. It's worth checking a machine even if it's 19 times more likely to be fine than faulty. That feels wrong, and it's right. Most of what a good alarm flags may well be toast.

So the sequence for choosing a model is:

```mermaid
flowchart LR
    A["Ask the business:<br/>what does each error cost?"] --> B["Set the threshold<br/>from those costs"]
    B --> C["Compare models by<br/>total error cost"]
    C --> D["Check people can handle<br/>the number of flags"]
    classDef biz fill:#fef3c7,stroke:#92400e,color:#78350f
    classDef tech fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    class A,D biz
    class B,C tech
```

Many teams run it backwards. They pick the most accurate model, set a default threshold, and then discover what mistakes cost.

```python
CHECK, MISS, FAULTY = 10, 200, 100
systems = {"A": (0, 0), "B": (90, 400), "C": (60, 40), "D": (98, 1500)}

for name, (caught, false_alarms) in systems.items():
    missed = FAULTY - caught
    accuracy = 1 - (missed + false_alarms) / 10_000
    cost = (caught + false_alarms) * CHECK + missed * MISS
    print(f"{name}: accuracy {accuracy:.1%}, cost {cost:,}")
```

## Going deeper: the worst week, and who pays (10–15 min)

### The bad week

System B misses 10 faults in a normal month, about 2.5 a week. That's £500 a week, and it's in the budget.

One Monday a software update changes how images are compressed. The catch rate drops from 90% to 40%. Of 25 faulty machines that week, 15 now slip through. The **extra** cost is 12.5 × £200 = **£2,500 a week**.

How bad is that? It depends entirely on one thing:

| Time until someone notices | Extra cost |
| --- | --- |
| 1 week | £2,500 |
| 8 weeks | **£20,000** |

And how would you notice? Overall accuracy barely moves. Customers complain, but only after the seal fails, months later. You could re-inspect 100 random machines that B passed, but even in the bad week only about 0.6% of those are faulty, so you'd probably find nothing.

A better way: keep a **reference set** of 50 machines with *known* faults, and run them past the camera every week. Normally it catches about 45. If it catches 20, you know by Monday afternoon.

Suppose that costs £100 a week, or £5,200 a year, and cuts detection from eight weeks to one. It saves £17,500 whenever such a failure happens. So it pays for itself if you expect one more often than **about every three years**. With today's rate of model and software changes, you should.

That's the financial case for evaluation, and you've made it without the word "quality".

### Who pays?

The factory's £200 is *its* cost. The customer whose kitchen floods may face another £350. Count both, and a miss costs £550:

| System | Cost to the company | Cost to everyone |
| --- | --- | --- |
| **B** | £6,900 | £10,400 |
| C | £9,000 | £23,000 |
| D | £16,380 | £17,080 |

Here B still wins, but the picture has changed. The checking threshold falls from 5% to 10 ÷ 550 = **1.8%**, and D, which looked absurd, has overtaken C. If a miss cost everyone more than about £1,400, D would be the right choice.

You won't always choose the "everyone" column. But know both before you choose, and be ready to explain the gap.

## Where it breaks / what it is not (3–5 min)

**"So accuracy is useless."** It's useful when both kinds of mistake cost about the same and both outcomes are common. When one outcome is rare, as faults, fraud and disease are, a high accuracy figure tells you almost nothing.

**"Everything can be given a price."** No. Injury, discrimination and broken law aren't costs to trade against inspection time. Set those as **limits first** ("no system may miss more than X" or "never decide this without a person"), then minimise cost among the options that remain. Module 6 returns to this.

**"The costs are known."** They're usually estimates, and different departments will disagree. That's useful: the argument between operations and customer service about what a miss costs is the conversation the business needed. Try a range, and see whether the winner changes.

**"Costs fall on whoever makes the mistake."** Often they don't. If the customer bears the cost of a miss, your spreadsheet will show it as zero. Ask who pays for each box.

**"This doesn't apply to generated text."** It does. A summary that leaves out something important and one that invents something are different mistakes with different prices. Name the types first, then price them.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **Board:** "What's an acceptable error rate?" | "We're aiming for under 2%." | "It depends on the error. We accept 400 needless checks a month, because each costs £10. We accept 10 missed faults, at £200 each. We accept no missed safety faults: those are always checked by a person." |
| **CEO:** "People make mistakes as well. Why is AI held to a higher standard?" | "Because of public perception." | "Partly for a good reason. A person's mistakes are scattered. A model repeats the same one thousands of times before breakfast. So I want limits on how far one error can spread, as well as on the rate." |

**Correlated errors.** The sums so far assume that mistakes arrive independently. A model update can make them arrive all at once. If misses go from 10 a month to 60 for one week, how soon would you know, and what would it cost? The expected cost tells you which model to choose. The *worst plausible week* tells you what monitoring, limits and insurance you need. Boards care more about the second.

**Who bears the cost?** Your table shows costs to the company. Add a column for costs to customers and the public. If a wrong decision costs you £10 in handling and costs a customer their weekend, an optimiser will happily choose to waste weekends. Regulators, journalists and customers do that second sum even when you don't. Bring the column to the table before somebody else does.

**Set the threshold in public.** Have operations, legal and customer service agree the price of each error, record it with a date and an owner, and review it yearly. When something goes wrong, "we agreed this trade-off, and here's why" is a very different conversation from "the team picked a default".

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. Explain how system A could be 99% accurate and useless, and why B beat C.

<details>
<summary>Hint</summary>

How many of the 10,000 machines were fine to begin with?
</details>

<details>
<summary>Worked solution</summary>

A flags nothing, and 9,900 of 10,000 machines really are fine, so doing nothing is right 99% of the time while missing every fault. B beat C because it swapped expensive mistakes (£200 misses) for cheap ones (£10 checks). It made more mistakes in total, but they cost less. That's today's idea: errors have different prices, so counting them equally misleads you.
</details>

**Exercise 2: Direct application.** A law firm gets 2,000 emails a month, 50 of them urgent. A missed urgent email costs about £400. Checking a flagged email costs £5. Calculate accuracy and total cost for each model, then write two sentences to a managing partner who has been told that model 2 is "98% accurate".

- **Model 1:** catches 45 urgent emails and flags 155 others.
- **Model 2:** catches 30 urgent emails and flags 20 others.

<details>
<summary>Hint</summary>

Flagged emails include the correctly caught ones. All of them get checked.
</details>

<details>
<summary>Worked solution</summary>

| | Mistakes | Accuracy | Checks | Misses | Total |
| --- | --- | --- | --- | --- | --- |
| Model 1 | 5 + 155 = 160 | 92% | 200 × £5 = £1,000 | 5 × £400 = £2,000 | **£3,000** |
| Model 2 | 20 + 20 = 40 | 98% | 50 × £5 = £250 | 20 × £400 = £8,000 | **£8,250** |

"Model 2 is right more often, but it misses 20 of our 50 urgent emails every month. Model 1 misses 5, and the price is about 150 extra emails for someone to glance at, so I recommend Model 1."

Notice that the message never needs the word "recall". Say what happens to emails.
</details>

**Exercise 3: Stretch.** The firm now says that only a senior lawyer may check flagged emails, at £60 each. Does your recommendation hold? At what checking cost do the two models tie?

<details>
<summary>Hint</summary>

Write each total as (checks × c) + misses, and set them equal.
</details>

<details>
<summary>Worked solution</summary>

At £60: Model 1 costs 200 × £60 + £2,000 = **£14,000**, and Model 2 costs 50 × £60 + £8,000 = **£11,000**. Model 2 now wins.

They tie when 200c + 2,000 = 50c + 8,000, so c = **£40**.

The models didn't change. A staffing rule changed the best model. So the real question for the partner is, "Does this truly need a senior lawyer?" If a trained assistant can check for £5, that decision is worth more than any improvement in the model.
</details>

**Exercise 4: Spaced callback (Day 3).** The camera supplier offers an upgrade that gives much better estimates for machines with a 0–4% chance of a fault. The factory checks anything above 5%. What is the upgrade worth?

<details>
<summary>Hint</summary>

Would Ben buy it?
</details>

<details>
<summary>Worked solution</summary>

If the improved estimates all stay below 5%, nothing changes: those machines weren't checked before and won't be now. The upgrade is worth **zero**, however real the technical improvement.

It gains value only if better information moves some machines *across* the line, for example by showing that a group rated 4% is really at 8%. So ask the supplier: "How many machines would cross 5% in either direction?" It's a question they may never have been asked.
</details>

**Exercise 5: CFO and conscience.** An airline uses AI to decide refund claims. Paying a claim that isn't owed costs £150. Wrongly refusing one costs the airline £20 in complaints handling, and costs the *customer* £150. Each month, policy X wrongly refuses 60 and wrongly pays 100. Policy Y wrongly refuses 200 and wrongly pays 20. (a) Which is cheaper for the airline? (b) And counting customers? (c) What do you recommend to the CFO?

<details>
<summary>Hint</summary>

Compute both columns first. In (c), consider what the £20 leaves out.
</details>

<details>
<summary>Worked solution</summary>

| | Airline's cost | Customers' loss | Total |
| --- | --- | --- | --- |
| **X** | 60 × £20 + 100 × £150 = £16,200 | £9,000 | **£25,200** |
| **Y** | 200 × £20 + 20 × £150 = **£7,000** | £30,000 | £37,000 |

(a) Y is £9,200 a month cheaper for the airline. (b) X is £11,800 better overall.

(c) Recommend X, or a third option, and give the reasons in the CFO's terms. Y saves money by refusing people what they're owed. The £20 counts complaints from those who bother, and leaves out regulators, court claims, press and lost customers. A policy that depends on people not complaining is a liability with a delay on it.

The third option is often best: **pay automatically when it's clearly owed, and send every refusal to a person.** If a check costs £5, then looking at a few hundred refusals costs far less than either policy's mistakes. Machines can say yes quickly; a no deserves a second look.
</details>

**Transfer — apply it (all levels):**

> For an AI system you know, write: *"When it wrongly says yes, ______ happens and costs about ______. When it wrongly says no, ______ happens and costs about ______."* Then divide one by the other. If nobody has discussed that ratio, someone set the threshold by accident.

## Connect it back

On Day 7 every error had one price. Now each kind has its own, and "Which model is best?" has become a business question that you're well placed to lead. We did take something on trust, though: that the factory really would have paid £20,000 without the system. Would it? Tomorrow we ask the question every CFO asks sooner or later.

**The question you can now answer:** when is a 96% accurate model worth far more than a 99% accurate one?

## Suggested readings for today

**Required if you have 15 extra minutes:** Agrawal, Gans & Goldfarb, *Power and Prediction* (2022), Chapter 14, "Thinking Probabilistically". *It explores what happens when a system stops saying yes or no and starts giving probabilities, so that someone has to supply the judgement.*

**If you want the deep version:** the same book, Chapter 15, "The New Judges". *It asks who should set the price of errors once prediction is automated. Keep it in mind for Day 40.*

---

## Navigation

← **Previous:** [Day 7 — The Economics of One Case](./day-07-economics-of-one-case.md)  
→ **Next:** [Day 9 — Compared to What?](./day-09-compared-to-what.md)
