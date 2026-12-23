# Day 5 — Weather Report or Flight Plan?

> **Today's one idea:** An update describes; a recommendation asks for a decision.
> **Reading time:** ~50 min · **Prereqs:** Day 3, Day 4
> **Primary source for today:** Rumelt, *Good Strategy/Bad Strategy* (2011), "The Kernel of Good Strategy" (Part I)
> **Before you start:** Without looking, state the opposite test from the 200-dish menu, and give one sentence that fails it.

## The hook (2–4 min)

Two people brief an airline captain before take-off.

The first says: "There are storms in the north. Winds are stronger than yesterday. Visibility is improving. We're monitoring the situation."

The second says: "I recommend the southern route. It adds 20 minutes and some fuel, and it avoids the storms. If the southern winds pass 60 knots before departure, we should delay. I need your approval in ten minutes."

Both know the same facts. The first may even know more. Only one of them helped to fly the plane.

Who gets asked to the next meeting?

## Building the intuition (10–15 min)

Here is an invented update of a kind you've probably heard, or given:

> *"The customer-support assistant pilot is going well. We've integrated the knowledge base, reduced response time by 30%, and accuracy is now 91%. Next month we'll work on more languages. Risks: some data quality issues."*

It's clear, honest and positive. The executives nod and say "great work". Nothing happens.

Look at it from their side of the table. They were given facts and no job to do. So they do what people without a job to do will do: ask about a detail, suggest an idea, or check the time. Then someone else proposes a direction, and you go away to deliver it.

**That's how you end up building what others decide.** It isn't necessarily that they ignore your view. They may never have been shown one.

Now use the course so far. Suppose the pilot has handled 2,000 support tickets a month, each saving £4 of handling cost, and it costs £3,000 a month to run. Rolling it out to a second, similar support team would cost £30,000 once and is expected to add the same result again.

| Question | From | Answer for the second team |
| --- | --- | --- |
| What does the meter say? | [Day 1](day-01-lemonade-stand-with-a-meter.md) | £3,000 a month to run |
| How much value? | [Day 2](day-02-beautiful-bridge-to-nowhere.md) | 2,000 × £4 = £8,000 a month |
| What changes? | [Day 3](day-03-forecast-and-umbrella.md) | Agents stop handling those tickets |
| What are we not doing? | [Day 4](day-04-menu-with-200-dishes.md) | Extra languages, for now |

The net gain is £8,000 − £3,000 = **£5,000 a month**. The £30,000 comes back in **six months**.

The recommendation almost writes itself:

> *"I recommend we extend the support assistant to the second team, at a one-off cost of £30,000. The pilot handles 2,000 tickets a month, worth £5,000 a month after running costs, so we'd recover the money in about six months. I considered adding languages first, but few tickets need them. The main risk is that the second team's tickets are harder. At 1,500 tickets a month, payback stretches to ten months. If we're below 1,000 after three months, I'd stop. **Can I have approval for £30,000 today?**"*

It isn't much longer, and it gives the room a job. They can say yes, say no, or challenge an assumption. All three move you forward.

Notice what else happened. Naming the stop point yourself makes you *more* believable. Someone who says when they'd quit is plainly not selling.

## The formal picture (10–15 min)

A **recommendation** has five parts. Miss one, and the room will either ask for it or quietly postpone.

| Part | The question it answers | In the example |
| --- | --- | --- |
| **Decision** | What do you want from me, by when? | Approve £30,000 today |
| **Reason** | Why this, in one or two facts? | The pilot handles 2,000 tickets a month |
| **Options** | What else did you consider? | More languages first |
| **Money** | What goes in, what comes back, when? | £30,000 in, £5,000 a month back |
| **Risk and trigger** | What could go wrong, and when would we stop? | Harder tickets; stop below 1,000 |

The money line uses a **payback period**, the time until the investment is recovered. With a steady monthly benefit:

```math
\text{payback in months} = \frac{I}{B - R}
```

Here $I$ is the one-off investment, $B$ is the monthly benefit, and $R$ is the monthly running cost.

The trigger comes from running the same sum with worse numbers:

