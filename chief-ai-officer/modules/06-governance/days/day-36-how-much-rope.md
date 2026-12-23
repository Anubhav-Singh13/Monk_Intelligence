# Day 36 — How Much Rope for the Agent?

> **Today's one idea:** Autonomy should reflect consequence, reversibility and oversight.
> **Reading time:** ~60 min · **Prereqs:** Day 21, Day 34
> **Primary source for today:** Parasuraman, Sheridan & Wickens, "A Model for Types and Levels of Human Interaction with Automation" (2000)
> **Before you start:** Without looking, name the four meanings of "fair", and say why an AI usually can't satisfy all of them.

## The hook (2–4 min)

A new assistant starts work for you on Monday. They're bright, fast and keen.

On the first day you say, "Show me what you'd write, and I'll send it." By week three it's, "Send the routine ones, and copy me in." In month four: "You deal with anything under £100. Tell me on Fridays." After two years they run the diary, the suppliers and half your life. They still can't sign for the mortgage.

Nobody asked, "Is this assistant autonomous?" You gave **different rope for different tasks**, let it out as trust was earned, and kept some of it in your own hand for ever.

Now listen to how companies talk about AI agents: "Should we let it run autonomously?" As if there were one rope, and one switch.

## Building the intuition (15 min)

An invented online shop has an agent that handles 10,000 customer requests a month. It can take five kinds of action. Each time, a human check costs £1.50, and catches 90% of mistakes.

| Action | Wrong how often? | Cost if wrong | Expected loss with no check | Loss with a check, plus £1.50 |
| --- | --- | --- | --- | --- |
| Look up an order | 1% | about 10p | almost nothing | £1.50 |
| Send a reply | 2% | £2 | 4p | £1.50 |
| Refund about £30 | 2% | £30 | **60p** | £1.56 |
| Refund about £600 | 2% | £600 | £12.00 | **£2.70** |
| Change a customer's bank details | 0.5% | £8,000 | £40.00 | £5.50 |

The first three should run by themselves. Checking a £30 refund costs more than the mistakes it would catch. The £600 refund clearly deserves a person.

Where's the line? It's where the check pays for itself:

- £1.50 ÷ (2% × 90%) ≈ **£83**

So: "The agent may refund up to about £80." That isn't a feeling. It's Day 8's threshold, used on an action and not on a prediction.

And the bank details? The sum says that a check would do. But don't stop at the sum. That action is precisely what a criminal would try to trigger, on purpose, again and again. The 0.5% is an *accident* rate, and says nothing about an attack. So the agent **can't** do it, at any price. A customer has to do it, after proving who they are.

One product, five actions, three different ropes. The question "Is the agent autonomous?" has quietly disappeared.

## The formal picture (20–25 min)

### Autonomy isn't one dial

In 2000, long before language models, Parasuraman, Sheridan and Wickens studied automation in aircraft and control rooms. They found it helpful to separate four *types* of work, each of which can be automated to a different *level*:

| Type of function | The shop's agent | How much automation? |
| --- | --- | --- |
| **Gathering information** | Read the order, the policy, the history | High |
| **Analysing it** | "This looks like a late delivery" | High |
| **Choosing what to do** | "Refund £45" | Medium: depends on the size |
| **Doing it** | Pay the money | **Depends on consequence** |

They described levels from "the human does everything" to "the computer decides everything and ignores the human". For business use, five are plenty:

| Rope | The agent… | Suits |
| --- | --- | --- |
| **0. Never** | Has no access | Bank details, deleting records, legal commitments |
| **1. Suggests** | Drafts; a person does it | New tasks; rare, costly ones |
| **2. Asks** | Prepares it; acts on a "yes" | £600 refunds |
| **3. Acts and reports** | Does it, tells someone, can be undone | £30 refunds |
| **4. Acts** | Does it; sampled later | Looking things up |

### Three questions, in order

1. **Consequence.** What's the worst that a wrong action could do, and to whom?
2. **Reversibility.** Can we put it right completely, and how fast? Money can be recovered. An email can't be unsent. An insult can't be unsaid.
3. **Oversight.** Would somebody notice in time?

