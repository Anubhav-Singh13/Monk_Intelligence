# Day 27 — Is Your Data Really a Moat?

> **Today's one idea:** Data is an advantage only if it's usable, hard to copy and improves results.
> **Reading time:** ~60 min · **Prereqs:** Day 25, Day 26
> **Primary source for today:** Agrawal, Gans & Goldfarb, *Power and Prediction* (2022), Chapters 10 and 12, on power
> **Before you start:** Without looking, explain the difference between swapping the motor and redesigning the factory, using Harbour's certificates.

## The hook (2–4 min)

A man tells everyone that his attic is worth a fortune. Forty years of newspapers, every issue, carefully stacked.

A dealer comes to look. "The library has these too," she says. "So does the publisher, in digital form. The bottom third is damp." She turns to go, and stops at a shoebox by the door. "What's this?"

"Oh, nothing. My mother ran the village shop. She wrote down who bought what, every day, for thirty years."

The dealer sits down.

The attic had plenty of paper and one treasure, and the owner was proud of the wrong pile. Most companies that say "our data is our moat" are pointing at the newspapers.

## Building the intuition (15 min)

At Harbour's board meeting, someone says it: "We have **12 million course-completion records**. Nobody can catch us."

Ask the dealer's questions.

**Can we use it?** The contracts say that learner data belongs to the *customer*, and may be used "to provide the service". Training a product for other companies may not be allowed. So perhaps not.

**Does anybody else have it?** Every training company has completion records. They all look alike.

**Would it make the product better?** A completion record says that somebody clicked "Next" forty times. It doesn't say if they can chill a chicken safely. Twelve million of them don't answer the question customers care about.

So: newspapers. Now, is there a shoebox?

A trainer mentions that for six years, human assessors have recorded each food-safety assessment on paper forms: what the worker did, what the assessor asked next, the result, and the reason. There are about **9,000**. And 40 customers have said they'd share the results of their inspections.

That's tiny next to 12 million. But it links **what a person did** with **an expert's judgement** and, for some, **what happened later**. No rival has it, and you can't buy it.

How much is it worth? The team tests its AI assessor with different amounts of this kind of data:

| Assessments used | Wrong decisions |
| --- | --- |
| 1,000 | 3.9% |
| 10,000 | 2.6% |
| 100,000 | 2.2% |
| 1,000,000 | 2.1% |

Look at the shape. The first 10,000 matter enormously. The next 990,000 improve things by half a point. (The figures are invented, but this flattening is common.)

So a rival with 10,000 good examples is *almost as good* as you with a million. How long would it take them to get there? If they assess 500 people a month, 20 months. If they pay experts £4 to judge each one, **£40,000 and a few weeks**.

That's an honest measure of the moat. It's real, and you could step over it.

## The formal picture (20 min)

### Five tests

Ask these about any dataset someone calls an advantage. One "no" usually ends the conversation.

| Test | Question | 12m completions | 9,000 judged assessments |
| --- | --- | --- | --- |
| **1. Rights** | May we use it for this purpose? | Doubtful | Need permission; ask now |
| **2. Relevance** | Does it contain the *outcome* that matters? | No | Yes |
| **3. Scarcity** | Could a rival collect, buy or generate it? | Easily | With time and money |
| **4. Effect** | Does it improve something customers *notice*? | No | Yes, up to about 10,000 |
| **5. Renewal** | Does using the product create more of it? | More of the same | Yes, if we design it to |

### Two numbers for the board

Replace "we have lots of data" with these:

```math
\text{lead in time} = \frac{\text{examples needed for a good-enough product}}{\text{examples a rival can gather each month}}
```

```math
\text{cost to copy} = \text{examples needed} \times \text{cost of each}
```

*Good enough* is the important phrase. A rival needn't match you, only reach the level at which customers stop caring. If they accept anything under 3% wrong, that's roughly 3,600 examples, and not a million.

```python
def error_rate(examples: int) -> float:
    return 0.02 + 0.6 / examples**0.5  # invented curve: 2% can't be removed


def needed(target: float) -> int:
    return round((0.6 / (target - 0.02)) ** 2)


for n in (1_000, 10_000, 100_000, 1_000_000):
    print(f"{n:>9,}  {error_rate(n):.1%}")

good_enough = needed(0.03)
print(f"Good enough at {good_enough:,} examples")
print(f"Lead: {good_enough / 500:.0f} months, cost to copy: {good_enough * 4:,}")
```

On those terms Harbour's lead is about **seven months**, or £14,400. You should be glad to know that before you tell the board it's unassailable.

### The loop: when data does compound

Sometimes using a product creates data that improves the product, which attracts more users. This is a **data feedback loop**. It's the version of the claim that deserves respect, and it needs every link to hold:

```mermaid
flowchart LR
    A["More use"] --> B["More data with<br/>the outcome attached"]
    B --> C["Better results"]
    C --> D["Customers notice<br/>and choose us"]
    D --> A
    B -. "no outcome recorded" .-> X["Loop broken"]
    C -. "already good enough" .-> X
    classDef ok fill:#dcfce7,stroke:#166534,color:#14532d
    classDef bad fill:#fee2e2,stroke:#991b1b,color:#7f1d1d
    class A,B,C,D ok
    class X bad
```