| Tickets a month | Benefit | After £3,000 running cost | Payback |
| --- | --- | --- | --- |
| 2,000 | £8,000 | £5,000 | 6 months |
| 1,500 | £6,000 | £3,000 | 10 months |
| 1,000 | £4,000 | £1,000 | 30 months |
| 750 | £3,000 | £0 | Never |

A **stop trigger** is a measure, a level and a date, all agreed in advance. "We'll monitor adoption" isn't one. "Below 1,000 tickets a month after three months" is.

```mermaid
flowchart LR
    F["Facts"] --> U["Update<br/>Here is what happened"]
    U --> N["Nod"]
    F --> V["Your view<br/>So we should..."]
    V --> R["Recommendation<br/>Decision, reason, options,<br/>money, risk and trigger"]
    R --> D["Yes, no, or<br/>a condition"]
    classDef weak fill:#f3f4f6,stroke:#6b7280,color:#374151
    classDef strong fill:#dcfce7,stroke:#166534,color:#14532d
    class U,N weak
    class V,R,D strong
```

Both paths start from the same facts. The only extra ingredient is **your view**, which is also the part that feels risky. Someone who presents only facts can't be wrong. They also can't lead.

## Where it breaks / what it is not (3–5 min)

**"Updates are bad."** Not at all. If nothing needs deciding, an update is right, and it should probably be an email. The mistake is having a view and presenting only the facts.

**"I'm not senior enough to recommend."** Recommending isn't deciding. You bring a proposal, and they keep the authority. Most executives prefer reacting to a clear proposal over inventing one in the meeting.

**"I need certainty first."** You need enough evidence for *this* decision. A £30,000 reversible step needs far less than a £3 million commitment. State your confidence and what would change your mind.

**"Give them balanced options and let them choose."** Showing options is good. Refusing to pick one hands your job back to them. If they ask "What would you do?", you left out the most important line.

**"£4 saved per ticket is £4 in the bank."** Be careful. If the agents are still employed doing the same hours, no cash has been saved unless the time is used for something valuable. A good CFO will ask this. Day 9 shows you how to answer.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "What if you're wrong?" | "We're confident in the pilot." | "Then we'll see it by month three: under 1,000 tickets. We'd have spent about £39,000 by then, and I'd bring you the stop decision myself." |
| **CEO:** "Why should I approve this over the sales team's request?" | "Both are important." | "On payback, theirs may win. Mine is reversible after three months and theirs isn't. If you can fund only one, I'd ask finance to compare them on the same assumptions." |

(£39,000 is the £30,000 rollout plus three months of the £3,000 running cost.)

**Match the evidence to the decision.** Before asking for certainty, ask two questions: how expensive is this, and how hard is it to undo? Cheap and reversible: recommend quickly on thin evidence. Expensive and permanent: slow down, and say what would change your mind. Executives lose patience with people who treat every choice as the second kind.

**The meeting before the meeting.** Important recommendations are rarely decided in the room. Speak first to the person with most to lose, and ask, "What would stop you supporting this?" Then put their concern in your proposal, with their name if they agree. This isn't politics in the bad sense. You're finding the flaw while it can still be fixed.

**Own a view, then hold it lightly.** You'll sometimes be overruled. Record the decision, the reason and what would reopen it, and then deliver it properly. Leaders who sabotage or sulk are not asked twice. Those who say "I argued against this, and here's how we'll make it work" usually are.

## Try it yourself (10–15 min)

**Exercise 1: Retrieval.** Close the page. State today's idea, then list the five parts of a recommendation.

<details>
<summary>Hint</summary>

It starts with what you want from them, and ends with when you'd quit.
</details>

<details>
<summary>Worked solution</summary>

