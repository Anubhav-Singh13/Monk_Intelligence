# Day 38 — When It Goes Wrong at 4pm on Friday

> **Today's one idea:** Accountability must be assigned before an incident.
> **Reading time:** ~60 min · **Prereqs:** Day 34, Day 37
> **Primary source for today:** NIST, *AI Risk Management Framework 1.0* (NIST AI 100-1, 2023), the Manage function
> **Before you start:** Without looking, name the three ingredients that shouldn't meet in one AI product, and say why a 95% filter isn't enough.

## The hook (2–4 min)

"If there's a fire," says the flight attendant, "your nearest exit may be behind you."

Nobody's listening. There's no fire. That's why it's said *now*.

The crew have practised in the dark, in smoke, with people shouting. Each of them knows which door is theirs. Nobody will hold a meeting about whether to open it, or ring head office for permission to use the slide. All of that was settled years ago, by calm people in a warm room.

Now imagine that your AI system started doing harm at 4pm on Friday. Which door is yours?

## Building the intuition (15 min)

It's 3:55pm on a Friday at the travel company. A new policy document was loaded at lunchtime. The assistant has misread it, and is telling customers that **all bookings can be cancelled free of charge**. About 25 people an hour are being told so. Each wrong promise costs about £60.

**Version one.** At 4:10, a service agent notices and tells her manager. The manager isn't sure who owns the assistant. She emails IT. IT says that it's a data science system. The data scientist is on a train. Someone suggests switching it off. "Can we *do* that? Sales will go mad." They decide to raise it at Monday's 10am meeting.

66 hours × 25 × £60 = **£99,000**. Also 1,650 customers with a promise in writing.

**Version two.** At 4:10, the agent notices. A card on the wall says: *AI giving wrong or harmful answers? Ring this number. The duty manager can switch it off. You won't be in trouble.* At 4:25, the assistant is off. Customers see: "Our assistant is taking a break. We'll answer within 3 hours." 

Half an hour × 25 × £60 = **£750**.

It's the same fault, the same technology and the same people. The £98,000 difference wasn't made on Friday. It was made months earlier, when somebody either did or didn't answer three questions: *who notices, who decides, and what happens to customers when it's off?*

And what about the promises? In a Canadian case in 2024, *Moffatt v. Air Canada*, a website chatbot gave a passenger wrong information about a refund. The airline argued, among other things, that the chatbot was responsible for its own actions. The tribunal rejected this, and held the airline responsible for what was on its website. The sum was small, about 800 Canadian dollars. The lesson wasn't. **What your AI says, you said.**

## The formal picture (20–25 min)

### Before: five decisions made in a warm room

| Decision | A good answer |
| --- | --- |
| **What counts as an incident?** | A list with examples: harmful advice, a limit crossed, private data shown, an unfair pattern, an agent acting outside its limits |
| **Who may stop it, alone?** | A *role* on duty at all hours, and not a person on a train |
| **What happens when it's off?** | A tested fallback (Day 37) |
| **Who leads?** | One named role until it's over |
| **Who do we tell, and by when?** | A list with times (below) |

The second is the one that most companies can't answer. So write this sentence and have the CEO sign it: *"The duty manager may switch off any AI system, at any time, without asking. If it turns out to be a false alarm, we'll thank them."* Without the last part, nobody will ever use the first.

### Roles during

Borrowed from the way software teams and emergency services work:

| Role | Does | Doesn't |
| --- | --- | --- |
| **Lead** | Decides, sets the next update time | Fix anything |
| **Fixer** | Finds the cause, restores service | Talk to the press |
| **Speaker** | Tells customers, staff, leaders | Guess at causes |
| **Scribe** | Writes down times and decisions | Interpret |

In a small company, one person may hold two roles. But the *lead* should never also be the *fixer*. Someone who's searching for a bug can't also notice that customers haven't been told for two hours. For you, with your background, this is the hard part. **On the day, you must not open the laptop.**

### The first hour

```mermaid
flowchart LR
    A["0–15 min<br/>STOP the harm<br/>switch off or limit"] --> B["15–30 min<br/>SAVE the evidence<br/>logs, versions, examples"]
    B --> C["30–45 min<br/>SIZE it<br/>who, how many,<br/>since when?"]
    C --> D["45–60 min<br/>SAY something<br/>true and brief"]
    D --> E["Then<br/>fix, repair, learn"]
    classDef r fill:#fee2e2,stroke:#991b1b,color:#7f1d1d
    classDef b fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    class A r
    class B,C,D b
```

