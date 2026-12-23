# Day 35 — Fair to Whom, Explained to Whom?

> **Today's one idea:** Fairness and explanation need a defined audience and decision.
> **Reading time:** ~65 min · **Prereqs:** Day 21, Day 34
> **Primary source for today:** NIST, *AI Risk Management Framework 1.0* (NIST AI 100-1, 2023), Section 3, on fairness, and on explainable and interpretable systems
> **Before you start:** Without looking, name the four NIST functions and the part of the thermostat that each one matches.

## The hook (2–4 min)

A teacher has one flute and three children.

"Give it to me," says Anna. "I'm the only one who can play it."

"Give it to me," says Bilal. "I'm the poorest, and I have no other toys."

"Give it to *me*," says Carla. "I made it."

Each reason is good. Each is a kind of fairness. And there's one flute. (The economist and philosopher Amartya Sen tells a version of this story in *The Idea of Justice*.)

The teacher can't measure the flute more accurately to find the answer. She has to **choose** which reason matters most here, say so out loud, and be ready to look at the other two children.

When somebody asks you, "Is the AI fair?", there's always a flute. Your job is to say who's asking for it, and why you gave it to whom you did.

## Building the intuition (15 min)

Harbour's AI assessment is tested on 1,000 competent kitchen workers. It wrongly fails 62 of them, or 6.2%. The team's quite pleased.

Remembering Day 20, somebody splits the result:

| Group | Competent workers | Wrongly failed | Rate |
| --- | --- | --- | --- |
| English is their first language | 800 | 32 | **4%** |
| English is a second language | 200 | 30 | **15%** |

A competent worker in the second group is almost four times as likely to be failed. They know how to handle chicken safely. They were failed for *hesitating in English*.

Nobody intended it. Nothing in the system says "language". The AI had learned from past assessments that confident, fluent answers go with competence, and in the old data they did.

What would you do? Notice that the first good answer isn't about statistics at all. Offer the assessment in ten languages, and score the *action* ("puts raw chicken on the lowest shelf") and not the fluency. The rate for the second group falls to 5%. **Most unfairness in products is a design fault, and can be fixed like one.**

But not all. Suppose the design is as good as you can make it, and one difference remains. New starters at one kind of kitchen are less experienced, so fewer of them are competent *yet*: 60%, against 80% elsewhere. The AI treats both groups in just the same way: it passes 95% of competent people and wrongly passes 10% of the others. For 1,000 workers in each:

| | Truly competent | Passed | Of those passed, truly competent |
| --- | --- | --- | --- |
| Group A | 800 | 780 | **97%** |
| Group B | 600 | 610 | **93%** |

Is that fair? Both groups face identical error rates. Yet a certificate means *less* for someone from Group B: 7 in 100 holders aren't ready, against 3. An employer who notices might start to doubt all of them, including the 570 who are excellent.

Then make a certificate mean the same for both! You can: be stricter with Group B. But now competent people in Group B are failed more often than those in A. You've moved the unfairness, and not removed it.

This isn't bad engineering. It's arithmetic. **When the underlying rates differ, and predictions aren't perfect, you can't make all of these equal at once.** Researchers proved it in about 2016. Somebody has to choose, and that somebody is you, with other people.

## The formal picture (20–25 min)

### Four things people mean by "fair"

| Meaning | The test | Who tends to ask for it |
| --- | --- | --- |
| **Equal results** | Each group passes at the same rate | Campaigners; some regulators, as a warning sign |
| **Equal chance for the deserving** | Competent people pass at the same rate in each group | **The worker** |
| **Equal meaning** | A pass is equally reliable for each group | The employer; the diner |
| **Same process** | Everyone gets the same questions and rules | Managers; lawyers |

They pull against one another. Alexandra Chouldechova, and separately Jon Kleinberg, Sendhil Mullainathan and Manish Raghavan, showed that the second and third (together with equal *wrong* passes) can't all hold, except in special cases: when the groups' real rates are the same, or the predictions are perfect.

### Choosing: follow the harm

You can't have them all, so ask who's hurt by each error and how badly:

| If… | Give most weight to… | Example |
| --- | --- | --- |
| A wrong "no" ruins someone's chances | **Equal chance for the deserving** | Jobs, loans, certificates |
| A wrong "yes" hurts others | **Equal meaning** | Safety checks |
| You're sharing out help | Equal *need*, equal help | Health, benefits |
| Past data reflects past unfairness | Look hard at results, and at the data | Hiring |

