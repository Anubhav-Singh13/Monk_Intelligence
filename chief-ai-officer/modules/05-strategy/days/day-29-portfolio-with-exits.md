# Day 29 — A Portfolio With Exits

> **Today's one idea:** Set each bet's kill criteria before funding it.
> **Reading time:** ~60 min · **Prereqs:** Day 15, Day 25
> **Primary source for today:** Rumelt, *Good Strategy/Bad Strategy* (2011), "Proximate Objectives" and "The Science of Strategy"
> **Before you start:** Without looking, explain what the restaurant owner's bread oven would really have cost, and name three things to own at the joins with a supplier.

## The hook (2–4 min)

Climbers on very high mountains use a **turnaround time**. Before they leave camp, while they're warm and thinking clearly, they agree: "If we're not at the top by two o'clock, we go down. Wherever we are."

It's agreed in advance because at ten to two, 100 metres below the summit, after months of preparation and a great deal of money, nobody can decide sensibly. Everything in them says *just a little further*. People have died of that sentence.

AI projects seldom kill anyone. But they have the same shape: early enthusiasm, a summit that always looks close, and tired people deciding whether to carry on. The time to choose your turnaround is in camp.

## Building the intuition (15 min)

Harbour has four AI bets. For simplicity, assume that they're alike. Each costs **£50,000** for a first stage that shows whether it's promising, and **£250,000** more to complete. If it works, it's worth **£1.2 million**. Each has a **30%** chance. (These are invented, and similar numbers for each make the point easier to see.)

**Plan A: commit.** "We believe in all four." Fund them fully: 4 × £300,000 = £1.2 million. On average, 1.2 of them succeed:

- 4 × (30% × £1,200,000 − £300,000) = **£240,000**

**Plan B: commit in stages.** Spend £50,000 on each. Continue only with those that look good. Suppose the first stage tells you perfectly:

- 4 × (−£50,000 + 30% × £950,000) = **£940,000**

They're the same four ideas, with the same luck and the same engineers. **The right to stop was worth £700,000.**

Of course, no first stage is perfect. Suppose yours lets through 90% of the good ones, and also 20% of the bad:

- 4 × (−£50,000 + 27% × £950,000 − 14% × £250,000) = **£686,000**

That's still nearly three times Plan A. And look at what makes the difference: not picking better ideas, but **letting go of the bad ones early**.

Now for the hard part. In Plan B, about seven bets in ten get stopped. Seven teams hear "no". Seven sponsors have to explain. If your company treats each of those as a failure, they'll find ways to keep going, and you'll be running Plan A while calling it Plan B.

One more number, to be shared *before* you begin: even with four decent bets, there's a **24%** chance that none of them works. If leadership doesn't know that at the start, it'll look like incompetence at the end.

## The formal picture (20 min)

### The bet card

Fill in one for each bet, before any money moves:

| | Harbour: price per certified worker |
| --- | --- |
| **We believe** | Customers will pay £25 for a certificate that auditors accept |
| **If we're right** | About £558,000 a year at 30% adoption |
| **First stage** | £50,000; 10 customers; 12 weeks |
| **Continue if** | At least 6 of 10 sign for a year at £20 or more |
| **Stop if** | 3 or fewer sign, *or* no auditor has accepted by week 12 |
| **In between** | One 4-week extension, one named question, no more |
| **Decides** | The CEO, on 12 June, with this card on the table |
| **If nobody decides** | **It stops** |

Good kill criteria share four qualities. They're **observable** (anyone could check), **dated**, **within reach of the evidence** (ten customers can't prove a 2% effect), and **slightly uncomfortable**. If the team smiles as it agrees, they're too soft.

"Stop if it isn't working" isn't a criterion. It's a wish to have one.

### The value of a gate

```math
\text{value of a staged bet} = -c_1 + p\,g\,(W - c_2) - (1 - p)\,b\,c_2
```