An update describes; a recommendation asks for a decision. The parts are decision, reason, options, money, and risk with a trigger. The two people most often forget are the **decision** (they imply it but never ask) and the **trigger** (they list risks without saying what they'd do about them). If you missed either, check your last presentation for the same gap.
</details>

**Exercise 2: Direct application.** Find the last update you gave to leadership. Rewrite it as a recommendation of no more than 120 words with all five parts. Read it aloud, and time it: aim for under a minute.

If you have none to hand, use this: *"Our invoice-reading pilot now processes 800 invoices a month, saving about £3 each. It costs £900 a month to run. Extending it to the second office would cost £6,000 and is expected to add the same again. Finance staff like it."*

<details>
<summary>Hint</summary>

Write the request first: "I recommend that we ______ and I need ______ from you." Then support it.
</details>

<details>
<summary>Worked solution</summary>

For the invoice example: benefit 800 × £3 = £2,400, less £900, leaves £1,500 a month. Payback is £6,000 ÷ £1,500 = **4 months**.

> *"I recommend extending invoice reading to the second office, for £6,000. The pilot processes 800 invoices a month and is worth about £1,500 a month after running costs, so we'd recover the money in roughly four months. We could wait for more data, but each month's delay costs about £1,500. The main risk is that the second office gets more handwritten invoices. If it processes fewer than 500 a month after eight weeks, I'll stop and report back. Can I go ahead?"*

Why 500? At 500 the benefit is £1,500 and the net is £600 a month, so payback stretches to 10 months. Your trigger may differ, but you should be able to defend it.

"Finance staff like it" was left out. It's pleasant, but it doesn't help anyone decide.
</details>

**Exercise 3: Stretch.** You've done the work, and the honest answer is "I don't know yet". The pilot data is too thin to recommend rolling out or stopping. Is an update the best you can do?

<details>
<summary>Hint</summary>

What could you ask them to decide that would remove the uncertainty?
</details>

<details>
<summary>Worked solution</summary>

No. Recommend the next step in learning: "I don't recommend a rollout yet. The open question is whether results hold for complex tickets. I'm asking for four more weeks and £5,000 to test 300 of them. If at least half are resolved, I'll come back with a rollout proposal. If not, I'll propose that we stop."

That has a decision, a reason, an alternative you rejected, a cost and a trigger. "I don't know" is weak only when it isn't followed by "and here is how we'd find out".
</details>

**Exercise 4: Spaced callback (Days 4 and 1).** The support recommendation says no to extra languages. (a) What makes that a real choice, and not filler? (b) A colleague says, "If it's popular, agents will use it for everything." What should you check before asking for the £30,000?

<details>
<summary>Hint</summary>

(a) Would anyone be disappointed? (b) Is the £3,000 fixed, or does it tick?
</details>

<details>
<summary>Worked solution</summary>

(a) A sensible company could choose languages first, for example if it were expanding abroad, so it passes the opposite test. Somebody probably wants it, too. Naming it shows that you compared.

(b) Check whether the £3,000 is a flat fee or grows with use. If it's £1.50 a ticket (£3,000 ÷ 2,000), extra *resolved* tickets are fine, since each saves £4. But use that saves nothing, such as agents asking it general questions, adds cost with no benefit. Ask for the cost per use before you promise £5,000 a month.
</details>

**Transfer — apply it (all levels):**

> Think of the next meeting where you'll present to someone more senior. Write one sentence: *"By the end of this meeting, I want ______ to decide ______."* If you can't fill it in, either send an email instead or work out what your view is before you go.

## Connect it back

Module 1 is complete. You began with a lemonade stand and can now take an AI idea, check its meter, size its ceiling, find the decision it changes, say what it displaces, and ask for a yes or no. The sums were deliberately simple, though, and a CFO will soon push past them: Is that revenue or profit? Compared to what? Over how long? Tomorrow you start learning their language, beginning with the page they look at first.

**The question you can now answer:** in your last leadership meeting, were you the weather report or the flight plan?

## Suggested readings for today

**Required if you have 15 extra minutes:** Rumelt, *Good Strategy/Bad Strategy* (2011), "The Kernel of Good Strategy" (Part I, following the chapter "Why So Much Bad Strategy?"). *Diagnosis, guiding policy, coherent action: it's the structure underneath any recommendation worth approving.*

**If you want the deep version:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), Chapter 1, "You Can't Always Trust the Numbers". *A good warm-up for Module 2: financial figures contain judgement, so they can be questioned, and so can yours.*

---

## Navigation

← **Previous:** [Day 4 — The Menu With 200 Dishes](./day-04-menu-with-200-dishes.md)  
→ **Next:** [Day 6 — Reading the P&L](../../02-economics/days/day-06-reading-the-pnl.md)