For Harbour, both of the first two apply. A reasonable decision: *hold wrong passes to the same strict limit for everyone, because diners' health isn't negotiable. Then work to make wrong fails equal, because they cost people work. Give anybody who fails a quick second chance with a human.* The third part takes the sting out of the conflict. **When you can't make errors equal, make them cheap to correct.**

### Where unfairness gets in

A famous example, published in *Science* in 2019: a widely used American system chose which patients should get extra care. It predicted future health **costs** as a stand-in for health **needs**. But less money was being spent on Black patients who were equally ill. So the system judged them healthier than they were. The researchers estimated that correcting this would raise the share of Black patients among those given extra help from 17.7% to 46.5%.

The model predicted costs accurately. It was the *target* that was unfair. No accuracy test would have found it.

| Door | Question to ask |
| --- | --- |
| **The target** | Are we predicting what we care about, or something easier to measure? |
| **The data** | Who's missing? Whose past treatment are we copying? |
| **The features** | What stands in for something else? A postcode can stand in for ethnicity |
| **The threshold** | Who's just below the line? |
| **The use** | Does somebody trust it more for some people than for others? |

This is why "We don't use ethnicity, so we can't be biased" is wrong. Removing the column also removes your ability to *check*. You may need to collect sensitive data, carefully and lawfully, in order to test for fairness. Take legal advice on how.

### Small groups, big caution

With 200 people in the second-language group, 15% has a margin of about ±5 points, so the gap from 4% is real. With 20 people, it would be about ±16, and you'd know almost nothing. If a group is too small to measure, don't write "no issue found". Write "**not yet known**", collect more, and check those cases by hand meanwhile.

```python
from math import sqrt


def group(size: int, competent_share: float, pass_good: float, pass_bad: float) -> tuple[float, float]:
    good = size * competent_share
    passed_good = good * pass_good
    passed = passed_good + (size - good) * pass_bad
    return passed, passed_good / passed


for name, share in (("A", 0.8), ("B", 0.6)):
    passed, reliable = group(1000, share, 0.95, 0.10)
    print(f"Group {name}: {passed:.0f} pass, {reliable:.0%} of them competent")

for people in (20, 200, 2000):
    print(f"{people:5} people: 15% plus or minus {200 * sqrt(0.15 * 0.85 / people):.0f} points")
```

### Explained to whom?

"Is it explainable?" has the same fault as "Is it fair?" Explained to *whom*, so that they can do *what*?

| Audience | What they need to do | A useful explanation |
| --- | --- | --- |
| **The worker who failed** | Improve, or object | "You left the cooked rice out for over two hours. Here's a 10-minute lesson. If you think we got it wrong, press here and a person will look by tomorrow." |
| **Their manager** | Plan the rota | "Not ready for unsupervised work. One topic to repeat. Usually done in 2 days." |
| **The auditor** | Trust the system | Standards, error rates by group, sampling, changes |
| **Your engineers** | Fix it | Logs, features, similar cases |
| **A regulator or court** | Judge if it was proper | Purpose, evidence, decisions, who approved |

NIST separates *transparency* (what happened), *explainability* (how) and *interpretability* (why, and what it means to this person). For the worker, a chart of model features is useless, though it may be perfectly accurate. **The test of an explanation is whether the person can act on it.**

Two warnings. A language model asked to explain its answer will produce something fluent, which may not be how the answer was reached. So base explanations on recorded facts: which rule, which evidence. And if you can't give an affected person a real reason for a serious decision, that's a strong argument against using that system for that decision.

## Where it breaks / what it is not (5 min)

**"We'll measure fairness and optimise for it."** Which one? A dashboard with nine fairness measures is a way of not choosing.

**"The human process was biased too."** Often true, and a good argument for comparing the two. But one unfair manager affects 30 people. A system affects 30,000, in the same direction every time.

**"Equal treatment is fair treatment."** The same test, in English, for everybody treated everyone identically. That was the problem.

**"There's a fixed legal test."** In the USA, a rule of thumb compares selection rates and looks harder if one group's is below four-fifths of another's. It's a warning light and not a verdict, and other countries work differently. In the UK, a rule that seems neutral but puts a protected group at a disadvantage may be unlawful unless it can be justified. Ask a lawyer early.