It usually breaks at one of two places. Either nobody records **what happened afterwards**, or the product is already good enough that more data doesn't matter. The first is yours to fix. For Harbour, it means asking each customer to send inspection results, and building it into the contract from day one.

Andrei Hagiu and Julian Wright, who have studied this closely, stress that the advantage depends on whether the value of extra data stays high, whether the data is proprietary, and whether improvements are hard to imitate. They warn that executives often greatly overestimate it.

### General models shift the ground

A large general model arrives knowing a lot. Suppose a new one makes 2.8% wrong decisions on this task with *no* examples from Harbour. Then the first 5,000 examples have just lost most of their value, for everybody. When you value a dataset, compare it with the best general model you can rent **now**, and guess at next year's.

What tends to stay valuable:

- **Outcomes** that happen in the real world and never appear on the internet
- **Private context:** *this* customer's rules, history and exceptions
- **Your evaluation set.** Expert-judged hard cases tell you which model is good enough for your job. They become *more* useful with each new model.

### If not data, then what?

Go back to Harbour's strategy. Which part would a rival find hardest to copy?

| Possible moat | Harbour | Time to copy |
| --- | --- | --- |
| Data | 9,000 judged assessments | About 7 months |
| **Trust** | Two auditors accept its certificates | Perhaps 2 years |
| **Being built in** | Linked to customers' rotas and HR | 6–12 months for *each* customer |
| Cost or scale | Nothing special | — |
| The AI itself | Rented | Weeks |

The strongest advantage isn't data. It's the **auditors' acceptance**, which was action 4 in Day 25's plan, and which nobody mentioned at the board. The data helps to earn it. That's often the right role for data: it supports the moat and isn't one.

## Where it breaks / what it is not (5 min)

**"Data is the new oil."** Burn a barrel of oil and it's gone. Data can be used by many at once, gets stale, and is worth very little without a decision attached. The comparison mostly helps people selling storage.

**"More data is always better."** Up to a point, and then it costs you storage, security, legal risk and time. Data you hold and don't need is a liability in any breach.

**"We'll collect everything now and find a use later."** Without a purpose you can't get proper permission, and you'll probably miss the one field that matters: the outcome.

**"We don't have enough data for AI."** With today's general models, many products need very little to begin. What you need is a few hundred well-judged examples to *evaluate* with.

**"No moat means don't do it."** Plenty of good businesses have none. They're run better, and move faster. It means you shouldn't plan on high margins lasting by themselves.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **Board:** "Isn't our data our moat?" | "Absolutely. Twelve million records." | "The 12 million are records of clicks, and every rival has them. What's rare is 9,000 expert judgements. They'd take a rival about seven months to copy. Our longer lead is that two auditors accept our certificates." |
| **CEO:** "Someone's offered to license our data. Should we?" | "It's an asset, so let's sell it." | "First: may we? The contracts suggest not without consent. Second: would it help a rival? The judged assessments would. I'd refuse those, and wouldn't expect much for the rest." |
| **CFO:** "Why spend £200,000 on a data platform?" | "Data's the foundation for AI." | "I wouldn't, yet. I'd spend £20,000 on digitising the paper assessments and getting customers' permission. That's the data that changes the product." |
| **Investor:** "What stops a big company doing this?" | "Our proprietary AI." | "Not the AI; we rent it. It's two years of work with auditors, and links to customers' rotas. They could do both. We think we'd be in 300 customers by then." |

**Three harder trade-offs**

1. **Asking permission may lose you the data.** If you ask customers whether you can use their assessments to improve the product, some will refuse. Do it anyway, clearly and in plain words. An advantage built on terms that nobody noticed vanishes when somebody notices, and takes the trust with it. Offer something in return, such as comparisons with similar companies.
2. **Share or guard?** Harbour could publish its competence standard and let everyone use it. It would lose some secrecy and might become *the* standard auditors expect. If your moat is trust, openness can deepen it.
3. **Your supplier's loop.** When you use an outside AI, whose product is improving from your usage? Check whether your data can be used for training, and who keeps the corrections. You could be digging someone else's moat (tomorrow, and Day 37).

**Why this conversation needs you.** "Our data is our moat" is hard for most executives to question, because it sounds technical. You can question it kindly and with numbers: how many examples, how many months, how many pounds. It may be the fastest way to show a board that you're thinking about the business.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Name the five tests. Then explain why 9,000 records were worth more than 12 million, and give the two numbers you'd offer in place of "we have lots of data".

<details>
<summary>Hint</summary>

Think of the dealer's questions, in order. The numbers are about time and money.
</details>

<details>
<summary>Worked solution</summary>

Rights, relevance, scarcity, effect, renewal. The 12 million recorded clicks, which every rival has and which say nothing about competence. The 9,000 joined a person's actions to an expert's judgement. The numbers are the **lead in time** and the **cost to copy**, each measured to *good enough* and not to parity. If you wrote "because they're higher quality", go further: higher quality *for which decision*?
</details>