A useful rule comes out of these: **before you ask for more accuracy, ask for more reversibility.** A refund that waits one hour before it's paid can be cancelled. The same agent, with a one-hour delay, can safely have a longer rope.

### Small mistakes in a long chain

Each step of an agent's task may be 98% reliable. Ten steps in a row succeed only

```math
0.98^{10} \approx 82\%
```

of the time, if errors are independent and nobody corrects them. You know this. Your colleagues don't, and they've seen a demonstration that worked. So keep chains short, put a check at the points where a mistake would become expensive, and judge an agent on **finished tasks** and not on steps.

### Limits on speed as well as size

People make mistakes slowly. An agent that misunderstands a policy can make 300 wrong refunds of £30 in an hour: £9,000 before anyone's finished lunch. A limit on *each* action isn't enough. Set limits on the **total**:

| Limit | Example |
| --- | --- |
| Each action | £80 a refund |
| Each customer | 2 refunds a month |
| Each hour, in total | £1,000, then stop and ring someone |
| Unusual pattern | 5 times the normal rate: stop |
| Off switch | One named person at any hour, no meeting |

With the hourly limit, the worst accidental hour costs £1,000 and not £9,000. Engineers call this **limiting the blast radius**. Put these limits in ordinary software *outside* the model. An instruction in a prompt that says "never refund more than £80" is a request.

```python
def loss(rate: float, cost: float, check: bool, check_cost: float = 1.50, caught: float = 0.9) -> float:
    return rate * cost * (1 - caught) + check_cost if check else rate * cost


def rope(rate: float, cost: float, attack_target: bool = False) -> str:
    if attack_target:
        return "never"
    return "ask first" if loss(rate, cost, True) < loss(rate, cost, False) else "act"


actions = {
    "look up order": (0.01, 0.10, False),
    "refund 30": (0.02, 30, False),
    "refund 600": (0.02, 600, False),
    "change bank details": (0.005, 8000, True),
}
for name, (rate, cost, target) in actions.items():
    print(f"{name:20}{rope(rate, cost, target)}")

print(f"Check refunds above {1.50 / (0.02 * 0.9):.0f} pounds")
print(f"Ten steps at 98% each: {0.98**10:.0%}")
```

### Letting the rope out

Autonomy is earned for each action, and can be withdrawn:

```mermaid
stateDiagram-v2
    direction LR
    Suggests --> Asks: 200 cases, under 5% edited
    Asks --> Acts: 300 clean cases
    Acts --> Asks: limit hit, new model
    Asks --> Suggests: serious error
```

Notice two things. The numbers are agreed *beforehand*. And a **new model version drops the agent down one level** until it has passed the tests again. It may be cleverer than the old one. It's still a new assistant on its first Monday.

Watch "under 5% edited" carefully. If people approve 99.5%, Day 21 has already told you that it may show trust, or tiredness. Plant some errors before you promote.

### Who did it?

Every action needs a record that a person can follow: what was asked, what the agent saw, what it did, under whose authority, and how to undo it. Give agents **their own identity**, never a borrowed human login. "It was done by Priya's account" is a sentence you don't want to say to an auditor. Or to Priya.

## Where it breaks / what it is not (5 min)

**"A human approves everything, so it's safe."** At 10,000 requests a month, that's £15,000 and a tired team. You'd be spending attention on 30p problems, with none left for the £600 ones.

**"The newer model is much better, so let it do more."** Better at what? A stronger model may complete more tasks, and also find more creative ways to misunderstand one. Rope follows evidence on *your* task.

**"Agents are just employees."** The comparison helps with trust and misleads elsewhere. An agent can't be embarrassed, won't notice that something feels odd, and can make the same mistake ten thousand times. And it can't be held responsible. You can.

**"Let's start with full autonomy in a pilot, to see what it can do."** Start at *Suggests*, on real work. You'll see nearly everything that it can do, and pay for none of it.