**"It's a technical matter for the data team."** They can show you the options and their costs. Choosing between Anna, Bilal and Carla isn't their job, and it's unfair to leave them with it.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **Board:** "Is our AI biased?" | "No, we tested it." | "We found one serious gap: competent workers with English as a second language were failed at 15%, against 4%. We've brought it to 5% by offering ten languages. For workers over 60 we don't yet have enough cases to say, so a person reviews every fail." |
| **CEO:** "Which definition of fair are we using?" | "Industry best practice." | "Safety first, so the same strict limit on wrong passes for everybody. Then equal chances for competent people. Those two can conflict, and where they do, we give a second attempt with a human. I'd like you to approve that choice, because it's a value and not a calculation." |
| **Head of Sales:** "Ten languages costs £40,000. Is it needed?" | "It's the right thing to do." | "It's right, and one customer in three employs mostly second-language staff. Without it, we fail their good people and they leave us." |
| **Journalist:** "Why did your AI fail this man?" | "We can't comment on the algorithm." | "I can't discuss one person, but everybody who fails is told exactly why, and can have a person look at it within a day. About one appeal in five succeeds, and we publish that." |

(The figures for appeals and costs are invented.)

**Three harder trade-offs**

1. **What fairness costs, and who pays.** Making things equal for one group may add cost, or slightly raise errors for another. Say so. "This will cost us £40,000 and slow the average assessment by a minute" is a decision that people can own. "It's free" will be found out.
2. **Publish, or stay quiet?** If you publish error rates by group, someone will write a critical article. If you don't, someone may write a worse one later. There's no rule. But decide *as if it will become known*, because it usually does.
3. **When the answer is not to use it.** Sometimes the target can't be measured fairly, the data can't be repaired and the affected people can't object. Then the correct design is no AI, or AI in a different place: helping people to prepare, for instance, and not judging them. Being known as the AI leader who said that once is worth a great deal.

**Who should be in the room?** The people affected. Not in the abstract: six kitchen workers, paid for an hour, asked, "If this failed you, what would you want to know, and who would you want to talk to?" You'll learn more than from any fairness toolkit. It's Day 13 again, with higher stakes.

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. What does each of the three children stand for? Then name the four meanings of "fair" and explain, in one sentence, why an AI can't usually satisfy them all.

<details>
<summary>Hint</summary>

Results, chance, meaning, process. And what was different about Group B?
</details>

<details>
<summary>Worked solution</summary>

Each child has a different, valid reason: who can use it best, who needs it most, who earned it. More measurement won't settle it; somebody has to choose. The four: equal results, equal chance for the deserving, equal meaning of a decision, and the same process. When the groups' real rates differ and predictions aren't perfect, making one equal forces another apart. If you wrote "because the data is biased", that can also be true, but the conflict remains even with perfect data on the past.
</details>

**Exercise 2: Direct application.** Choose an AI system that affects people, at work or in public life. Write: (a) who might be treated worse, and through which of the five doors; (b) which meaning of fair you'd put first, and which you'd knowingly give up; (c) the explanation that an affected person would receive, in under 50 words, including how to object.

<details>
<summary>Hint</summary>

For (c), read it as if you'd just had bad news. Would you know what to do next?
</details>

<details>
<summary>Worked solution</summary>

An example: AI that chooses which tenants get a visit about damp, for an invented housing association.

(a) People who report less: older tenants, those with little English, those who are afraid of complaining. **Door:** the target. It predicts *complaints*, not *damp*.

(b) First: equal help for equal need. Two flats with the same damp should have the same chance of a visit. Give up: "same process", because we'll have to go looking for people who don't report. We'd test it by inspecting 100 flats at random, and comparing.

(c) *"We haven't booked a visit because your last report mentioned one small patch. If it has grown, if anyone at home has breathing problems, or if you think we're wrong, call or text this number and we'll come within 5 days. You don't need to give a reason."*

Look at the last sentence of (c). An objection that needs a good argument helps only people who are good at arguing.
</details>

**Exercise 3: Stretch.** A bank's AI approves loans. Group P is approved at 60% and Group Q at 40%. The data team says, "Among people who'd repay, both groups are approved at 90%. So it's fair." A campaign group says, "Forty is less than sixty. It's biased." Who's right? What would you investigate, and what would you say in public?