Three notes on the order:

- **Stop before you understand.** Curiosity is expensive at 25 wrong promises an hour. If stopping it is itself dangerous, as with something that's guarding a machine, plan for that beforehand.
- **Save before you fix.** AI systems are hard to examine afterwards: the same question may get a different answer tomorrow. Keep the exact inputs, outputs, instructions, model version and documents.
- **Say something before you know everything.** "We've found a problem, here's what to do now, and we'll write again at 6pm." Then write at 6pm, even if there's nothing new.

### Telling people

| Who | When | What |
| --- | --- | --- |
| **People who could be harmed** | First, and as soon as there's something useful for them to do | What happened, what to do, how to reach a person |
| **Staff on the phones** | Before customers begin to ring | Three sentences that they can read out |
| **CEO** | Within the hour | Facts, size, next update |
| **Regulators** | Deadlines vary; get legal advice at once | See below |
| **Everybody affected** | When it's over | What we got wrong, what we've changed |

Some deadlines are short. Under UK and EU data protection law, a breach of personal data that's likely to put people at risk must normally be reported to the regulator **within 72 hours** of becoming aware of it. The EU AI Act adds duties for providers of high-risk systems to report *serious incidents*, generally within 15 days and sooner in the gravest cases, once those rules apply to them (Day 33). Your industry may have others. Look them up in the warm room. It's a bad thing to be searching for on a Saturday.

### Putting it right

An apology without a repair is only good manners. For each group affected, decide: *do we honour it, reverse it or compensate?* The travel company would be wise to honour the promises made to customers who relied on them. About £4,200 of promises had already been made between lunchtime and 4pm, in both versions. Version two adds up to £750. Version one adds £99,000, and a difficult conversation with the CFO.

For decisions about people, such as a failed assessment or a refused loan, look *backwards* too. When did the fault start? Who was affected before anyone noticed? **Finding those people is your job, and not theirs.**

### Afterwards: learn without blame

Within a week, hold a review with one rule: *we assume that everybody did what seemed sensible with what they knew.* That isn't kindness for its own sake. If people expect to be blamed, they'll hide the details that you need. Software teams have worked this way for years, and today's reading includes Google's guide to it.

Ask four questions:

1. What happened, minute by minute?
2. What made it *possible*, and what made it *last*?
3. What went well, or was only luck?
4. Which **two** changes would have helped most, who'll make them and by when?

Two, and not twenty. Lists of twenty actions are where lessons go to be forgotten. And look closely at "what made it last". The cause is usually unique. The slowness will happen again.

```python
PER_HOUR, COST = 25, 60  # wrong promises an hour, pounds each


def harm(hours: float) -> float:
    return hours * PER_HOUR * COST


detect, decide, act = 0.25, 65.5, 0.25
print(f"No plan:   {harm(detect + decide + act):,.0f}")
print(f"With plan: {harm(0.25 + 0.15 + 0.10):,.0f}")
total = detect + decide + act
for name, hours in (("noticing", detect), ("deciding", decide), ("switching off", act)):
    print(f"  {name:14}{hours / total:.0%} of the delay")
```

Over 99% of the delay was *deciding*. No better model, monitor or engineer would have helped.

### Practise

Twice a year, spend 45 minutes on this: "It's 4pm on Friday. A customer has posted a screenshot of our assistant saying ______. Go." Really ring the duty number. Really switch something off, in a test version at least. You'll discover that the number's out of date, that nobody has the password, and that two people each think the other is in charge. That's a bargain at 45 minutes.

## Where it breaks / what it is not (5 min)

**"We'll deal with it if it happens."** You will. It'll cost 66 hours instead of half an hour.

**"The AI team is responsible."** They can fix it. They can't decide on refunds, speak to the press or accept the lost sales. Accountability belongs to whoever owns the *use* (Day 33's register).

**"Let's wait until we're certain."** Certainty comes on Tuesday. Act on what you'd regret ignoring, and correct yourself in public if you were wrong.

**"Say as little as possible."** Speak carefully, and with legal advice. But silence is also a statement, and customers with screenshots will fill it.