Here $c_1$ and $c_2$ are the costs of the two stages, $p$ is the chance the idea is good, $W$ is what a good one is worth, $g$ is the share of good ideas your gate lets through, and $b$ is the share of *bad* ones it lets through by mistake.

This is Day 8's error table with ideas in place of faulty machines. Two kinds of mistake: killing a good bet, and feeding a bad one. Most companies worry aloud about the first and suffer from the second.

```python
from math import comb


def staged(p, first, second, win, good_through=1.0, bad_through=0.0) -> float:
    gain = p * good_through * (win - second)
    waste = (1 - p) * bad_through * second
    return gain - waste - first


p, first, second, win = 0.3, 50, 250, 1200
print("Commit fully   ", round(4 * (p * win - first - second)))
print("Perfect gate   ", round(4 * staged(p, first, second, win)))
print("Realistic gate ", round(4 * staged(p, first, second, win, 0.9, 0.2)))
print("Never stopping ", round(4 * staged(p, first, second, win, 1.0, 1.0)))
for wins in range(5):
    print(f"{wins} succeed: {comb(4, wins) * p**wins * (1 - p) ** (4 - wins):.0%}")
```

Look at "Never stopping". With a gate that lets everything through, staged funding is worth £240,000: exactly the same as Plan A. **A review that never stops anything has no value**, however good the slides are.

### Balance the set, not only the bets

| Question | Why | Harbour |
| --- | --- | --- |
| Are they all the same **size of risk**? | All safe: no change. All bold: nothing to show for a year | One safe, two moderate, one bold |
| Do they **fail together**? | Four bets on one supplier or one belief are a single bet | Three need auditors' acceptance |
| Do they **pay back at different times**? | You need an early result to keep support | The first in 6 months |
| Do they **follow the diagnosis**? | Otherwise it's a list of ideas | "Compete on proof" |

The second row deserves care. If all four of Harbour's bets needed auditors to agree, the chance of *nothing* working wouldn't be 24% but closer to the chance that the auditors say no. When bets share an assumption, **test that assumption first**, before funding any of them. It's the cheapest money you'll ever spend.

As for risk, some companies aim for a split such as 70% on improving what exists, 20% on neighbouring ideas and 10% on bold ones. Treat it as a prompt for discussion, not a law. What's useful is comparing the split you *say* you have with where people really spend their weeks.

### One meeting, three verbs

Hold a portfolio review each quarter. Every bet gets one of three words: **continue**, **stop** or **scale**. "Monitor" isn't a verb here.

```mermaid
flowchart LR
    I["Ideas that fit<br/>the diagnosis"] --> S1["Stage 1<br/>small, 12 weeks"]
    S1 --> G{"Bet card:<br/>criteria met?"}
    G -- "Yes" --> S2["Stage 2<br/>full funding"]
    G -- "No" --> K["Stop, and write<br/>one page"]
    G -- "Nobody decides" --> K
    S2 --> G2{"Results<br/>still true?"}
    G2 -- "Yes" --> SC["Scale"]
    G2 -- "No" --> K
    K -- "people and lessons" --> I
    classDef ok fill:#dcfce7,stroke:#166534,color:#14532d
    classDef stop fill:#fee2e2,stroke:#991b1b,color:#7f1d1d
    class S2,SC ok
    class K stop
```

The arrow from "Stop" back to "Ideas" is what makes this affordable. When a bet stops, its people move to the next one within a fortnight, and one page records what you learned. A stopped bet that leaves no page is a failure. One that leaves a page is a purchase.

## Where it breaks / what it is not (5 min)

**"Setting kill criteria shows a lack of faith."** It shows that you expect to learn something. If no result could change your mind, you don't need a pilot. You need a budget and some luck.

**"We've spent £200,000. We can't stop now."** You've spent it either way. The only question is whether the *next* £100,000 is better spent here or elsewhere. This is the sunk cost from Day 11, at the top of the mountain.

**"We'll know it when we see it."** At ten to two, with the summit in view, you won't.

**"Killing quickly means killing good ideas."** Sometimes, yes. The gate above loses one good idea in ten. That's the price of not feeding all the bad ones. If a good idea needs longer *for a reason you could state in advance*, write it on the card.