**Exercise 2: Direct application.** Pick a dataset that your company calls valuable, and run the five tests in writing. Estimate the examples needed for a good-enough product, the months a determined rival would take, and the cost to copy. Then write two sentences you'd be willing to say to an investor.

<details>
<summary>Hint</summary>

Start with "What outcome does it record?" If you can't estimate a number, give a range.
</details>

<details>
<summary>Worked solution</summary>

An example, for an invented company that manages heating in office buildings. The dataset is five years of temperature readings from 800 buildings.

- **Rights:** contracts allow use for "service improvement". Good; check with legal.
- **Relevance:** readings alone, weak. Joined to repair records, strong: they show what happened before a boiler failed.
- **Scarcity:** sensors are cheap, but *failures* are rare: about 1,200 in five years.
- **Effect:** predicting a failure two days ahead saves a cold office. Customers would notice.
- **Renewal:** yes, if engineers record the cause of each repair. Today, 30% leave it blank.

Good enough might need 600 failures. A rival with 200 buildings would see about 60 a year: **10 years**. Buying records from a repair firm could cut it to one.

For the investor: *"We've recorded 1,200 boiler failures along with what the sensors showed beforehand, and a new entrant would need several years to see that many. The risk is a repair company deciding to compete, so we're signing agreements with the two largest."*

Rare events are where data moats are most believable. Common ones can be collected quickly.
</details>

**Exercise 3: Stretch.** A rival announces that it's trained on 50 times more data than you, and a customer asks you about it. Your error rate is 2.6%, and theirs is probably about 2.1%. What do you say to the customer, and what do you do inside the company?

<details>
<summary>Hint</summary>

Turn the half-point into something the customer would feel. And ask what *isn't* measured by the error rate.
</details>

<details>
<summary>Worked solution</summary>

**To the customer:** don't argue about data. "On 1,000 assessments, that difference might be five decisions, and we have a person check the doubtful ones. Your inspector accepts our certificate. Has theirs been accepted? Try both on 50 of your own staff, and I'll help you set it up." Offering a fair comparison shows more confidence than any figure.

**Inside:** check the claim against your own curve. If half a point really matters to customers, because of a safety-critical item perhaps, find out *which* cases you get wrong, and collect a few hundred of those. Targeted examples beat volume. If it doesn't matter, don't join a data race. Spend the money on the third auditor.

And watch for the case where you'd be wrong: if they can use the volume for something you can't do, such as a benchmark for every kitchen in the country, that's a new product and not a better error rate.
</details>

**Exercise 4: Spaced callback (Days 22 and 13).** You want customers to share inspection results. (a) What are they giving up, and what could you offer that they'd value? (b) Ask for it in the style of Day 13: write two questions that would reveal whether they'd really do it.

<details>
<summary>Hint</summary>

(a) An inspection report can embarrass someone. (b) Past behaviour, and not "Would you…?"
</details>

<details>
<summary>Worked solution</summary>

(a) They give up some privacy, some staff time, and the comfort of nobody else knowing about a bad result. Offer something worth more: a private comparison with similar kitchens, early warning of topics that inspectors are focusing on, or a lower price per certificate. If nobody accepts any of these, the "renewal" test fails, and so does your loop.

(b)
- *"When your last inspection report arrived, who saw it, and what did they do with it?"* This shows how sensitive it is and who'd have to agree.
- *"Have you ever shared one with a supplier or another company? What happened?"* That's a real precedent, or a real obstacle.

Then ask for a commitment, and not an opinion: "Could you send me the last one, with names removed, by Friday?" Three real reports are worth more than thirty people saying they'd be happy to.
</details>

**Transfer — apply it (all levels):**

> *"The data we're proudest of is ______. It records ______, but not ______. A determined rival could match it in ______ months for about £______. The data we ought to be collecting is ______."*

## Connect it back

Harbour now knows what's special about it: auditors' trust, a place in customers' daily work, and a small shoebox of judgements. It also knows what isn't special, including the AI. That settles an argument that otherwise goes on for years. If you know what sets you apart, you know what to own, and everything else is up for discussion. Tomorrow you'll have the discussion.

**The question you can now answer:** when someone says "Our data is our moat", what two numbers do you ask for?

## Suggested readings for today

**Required if you have 15 extra minutes:** Andrei Hagiu and Julian Wright, "When Data Creates Competitive Advantage… and When It Doesn't", *Harvard Business Review*, January–February 2020. *A clear set of conditions under which customer data does, and doesn't, protect a business.*

**If you want the deep version:** Agrawal, Gans & Goldfarb, *Power and Prediction* (2022), Chapter 10, "Disruption and Power", and Chapter 12, "Accumulating Power". *Who gains when decisions move, and how an early lead can grow.*

---

## Navigation

← **Previous:** [Day 26 — Swapping the Motor or Redesigning the Factory](./day-26-motor-or-factory.md)  
→ **Next:** [Day 28 — Build, Buy or Partner](./day-28-build-buy-or-partner.md)