<details>
<summary>Hint</summary>

Two meanings of fair. Then ask how anyone knows who "would repay".
</details>

<details>
<summary>Worked solution</summary>

Both are right about the measure they've chosen. The bank is using *equal chance for the deserving*, and the campaigners *equal results*. The difference comes from different repayment rates **as recorded**.

That last phrase is where to dig:

- **How do we know who'd repay?** Only people who *got* loans have a record. Past refusals never had the chance. If Group Q was refused more in the past, its good payers are invisible.
- **Why would the rates differ?** Lower or less regular incomes, higher prices charged in the past, or shorter credit histories. Some of these the bank can take into account more fairly, for example by using rent payments as evidence.
- **Is there an equally good model with a smaller gap?** Often there is, and nobody looked. In law, that may matter a great deal.

In public: *"The gap is real, and we don't think that our present data tells the whole story. Among customers with similar records, we treat both groups alike. But we know some good customers have thin records. From next month, we'll count rent payments, and lend to a small group that we'd previously have refused, to find out who we've been missing. We'll publish what we learn in October."*

It doesn't claim victory. It says what's known, what isn't, and what happens next.
</details>

**Exercise 4: Spaced callback (Days 30 and 21).** (a) Put Harbour's fairness choice into a decision request for the leadership team in under 80 words, in Day 30's style. (b) Harbour offers human review to anyone who fails. Use Day 21's four conditions to check whether that review is real.

<details>
<summary>Hint</summary>

(a) Request, reason, cost, what we're giving up, stop or review date. (b) Time, information, authority, a reason to stay alert.
</details>

<details>
<summary>Worked solution</summary>

(a) *"We ask you to approve today: one strict limit on wrong passes for everybody, and £40,000 to offer ten languages and a human second look within a day. Competent workers with English as a second language are failed almost four times as often. We can't make every measure of fairness equal. We're putting diners' safety first, then equal chances for competent workers. We'll show you results by group on 30 June, and pause the AI for any group above twice the average."*

(b)
- **Time:** is there an hour for each review, or four minutes between other jobs?
- **Information:** does the reviewer see what the worker actually did and said, or only the score?
- **Authority:** can they overturn it alone, without explaining themselves to a manager?
- **A reason to stay alert:** do they see how often reviews change the result? Is anyone checking samples?

If almost no appeal succeeds, that isn't proof that the AI is right. It may be the 99.5% again.
</details>

**Transfer — apply it (all levels):**

> *"Our AI decides ______ about ______. It's most likely to be wrong for ______, because ______. We've chosen to be fair in the sense of ______, and we've accepted that ______. Someone who disagrees can ______."*

## Connect it back

Three days of governance: know the use, keep watching, and choose openly whom you're being fair to. In all of them, the AI gave an *answer*, and somebody acted on it. That's about to change. The newest systems don't only advise. They send the email, move the money and book the engineer. When the AI is the one that acts, what happens to oversight? Tomorrow you'll decide how long the rope should be.

**The question you can now answer:** when someone asks "Is it fair?", what do you ask back?

## Suggested readings for today

**Required if you have 15 extra minutes:** NIST, [*AI Risk Management Framework 1.0*](https://doi.org/10.6028/NIST.AI.100-1) (2023), Section 3, the parts on "Fair – with Harmful Bias Managed" and "Explainable and Interpretable". *Short, careful definitions that you can use in a policy.*

**If you want the deep version:**

- Ziad Obermeyer and colleagues, ["Dissecting racial bias in an algorithm used to manage the health of populations"](https://doi.org/10.1126/science.aax2342), *Science* 366, 2019. *The best-known case of an unfair target. Read the abstract and first page.*
- Jon Kleinberg, Sendhil Mullainathan and Manish Raghavan, ["Inherent Trade-Offs in the Fair Determination of Risk Scores"](https://arxiv.org/abs/1609.05807) (2016), or Alexandra Chouldechova, ["Fair prediction with disparate impact"](https://arxiv.org/abs/1703.00056) (2017). *The proof that you have to choose. The introductions are readable.*

---

## Navigation

← **Previous:** [Day 34 — Governance as a Control Loop](./day-34-governance-as-a-control-loop.md)  
→ **Next:** [Day 36 — How Much Rope for the Agent?](./day-36-how-much-rope.md)
