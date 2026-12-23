# Day 34 — Governance as a Control Loop

> **Today's one idea:** Governing AI is ongoing, not a one-off approval.
> **Reading time:** ~60 min · **Prereqs:** Day 20, Day 33
> **Primary source for today:** NIST, *AI Risk Management Framework 1.0* (NIST AI 100-1, 2023), the Core: Govern, Map, Measure, Manage
> **Before you start:** Without looking, explain why "Has the model been approved?" is the wrong question, using the kitchen knife.

## The hook (2–4 min)

Two houses have the same boiler.

In the first, an engineer visited on installation day, tested everything and hung a framed certificate in the hall. It says SAFE. It's dated 2019.

The second has no certificate on the wall. It has a small box that checks the temperature every minute. When it's too cold, it turns the boiler on. When it's too hot, it turns it off. If something's really wrong, it shuts the boiler down and rings a bell.

Which house would you rather sleep in?

Most AI governance is a framed certificate. There's a committee, a form and a signature, and then the system goes out into a world that changes, with nobody watching. **You're an engineer. You already know that what you want is a thermostat.**

## Building the intuition (15 min)

Return to the travel company from Day 20. Its assistant answers 20,000 questions a month. At launch, serious errors were at 1%. The review board spent twelve weeks on it and approved it.

In month 3, the supplier updates its model, and refund errors quietly rise to 4%. The extra 3% costs 3% × 20,000 × £60 = **£36,000 a month**. Everything now depends on when somebody notices:

| How it's governed | Notices after | Extra cost |
| --- | --- | --- |
| Approved once, reviewed each year | 9 months | **£324,000** |
| Checked monthly | Up to 1 month | £36,000 |
| Reference set run weekly | Up to 1 week | about £8,300 |

The twelve-week approval was thorough, sincere and *looking the wrong way*. All its care went in before launch, when the least was known.

Meanwhile, look at the queue outside. The same board reviews everything: 40 uses a year, twelve weeks each. Twenty-four of them are green, things like drafting help and internal search. If each is worth £2,000 a week, and could have started after one week, then the wait costs 24 × 11 × £2,000 = **£528,000**.

So this company has governance that's slow where nothing can go wrong, and absent where something has. Nobody designed it like that. It's what you get when governance means *a gate*.

Now think like the thermostat. What would you need?