**"No agent should ever act alone."** People already let software act alone: standing orders, spam filters, stock reordering. The issue is consequence, and not the word "AI".

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "Rivals have autonomous agents. Why don't we?" | "We're being careful." | "We do. Ours handles look-ups, replies and refunds up to £80 by itself: about 85% of requests. It asks before larger ones. I'd move the line to £150 once 300 cases in a row are clean." |
| **CFO:** "What's the most this could lose us?" | "It's very accurate." | "By accident, £1,000 in an hour, and then it stops and rings the duty manager. We tested that last Tuesday. Without the limit it'd have been £9,000." |
| **Board:** "Who's responsible if it does something wrong?" | "The vendor." | "The Head of Service owns it, and can switch it off without asking me. It has its own login, so we can see everything it did. We'd put the customer right first and argue with the supplier later." |
| **COO:** "Can we drop the approvals? They slow us down." | "Not yet." | "For refunds under £80, they're gone. For large ones, each check costs £1.50 and saves about £9. I'd keep those, and shorten the wait to ten minutes." |

(£12.00 without a check, against £2.70 with one, saves £9.30.)

**Three harder trade-offs**

1. **Customers' dignity.** Some decisions could be automated safely and still shouldn't be: refusing a bereaved person's request, or ending somebody's contract. The sum says yes, and your sense of decency says no. Listen to the second one, write it down as a rule, and don't pretend that it came from the spreadsheet.
2. **Agents that talk to other agents.** Your buying agent negotiates with a supplier's selling agent. Each stays within its limits, and together they agree to something that no person wanted. Limits on single agents don't cover this. Until you have evidence, keep a person at the point where a *commitment* is made.
3. **Who loses their practice?** If the agent takes all the £30 refunds, new staff will meet their first difficult customer with no experience of easy ones. Deciding what *not* to give the agent is also a decision about training.

**Architecture is policy.** Most of today's rules live in code: permissions, limits, delays, logs. If you design those, you're writing the company's policy on delegation, whether or not anyone has noticed. Bring it to the leadership team as such: "Here are the five things our agent may do, and the three it may never do. Do you agree?" They'll thank you, because no one has ever put it to them so clearly.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Name the five lengths of rope and the three questions. Then explain why the bank-details action was set to "never", although the sum favoured a check.

<details>
<summary>Hint</summary>

Accidents have a rate. What do attackers have?
</details>

<details>
<summary>Worked solution</summary>

Never, suggests, asks, acts and reports, acts. Consequence, reversibility, oversight. The sum used an accident rate of 0.5%. A criminal would try repeatedly and choose the moment when the check is weakest, so past error rates don't describe the risk. Where someone gains by causing the mistake, use "never", or a control that doesn't depend on judgement. If you described autonomy as one dial for the whole agent, reread the table of five actions.
</details>

**Exercise 2: Direct application.** Choose an agent you're designing or have used. List six to eight actions it could take. For each, write the consequence, whether it can be undone, who'd notice, and the rope. Then set a total limit per hour and name the person with the off switch. Which action did you move after thinking about an attacker?

<details>
<summary>Hint</summary>

Include the quiet ones: reading a mailbox, sharing a file, scheduling something for later.
</details>

<details>
<summary>Worked solution</summary>

An example, for an agent that manages a sales team's diary and email:

| Action | Undo? | Rope |
| --- | --- | --- |
| Read calendars | Nothing to undo | Acts |
| Read all emails | A leak can't be undone | **Asks**, or limited to chosen folders |
| Suggest meeting times | Yes | Acts |
| Send an internal invitation | Yes | Acts and reports |
| Email a customer | **No** | Asks |
| Attach a file for someone outside | **No** | Asks, from an approved folder only |
| Offer a discount | Hard: it's a promise | Suggests |
| Delete emails | Partly | Never |

**Limit:** 20 outside messages an hour. **Off switch:** Sales Operations Manager; at night, the IT duty phone.

"Read all emails" usually moves after thinking about attackers. It looks harmless, because reading changes nothing. But anyone in the world can *send* an email to be read. That's tomorrow's page.
</details>