**"We've had no incidents."** Or nobody's told you. In a healthy company, small ones are reported every month. Zero reports is a reading from a broken sensor.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO, at 4:40pm:** "What's going on?" | "We're still investigating the root cause." | "Since lunchtime our assistant has been promising free cancellation. It's off. About 70 customers were told, up to £4,200. Staff are answering now. I'll ring you at 6 with a plan for those customers." |
| **Board, the next week:** "How did this happen?" | "A data scientist loaded the wrong file." | "We let a policy change go live without testing. That's a gap in our process and I own it. It lasted 30 minutes, because the duty manager was free to stop it. From Monday, policy changes run through the test set first." |
| **Sales director:** "You switched it off on a Friday? That cost us bookings!" | "Sorry, we had no choice." | "It did, about £900. Leaving it on until Monday would have cost £99,000. The duty manager made the right decision, and I'd like you to tell them so." |
| **Journalist:** "Is your AI out of control?" | "No comment." | "It gave wrong information for part of Friday afternoon. We turned it off, we've written to everyone affected, and we'll honour what they were told." |

(About 70 customers: from around 1pm to 4pm, at 25 an hour. At £60 each, up to £4,200, before the half-hour that followed.)

**Three harder trade-offs**

1. **False alarms.** If anyone can stop a system, it'll sometimes be stopped for nothing. Work out the cost: if a false alarm costs £900 and a real one left running costs £99,000, you could accept a hundred false alarms for each real one. Celebrate the first false alarm publicly.
2. **Admitting fault.** Lawyers may advise you to say little, and they have good reasons. Customers want to hear "We got this wrong." Agree on wording *in advance* that's honest, and that your lawyers can live with. It exists; it takes a calm afternoon to find.
3. **Protecting the person who made the mistake.** The Board may want a name. The answer is yours: "I'm accountable for the system. I'll tell you what we've changed." If you hand over a name, you'll never again be told about a problem early.

**The moment you're judged.** Months of good strategy won't be remembered as clearly as how you behaved in one bad hour: calm, truthful, thinking first of the people harmed, and taking responsibility upwards. It can't be improvised, and it can be practised.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. What made £99,000 into £750? Give the four steps of the first hour, in order, and explain why the leader mustn't fix the bug.

<details>
<summary>Hint</summary>

Four words that begin with S. And who's looking at the clock?
</details>

<details>
<summary>Worked solution</summary>

A decision made in advance: someone on duty was allowed to switch it off, knew it, and there was a fallback for customers. Stop, save, size, say. The leader has to keep the whole picture: harm, customers, time, decisions. Someone deep in the logs loses sight of all four. If you credited better monitoring, look at the times: both versions *noticed* at 4:10.
</details>

**Exercise 2: Direct application.** Write the card for the wall, for an AI system you're responsible for: what counts, which number to ring, who may switch it off, what customers will see, and the "you won't be in trouble" line. No more than 60 words. Then test one thing on it *today*: ring the number, or ask the person named if they know.

<details>
<summary>Hint</summary>

Write for someone who started last week and is frightened of making a fuss.
</details>

<details>
<summary>Worked solution</summary>

An example:

> **Is our AI saying something wrong, unsafe or unkind?**
> 1. Take a screenshot.
> 2. Ring **ext. 4400**, day or night.
> 3. The duty manager will switch it off straight away. Customers will see "We'll reply within 3 hours."
>
> You don't need to be sure. Nobody will be cross about a false alarm. *Signed, Dana, Chief Executive*

(About 55 words.)

Then the test. Common results: the extension rings in an empty office after 6pm; the person named moved teams in the summer; or they say, "Am I *allowed* to?" Each of those is a small incident you've just prevented. Fix it this week, and put the date of the next test on the card.
</details>

**Exercise 3: Stretch.** You discover on a Wednesday that, for the past five months, Harbour's AI assessment has been failing workers who wear hearing aids more often than others, because of a sound setting. About 340 people were assessed; perhaps 60 were wrongly failed. No one's complained. Nobody outside knows. What do you do in the first day, the first week, and the first month?

<details>
<summary>Hint</summary>

There's no smoke. Does the order of the four steps change? And why has nobody complained?
</details>

<details>
<summary>Worked solution</summary>