**"This is venture capital."** It borrows from it, but investors own shares in companies that live or die by themselves. Your bets share engineers, customers and a brand, and the people you stop today are the ones you need tomorrow.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "Which of these will work?" | "We're confident in all of them." | "I expect one or two of four. If I knew which, I'd fund only those. That's why the first stage costs £50,000 and not £300,000." |
| **CFO:** "So most of this money's wasted?" | "Innovation needs some failure." | "£200,000 buys the answers. After that I'd expect to spend about £400,000 on the ones that pass. Funding all four from the start would cost £1.2 million and return less." |
| **Sponsor:** "Give it one more quarter." | "OK, one more." | "In March we agreed: stop if three or fewer sign. Two signed. What do we know now that we didn't know in March? If something's really new, I'll take it to the review. If it's hope, let's stop well." |
| **Board:** "You've stopped three projects. Is AI failing here?" | "There were some challenges." | "It's what we planned. We spent £150,000 finding out that three ideas don't work, and one is now growing. If I came back having stopped nothing, I'd want you to worry." |

(The £400,000: about 41% of four bets pass, which is 27% good and 14% bad, at £250,000 each.)

**Three harder trade-offs**

1. **The sponsor's pet project.** Sooner or later the criteria will say "stop" to something the CEO loves. How you handle the first one sets the rule for ever. Put the CEO's own project through the process *early*, ideally with the CEO suggesting it. If it's exempt, everyone else will find a reason to be, too.
2. **Strategic bets with no numbers.** Some matter even if you can't value them: learning a skill, or keeping an option open. Allow one or two. Label them, cap the money, and give them kill criteria about *learning*: "Stop if by June we can't say whether X is possible." Otherwise "strategic" becomes the word people use when the figures are bad.
3. **Stopping something that works a little.** Failures are easy. The hard ones earn £40,000 a year and occupy three good people. They'll never fail and never matter. Judge them against the best alternative use of those people, not against zero. Most "zombies" are modest successes.

**What people remember.** Your reputation as an AI leader will rest less on what you started than on how you stopped things: early, for reasons agreed beforehand, with the people looked after. Say publicly, "Lena's team stopped this in nine weeks and saved us £250,000", and then give Lena the best new project. Everybody will be watching what happens to Lena.

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. Why is the turnaround time agreed in camp? What was the right to stop worth, and why was "never stopping" worth the same as committing at the start?

<details>
<summary>Hint</summary>

£940,000 against £240,000. And what does a gate do if it always opens?
</details>

<details>
<summary>Worked solution</summary>

Because near the summit, tired and invested, nobody can judge clearly; criteria have to be set while it's still easy to be honest. The right to stop was worth £700,000 with a perfect gate, or about £446,000 with a realistic one. Staging adds value only when you act on what you learn. If everything passes, you spend the same money as before, with more meetings.
</details>

**Exercise 2: Direct application.** Choose an AI project that's running now, at work or one you know of. Complete a bet card for it, *as if* it were week 1. Then compare it with reality: which criteria would already have been triggered? Name the person who'd decide, and what would happen if they didn't.

<details>
<summary>Hint</summary>

The box people can't fill in is usually "Stop if". Use a number and a date.
</details>

<details>
<summary>Worked solution</summary>

An example, for an invented insurer's internal search assistant, now in month 8:

- **We believe:** staff lose 30 minutes a day looking for policies.
- **Continue if:** 60% of the pilot group use it weekly by week 8, and search time falls by half in a sample of 40.
- **Stop if:** fewer than 30% use it weekly in week 8.
- **Decides:** Head of Operations. **If nobody decides:** it stops.

Reality: weekly use was 22% in week 8. It should have stopped six months ago. No one was asked to decide, so it continued.

What next? Don't announce that it's failed. Offer the owner a fresh card: "Let's give it four weeks and one question. If weekly use among claims staff doesn't reach 40% with the new shortcut, we move the team to the letters project." You're setting a turnaround time late, which is still better than having none.
</details>