**Exercise 3: Stretch.** An agent orders stock for 200 shops. It's saved £40,000 a month for a year, with no serious error. The team asks to remove the last approval, on orders over £20,000. There are about 30 of those a month. A check takes a manager 20 minutes (£15). The error rate on these has been 0 in 360. What do you decide?

<details>
<summary>Hint</summary>

Rule of three. What's the check's cost, and what's it protecting against?
</details>

<details>
<summary>Worked solution</summary>

**What do we know?** Nothing wrong in 360 means that the true rate is probably under about 0.8% (3 ÷ 360). It doesn't mean zero.

**What does the check cost?** 30 × £15 = **£450 a month**. Set that against savings of £40,000.

**What might an error cost?** Not all of the £20,000, since stock can be sold or returned. Say half: £10,000. At 0.8%, that's £80 an order, against £15. At 0.1%, it's £10, so the check would no longer pay.

So on present evidence, **keep the check**. It's cheap insurance against something we can't yet rule out. But make it better: ten minutes, showing only what's unusual about the order. Offer the team a route: "Orders can be cancelled free within 4 hours. If you build a delay, so that they go out at 4pm and not immediately, a manager can glance at the day's list once. Then I'd drop the individual approvals."

That buys reversibility, and lets go of control. The team gets what it wanted, for a better reason than "nothing's gone wrong so far".
</details>

**Exercise 4: Spaced callback (Day 22).** Your customers could choose between an agent that acts by itself, and one that always asks. Design a conversation that reveals what they'd *give up* for more autonomy, and predict one group that would pay to have **less**.

<details>
<summary>Hint</summary>

A trade-off question, not "Would you like…?" And who gets blamed if it goes wrong?
</details>

<details>
<summary>Worked solution</summary>

Begin with the past: *"Tell me about the last time something was sent or paid that shouldn't have been. What happened next?"* Then offer a trade: *"Version A handles refunds up to £80 by itself, and saves your team about 60 hours a month. Version B asks each time, and saves 15. A costs £200 more a month. Which would you sign for, and what would you want to see before choosing A?"* Finish with a commitment: *"Shall we start on B, and switch to A after 300 clean cases?"*

**Who'd pay for less?** Regulated or cautious customers: a hospital, a law firm, a public body. They answer to somebody, and they value proof of control above speed. For them, approvals, logs and limits are *leaders* and not friction. A full record of every action could be part of the higher-priced version. For a small shop, the same feature might be a filler.

Autonomy isn't a stage that every customer is moving towards. It's something they have different willingness to pay for.
</details>

**Transfer — apply it (all levels):**

> *"Our agent may ______ alone, must ask before ______, and may never ______. In its worst hour it could cost us ______. ______ can stop it at 3am."* If any blank is a guess, make it the first item at your next design review.

## Connect it back

Day 34 gave you a thermostat. Today you gave the system hands, and decided for each action how far they could reach. But everything today assumed that the agent *tries* to do what you want and sometimes fails. What if somebody else is giving it instructions, hidden in an email, a web page or a supplier's file? What if the model under it changes while you sleep? Tomorrow is about trusting things that aren't yours.

**The question you can now answer:** when someone asks "Should we let the agent run by itself?", what's wrong with the question?

## Suggested readings for today

**Required if you have 15 extra minutes:** Raja Parasuraman, Thomas B. Sheridan and Christopher D. Wickens, ["A Model for Types and Levels of Human Interaction with Automation"](https://doi.org/10.1109/3468.844354), *IEEE Transactions on Systems, Man, and Cybernetics – Part A* 30(3), 2000. *Read the part that sets out the four types and the scale of levels. It was written for cockpits, and reads as if it were about agents.*

**If you want the deep version:** the same paper's later sections on how to evaluate a chosen level, including effects on people's awareness, complacency and skill. *These are Day 21's worries, from the people who first measured them.*

---

## Navigation

← **Previous:** [Day 35 — Fair to Whom, Explained to Whom?](./day-35-fair-to-whom.md)  
→ **Next:** [Day 37 — Trusting What You Don't Control](./day-37-trusting-what-you-dont-control.md)