- A **setting**: how warm do we want it? (What's acceptable?)
- A **sensor**: how warm is it now?
- A **comparison**: too hot, too cold, or fine?
- An **action** that happens without a meeting.
- Someone who may **change the setting**.

That's a complete system of governance. The rest is paperwork, some of it useful.

## The formal picture (20–25 min)

### Four functions

NIST's framework is voluntary, widely used and free. It describes four functions:

| NIST function | The thermostat | The question | You already have |
| --- | --- | --- | --- |
| **Govern** | Who may change the setting | Who decides, under what rules? | (Today, and Day 40) |
| **Map** | Which room is this? | What's the use, and who's affected? | Yesterday's inventory |
| **Measure** | The sensor | How do we know? | Evals and reference sets (Day 20) |
| **Manage** | The switch | What do we do about it? | The "if breached" column (Day 20) |

```mermaid
flowchart LR
    G["GOVERN<br/>limits, owners,<br/>who may say no"]
    M["MAP<br/>use, people,<br/>harm"] --> E["MEASURE<br/>against the limit"]
    E --> D{"Within<br/>limit?"}
    D -- "Yes" --> E
    D -- "No" --> A["MANAGE<br/>reduce, pause<br/>or stop"]
    A --> E
    T["Something<br/>changed"] -.-> M
    G -.-> M
    G -.-> E
    G -.-> A
    classDef g fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef a fill:#fee2e2,stroke:#991b1b,color:#7f1d1d
    class G g
    class A,T a
```

Govern isn't a step. It surrounds the others. And the loop from Measure back to Measure is where a system spends nearly all its life.

If you need a *certificate* for customers, **ISO/IEC 42001** (2023) sets out requirements for an AI management system, and an outside body can audit you against it. The two fit together: NIST helps you think, and ISO helps you prove. Neither one, by itself, shows that you comply with the EU AI Act.

### Setting the temperature: risk appetite

"We have a low appetite for AI risk" is a sentence that no thermostat can use. Write settings that a machine or a tired manager could apply:

| Area | We won't accept | We'll accept, with controls | Decided by |
| --- | --- | --- | --- |
| **Safety** | Any unsupervised decision that could injure someone | AI advice that a qualified person confirms | Board |
| **Money lost by a customer** | Over £100 without a person involved | Up to 1% serious errors, put right within 2 days | Leadership team |
| **Fairness** | A group's error rate more than twice the average, for over 30 days | Smaller gaps, being worked on | Leadership team |
| **Personal data** | Sending it to a supplier without an agreement | Agreed suppliers, listed uses | Data protection lead |
| **Reputation** | Pretending that AI is a person | AI drafts that a person has read | Head of Communications |

Every number can be argued with. That's its value. The argument happens now, calmly, and not during an incident.

### Three lanes

Yesterday's colours become three routes, each with a *time limit for the reviewers*:

| Lane | Who decides | What's needed | Decision within |
| --- | --- | --- | --- |
| **Green** | The team | Basic rules, a row in the inventory | **1 day** (just tell us) |
| **Amber** | One trained reviewer | One page: harm, limit, test, owner | **1 week** |
| **Red** | A small panel, including someone who can say no | Full assurance table, legal, fairness, incident plan | **4 weeks** |

If the panel misses its deadline, the matter goes up to its boss. It doesn't sit there. A slow review is a failure of governance as surely as a careless one, because it teaches people to go round it.

### Triggers: when to look again

An annual review is a date and not a sensor. Reopen a case when *something changes*:

| Trigger | Example | Do this |
| --- | --- | --- |
| **New model or version** | The supplier updates it | Run the reference set before switching |
| **New purpose** | Forecast is now used for shifts | New row, new lane |
| **New people** | Launch in another country or language | Test for that group |
| **A limit is crossed** | Errors above 1% | The agreed action, automatically |
| **An incident,** here or elsewhere | A rival's bot gives harmful advice | Ask, "Could ours?" |
| **Nothing for 6 months** | | Ask the owner, "Is this still true? Still needed?" |

```python
VOLUME, COST = 20_000, 60  # answers a month, pounds per serious error


def extra_cost(before: float, after: float, months: float) -> float:
    return (after - before) * VOLUME * COST * months


for name, months in (("yearly review", 9), ("monthly check", 1), ("weekly reference set", 12 / 52)):
    print(f"{name:21}{extra_cost(0.01, 0.04, months):9,.0f}")

LIMIT = 0.01


def thermostat(measured: float) -> str:
    if measured <= LIMIT:
        return "carry on"
    return "warn owner" if measured <= 2 * LIMIT else "send refund questions to staff"


for rate in (0.008, 0.015, 0.04):
    print(f"{rate:.1%}: {thermostat(rate)}")
```

### Controls, cheapest first

Prefer controls that don't depend on people remembering:

1. **Remove the possibility.** The assistant *can't* access visa rules, so it can't get them wrong.
2. **Automate the check.** Totals must match before anything's sent.
3. **Make the safe way the easy way.** A company AI tool that's better than the free one.
4. **Ask a person to check.** Useful, costly, and it fades (Day 21).
5. **Write a policy.** The weakest, and by far the most common.

A 40-page policy at level 5 is often a sign that nobody did levels 1 to 3.

### What the board should see

One page, each quarter: how many uses in each lane; limits crossed, and how long each took to fix; what was stopped; decisions waiting beyond their deadline; and **the one risk we're least sure about**. If the page is all green for a year, ask who's filling it in.

## Where it breaks / what it is not (5 min)

**"Governance slows us down."** Bad governance does. Brakes are why cars can go fast. A team that knows its lane and its limit doesn't have to ask permission.

**"We need an ethics board."** Perhaps, for hard questions. But a group that meets every quarter can't run a thermostat, and an ethics board that's never stopped anything is a certificate on the wall.

**"The AI team can govern itself."** It should do most of the *measuring*. But somebody who doesn't gain from the launch must be able to say no. If the same person builds, approves and is paid for shipping, you have a formality.

**"Let's monitor everything."** Then nobody reads it. Three measures that trigger actions beat fifty on a dashboard.

**"We're certified, so we're safe."** A certificate says that you have a management system. It doesn't say that your refund answers are right.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **Board:** "Are our AI risks under control?" | "We have a comprehensive framework." | "Two limits were crossed this quarter. One was fixed in a day. The other took three weeks, which is too long, and here's what we've changed. The one I'm least sure of is staff using tools we don't know about." |
| **CEO:** "Why does it take twelve weeks to approve a chatbot?" | "We have to be thorough." | "It shouldn't. From March, two-thirds of requests will be decided in a day, and only six a year will need the panel. I'm moving the time we save to checking what's already live." |
| **CFO:** "What's the return on governance?" | "You can't put a price on trust." | "On this one assistant, weekly checks cut the cost of a bad update from about £324,000 to £8,000. And faster lanes release about £528,000 a year of delay. The team costs £180,000." |
| **Regulator:** "Show me how you oversee this system." | A policy document. | "Here's its row in the register, the limit, the last six months of results, the day it was crossed, who acted, and what we changed." |

**Three harder trade-offs**

1. **A central team or local owners?** A central team is consistent and becomes a queue. Local owners are fast and drift apart. A common answer is that the centre sets limits, tools and training and decides red cases, and the business owns its uses and decides the rest. Day 40 takes this further.
2. **When a limit is crossed and the business says "not now".** It's the last week of the quarter. Errors are at 1.6%. Pausing costs £50,000. This is the moment when governance becomes real. Agree *beforehand* who may grant an exception, that it's in writing, and that it ends on a date. Then an exception is a decision and not a hole.
3. **Being honest upwards.** If you report crossed limits, some executives will conclude that AI is out of control. If you don't, they'll be right. In your first report, say: "You'll see breaches here every quarter. That's the system working. Worry when you don't."

**Your advantage, again.** You've designed control loops, alerts and rollbacks for years. Most governance is written by people who haven't, which is why it tends to be a gate. Drawing a feedback loop on a whiteboard for a risk committee may be the most useful fifteen minutes you spend this year.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Match the four NIST functions to the parts of a thermostat. Then say why the twelve-week approval didn't prevent a £324,000 loss.

<details>
<summary>Hint</summary>

Which room, how warm, which switch, and who's allowed to touch the dial?
</details>

<details>
<summary>Worked solution</summary>

Map: which room this is (the use and who's affected). Measure: the sensor. Manage: the switch. Govern: who may set the dial, and the rules around it. The approval looked only at the system as it was on launch day. The failure came in month 3 through a supplier's change, and nothing was watching. If you wrote "They should have reviewed it more carefully", you've asked for a better certificate.
</details>

**Exercise 2: Direct application.** Take one red or amber use from yesterday's inventory and build its thermostat on half a page: the limit, the sensor and how often it reads, who's told, what happens automatically, who may grant an exception and for how long. Then answer: if the supplier changed the model tonight, how many days until you'd know?

<details>
<summary>Hint</summary>

If the answer to the last question is "when someone complains", start with the sensor.
</details>

<details>
<summary>Worked solution</summary>

An example: AI that sorts incoming emails at an invented housing charity.

- **Limit:** no more than 1 urgent message in 200 marked "routine".
- **Sensor:** 40 known-urgent messages run through it daily; plus a weekly sample of 100 read by staff.
- **Told:** the duty manager by text, the same hour.
- **Automatic:** if 2 or more of the 40 are missed, all messages go to people in the order in which they arrived.
- **Exception:** the Director of Services, in writing, for 48 hours at most.
- **If the model changed tonight:** known by 9am tomorrow.

Check the arithmetic of your own sensor. Forty clean test messages can only show that the miss rate is likely to be under about 7% (3 ÷ 40, Day 20). That's enough to catch a serious fault, and not to prove 1 in 200. The weekly sample and past records have to do that slower job. Many monitoring plans promise more than their numbers can deliver.
</details>

**Exercise 3: Stretch.** Your new three-lane process has run for six months. All 52 requests went through on time. None was refused. No limits were crossed. The CEO's delighted. What four questions do you ask before celebrating?

<details>
<summary>Hint</summary>

A smoke alarm that's never gone off: no fires, or no battery?
</details>

<details>
<summary>Worked solution</summary>

1. **Are people telling us everything?** Compare the register with spending on AI tools and with network records. If 52 were declared and there are signs of 90, the system measures honesty and not risk.
2. **Do the sensors work?** Plant a known fault in one system (with its owner's agreement) and see whether the bell rings.
3. **Are the limits too loose?** If nothing has come near a limit, perhaps they were set where they'd never be reached.
4. **Has anyone changed their plans because of us?** Ask teams, "Did you drop or alter something, because you knew that it would be red?" A "yes" is good evidence. Refusals may be rare because people prepare better.

Perhaps everything really is fine. But you want to *know* that, and "no alarms" is a finding only once you've tested the alarm. You met the same trap in Day 21's 99.5% approval rate.
</details>

**Exercise 4: Spaced callback (Days 29 and 20).** (a) Compare a bet card with a system's limit and trigger. What do they have in common, and how do they differ? (b) The panel suggests a single "AI quality score above 95%" as the limit for every system. Use Day 20 to explain why not, and offer something better.

<details>
<summary>Hint</summary>

(a) Both are promises made in camp. (b) 95% of what, and at what cost?
</details>

<details>
<summary>Worked solution</summary>

(a) Both are written while everyone's calm, both have a number, and both say what happens without a meeting. They differ in purpose. A bet card asks, **"Should we keep investing?"** and it's used a few times. A limit asks, **"Is it safe to keep running?"** and it's checked for as long as the system lives. A project can pass one and fail the other: a profitable assistant that breaches its fairness limit has to pause.

(b) A single score mixes clumsy wording with wrong refunds, and applies the same bar to a brainstorming tool and to a safety check. Limits come from the cost of each error, so they have to differ. What *can* be the same everywhere is the **method**: every amber or red use must state its worst error, the cost, the limit derived from it, the evidence and the action. Standardise the question, not the answer.
</details>

**Transfer — apply it (all levels):**

> *"For ______ (an AI system), acceptable means ______. We measure it every ______. The last time it changed was ______, and we found out by ______. If it goes wrong tonight, ______ can switch it off without asking anyone."*

## Connect it back

You have a sorted list, and a loop that keeps it true. The loop compares a measurement with a limit, and it's tempting to feel that this makes governance objective. But look at one line in the appetite table: "a group's error rate more than twice the average." Which groups? Which errors? Average of whom? Tomorrow there's no calculation that will decide for you, although there's one that will show you why.

**The question you can now answer:** if a supplier changed your model tonight, who'd know first: you or your customers?

## Suggested readings for today

**Required if you have 15 extra minutes:** NIST, [*AI Risk Management Framework 1.0*](https://doi.org/10.6028/NIST.AI.100-1) (2023), the tables for the **Govern** function. *Skim the categories and mark any that your company couldn't answer today. Three is normal.*

**If you want the deep version:** NIST's [crosswalk between the AI RMF and ISO/IEC 42001](https://airc.nist.gov/docs/NIST_AI_RMF_to_ISO_IEC_42001_Crosswalk.pdf). *Useful when a customer asks about certification: it shows how much of your existing work counts towards it. It was prepared from a late draft of the ISO standard, so confirm clause numbers in the published one.*

---

## Navigation

← **Previous:** [Day 33 — Risk Lives in the Use Case](./day-33-risk-lives-in-the-use-case.md)  
→ **Next:** [Day 35 — Fair to Whom, Explained to Whom?](./day-35-fair-to-whom.md)