**First day.** *Stop:* send every affected assessment to a human from now on. *Save:* the setting, version and recordings, held lawfully. *Size:* list the 340. *Say:* tell the CEO, legal and data protection today. Disability is protected by law in many countries, and hearing data may be sensitive, so there may be duties to report.

**First week.** Write to **all 340**, and not only to those you think were wrong. "Our test may have been unfair to you. We're sorry. You can have a new assessment with a person, this week, in the way that suits you. If you lost shifts or pay because of the result, tell us." Tell their employers, with care for privacy. Tell the auditors before they hear it elsewhere: their trust is the product.

**First month.** Pay for losses. Hold a blameless review: why did it last *five months*? Probably because nobody was measuring this group (Day 35's "not yet known"). Two changes: check results for people who use hearing aids, with volunteers who do; and ask each person at the end, "Did anything make this harder for you?" Publish a short account.

**Why did nobody complain?** Perhaps they thought it was their fault. That's the most important sentence in the review. Silence from people with little power isn't good news.

If your first thought was whether you *had* to tell anyone, that's human. Notice it, and then picture the headline in which you knew since Wednesday.
</details>

**Exercise 4: Spaced callback (Days 33 and 24).** (a) The same fault occurs in two systems: one drafts marketing emails, and the other handles medication reminders. How should your incident plan differ, and what from Day 33 tells you so? (b) A customer whose pilot began last week reads about your incident. The renewal of another is due next month. What do you say to each?

<details>
<summary>Hint</summary>

(a) Which colour is each? (b) What did Day 24 say about value reviews and guardrails?
</details>

<details>
<summary>Worked solution</summary>

(a) The register's colour sets the plan. **Green** (emails): switch off in working hours, tell the owner, note it down. **Red** (medication): a person on duty day and night, a fallback that's *active* (a nurse rings each patient, because silence could be dangerous), and a list of regulators. For medication, "off" isn't automatically safe. The same model and fault need a different plan, since the risk lives in the use.

(b) **The pilot customer:** ring them before they ring you. "Here's what happened, how long it lasted and what we've changed. Your pilot has a guardrail for exactly this. Would you like to see the test we now run?" You've turned it into evidence about how you'd behave as a supplier.

**The renewal:** include it in the value review, unprompted: "In March we had an incident that affected 14 of your customers. Here's how each was put right." Hiding it, and having them mention it during the price talks, costs you far more than the incident.

A well-handled failure can leave a customer more confident than no failure at all. Nobody knows how you behave under pressure until they've seen it.
</details>

**Transfer — apply it (all levels):**

> *"If ______ (AI system) started doing harm now, ______ would notice first. They'd ring ______, who can switch it off without asking. Customers would then ______. We last practised on ______."*

## Connect it back

Module 6 is complete. You know which uses matter, you watch them, you choose fairness openly, you limit agents and suppliers, and you're ready for Friday. A company with all that is safe to be ambitious. And still, most AI programmes don't fail through scandal. They fail because, six months after launch, hardly anyone's using the thing, and the graph that was supposed to rise has gone down. Tomorrow you'll find out why that's normal, and how to survive it.

**The question you can now answer:** in your company, who's allowed to switch off an AI system at 4:10 on a Friday, without asking?

## Suggested readings for today

**Required if you have 15 extra minutes:** Google, *Site Reliability Engineering* (O'Reilly, 2016), Chapter 15, ["Postmortem Culture: Learning from Failure"](https://sre.google/sre-book/postmortem-culture/). *Free online. The clearest short case for learning without blame, from people who've had to do it often.*

**If you want the deep version:**

- The same book, Chapter 14, ["Managing Incidents"](https://sre.google/sre-book/managing-incidents/). *It contrasts a badly managed incident with a well-managed one, and explains the roles.*
- NIST, [*AI Risk Management Framework 1.0*](https://doi.org/10.6028/NIST.AI.100-1) (2023), the **Manage** function. *Look for what it says on responding, recovering and communicating.*

---

## Navigation

← **Previous:** [Day 37 — Trusting What You Don't Control](./day-37-trusting-what-you-dont-control.md)  
→ **Next:** [Day 39 — Why It Gets Worse Before Anyone Uses It](../../07-leading-change/days/day-39-worse-before-better.md)