**Exercise 3: Stretch.** You're offered a bold bet: £40,000 for a first stage, £400,000 for the second, a 25% chance, and £1 million if it works. (a) What's it worth if you commit in full? (b) With a perfect gate? (c) With a gate that passes 80% of good ideas and 25% of bad ones? (d) For £30,000 more, a better first stage would pass 95% of the good and 10% of the bad. Is it worth paying for?

<details>
<summary>Hint</summary>

Use the formula, in £000. A good one that goes ahead gains 1,000 − 400 = 600.
</details>

<details>
<summary>Worked solution</summary>

(a) 25% × 1,000 − 440 = **−£190,000**. Don't.

(b) −40 + 25% × 600 = **+£110,000**.

(c) −40 + (25% × 80% × 600) − (75% × 25% × 400) = −40 + 120 − 75 = **+£5,000**. Hardly worth doing.

(d) −70 + (25% × 95% × 600) − (75% × 10% × 400) = −70 + 142.5 − 30 = **+£42,500**. Yes: £30,000 more on the test makes the whole bet £37,500 better.

The same idea is terrible, excellent or pointless, depending on **how well you can tell early**. When a bet is bold, improve the test before you improve the product. It's Day 12's value of information, deciding a strategy.
</details>

**Exercise 4: Spaced callback (Days 24 and 15).** Look at Harbour's bet card for the price per certified worker. (a) Which of Day 24's seven parts of a pilot agreement does it cover, and which are missing? (b) Suppose that 5 out of 10 customers sign. The team says, "Nearly there! Let's continue." What does Day 15 tell you to do?

<details>
<summary>Hint</summary>

(a) One document is for the customer, and the other for you. (b) Which box on the card does 5 fall into?
</details>

<details>
<summary>Worked solution</summary>

(a) It has success ("continue if"), length and size, who decides (inside Harbour), and what happens next. Missing: the **guardrail** (say, wrong passes no higher than human assessors), the **price** each customer pays during the pilot, **what we need from them**, and *the customer's* decision-maker. The bet card is a promise you make to yourself. The pilot agreement is one you make with a customer. Every customer bet needs both.

(b) Five is in the "in between" box: neither continue (6) nor stop (3). The card says one 4-week extension with one named question. So find out what the other five have in common. If all five are waiting for the second auditor, the question is "Will the second auditor accept by 10 July?" If they each have a different reason, that's closer to a "no".

What you mustn't do is move the line to 5 because 5 is what happened. You wrote the rule when you were impartial. Trust that person.
</details>

**Transfer — apply it (all levels):**

> *"We're running ______ AI projects. In the past year we stopped ______ of them. The one I'd stop today is ______, because ______. The people on it would be more useful working on ______."* If the second number is zero, start there.

## Connect it back

Everything's on the table: a diagnosis, a redesign, honest advantages, a sourcing plan, and bets with exits. It would fill eighty slides, and nobody would read them. The CEO has ten minutes on Thursday. Tomorrow you'll put the whole of the last five days on one page, and ask for a decision.

**The question you can now answer:** what must be written down before a project starts, so that you can stop it without a fight?

## Suggested readings for today

**Required if you have 15 extra minutes:** Rumelt, *Good Strategy/Bad Strategy* (2011), Part II, the chapter "Proximate Objectives". *On choosing targets close enough to be reached, which is what a good first stage is.*

**If you want the deep version:**

- The same book, the chapter "The Science of Strategy". *It treats a strategy as a hypothesis, to be tested like any other.*
- Rita Gunther McGrath and Ian C. MacMillan, "Discovery-Driven Planning", *Harvard Business Review*, July–August 1995. *The classic article on planning when you have more assumptions than facts.*

---

## Navigation

← **Previous:** [Day 28 — Build, Buy or Partner](./day-28-build-buy-or-partner.md)  
→ **Next:** [Day 30 — The One-Page Decision](./day-30-one-page-decision.md)
