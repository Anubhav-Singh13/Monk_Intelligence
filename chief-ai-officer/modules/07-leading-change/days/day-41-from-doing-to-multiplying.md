# Day 41 — From Doing to Multiplying

> **Today's one idea:** Scale comes from allocating budget and people, not personal effort.
> **Reading time:** ~60 min · **Prereqs:** Day 40
> **Primary source for today:** Andrew S. Grove, *High Output Management* (first published 1983), the chapter on managerial leverage
> **Before you start:** Without looking, explain why a central team that's 99% busy is so much slower than one that's 90% busy, and name the four roles in a decision.

## The hook (2–4 min)

A brilliant cook opens a restaurant. People queue round the block. So she opens a second one, across town.

On the first night, she cooks at the new place. The old one gets complaints. The next night she cooks at the old one. By the end of the month she's driving between the two with a pan on the passenger seat, sleeping four hours, and both restaurants are worse than the first one was.

A friend asks, "How many can you run?" She thinks about it. "One and a half."

That's the honest limit of *cooking*. People who run forty restaurants aren't forty times better with a pan. **They've stopped cooking.** They choose the sites, the chefs, the menu and where the money goes. And on some evenings, watching someone else ruin a sauce, they miss it terribly.

## Building the intuition (15 min)

You lead AI at an invented company that makes software for vets. There are eight people in the team. You're the best designer among them, by some distance.

You have ten free hours this week. Two ways to use them:

- **Design the new feature yourself.** You're fast, so your ten hours produce what would take somebody else fifteen. Result: **15 hours** of work.
- **Remove an obstacle.** Every engineer loses about five hours a week waiting for test data that Legal must approve. You spend the ten hours with Legal and agree a standing rule. Result: 8 × 5 = **40 hours**, *and again next week, and the week after*.

Over 13 weeks, the first gives you 15 hours. The second gives you 520.

Now for the uncomfortable part. The design would have felt like work. You'd have had something to show by Friday. The second was two dull meetings and an email, and if someone asked what you'd done, you'd hardly have known what to say.

### Why handing over feels wrong

You do a weekly review of every AI design. It takes you six hours. You could teach Mei to do it. That costs 20 hours, plus two hours a week checking hers for the first month, then half an hour.

| After | Doing it yourself | Teaching Mei |
| --- | --- | --- |
| 1 week | 6 hours | **22 hours** |
| 4 weeks | 24 | 28 |
| **5 weeks** | 30 | **28.5** |
| 8 weeks | 48 | 30 |
| 26 weeks | **156** | **39** |

Look at the first row. In week one, delegation is nearly four times worse. It's Day 39's curve, in your own diary: the investment comes first, and the return is invisible at the point where most people give up. "It's quicker to do it myself" is *true*, for four weeks.

There's a second cost. Mei's reviews will be worse than yours at first. Perhaps she'll reach 85% of your quality. Is that acceptable? For most designs, yes. And in six months you may discover that hers are better, because she does eight a week and you've been in meetings.

## The formal picture (20–25 min)

### Your output isn't what you make

Andy Grove, who ran Intel, gave the clearest definition I know: a manager's output is the output of the organisation under them, and of the neighbouring ones they influence. He called an activity's effect on that output its **leverage**.

High leverage comes in three forms:

| Form | Example |
| --- | --- |
| **One act affects many people** | A standing rule from Legal; a clear lane system (Day 34) |
| **A short act has a long effect** | Hiring well; choosing which bet to stop |
| **Unique knowledge at the right moment** | Ten minutes on an architecture before it's built |

It can be negative, too. Arriving gloomy to a meeting of twelve, delaying a decision that six people need, or redoing someone's work so that they stop trying: small acts with big, bad effects.

Notice the third row. You don't have to abandon your expertise. You spend it *early and briefly*, where it changes what others do, and not late and at length, where it replaces them.

### Two things to allocate: money and people

**The budget.** Your invented team has £1.2 million a year:

| Purpose | Share | Amount | The question |
| --- | --- | --- | --- |
| **Keep running** what's live | 45% | £540,000 | What could we switch off? |
| **Improve** what works | 30% | £360,000 | Which outcome moves? |
| **New bets** | 15% | £180,000 | Which kill criteria? (Day 29) |
| **Learning and tools** | 5% | £60,000 | Who gets faster? |
| **Reserve** | 5% | £60,000 | For what we can't foresee |

Now launch three successful products, each adding £60,000 a year in running costs. If the budget stays the same, "keep running" goes from £540,000 to **£720,000**, which is 60%. The extra £180,000 has to come from somewhere, and it's exactly the size of the "new bets" line.

**Success eats the future.** Every launch is a permanent claim on next year's money. Two years of launches with no retirements, and you're leading a maintenance department. So each budget round needs two questions that people dislike: *what will we stop running?* and *who takes over the running cost?* (Day 40's answer: the department that benefits.)

**The people.** A £85,000 salary isn't £85,000:

- With tax, pension, equipment and space at about 30%: £110,500
- Plus recruiting: £15,000. First year: **£125,500**
- And they're at about half speed for the first three months, so you get 10.5 months of work

That's roughly **£12,000 for each productive month**, where the salary alone suggests £7,000. It isn't a reason not to hire. It's a reason to know what the role will *change* before you do.

```python
def self_do(weeks: int, hours: float = 6) -> float:
    return hours * weeks


def delegate(weeks: int, teach: float = 20) -> float:
    return teach + 2 * min(weeks, 4) + 0.5 * max(0, weeks - 4)


for weeks in (1, 4, 5, 8, 26):
    print(f"week {weeks:2}: self {self_do(weeks):4.0f}   delegate {delegate(weeks):5.1f}")

running, budget = 540_000, 1_200_000
for launches in range(4):
    share = (running + launches * 60_000) / budget
    print(f"{launches} launches: {share:.0%} of the budget keeps things running")

first_year = 85_000 * 1.30 + 15_000
print(f"First year {first_year:,.0f}; per productive month {first_year / 10.5:,.0f}")
```

### Allocate against a goal, not against last year

Most budgets are last year's with 3% added. Try this instead. Ask of every line: *if we didn't have this already, would we start it today?* And then the best pair of questions for any leader:

> **If I had £100,000 more, where would it go? If I had £100,000 less, what would I stop?**

If the thing you'd add is worth more than the thing you'd stop, then **move the money now.** You don't need the extra £100,000. Few leaders do this, because the second answer has a person attached to it.

### Who should do this task?

```mermaid
flowchart TD
    A["Something needs doing"] --> B{"Should it be<br/>done at all?"}
    B -- "No" --> X["Stop it"]
    B -- "Yes" --> C{"Does it need my<br/>authority or trust?"}
    C -- "Yes" --> M["Do it myself"]
    C -- "No" --> D{"Could someone do it<br/>80% as well?"}
    D -- "Yes" --> G["Hand it over now"]
    D -- "Not yet" --> T["Teach, with<br/>an end date"]
    classDef r fill:#fee2e2,stroke:#991b1b,color:#7f1d1d
    classDef g fill:#dcfce7,stroke:#166534,color:#14532d
    class X r
    class G,T g
```

Only three things clearly need *you*: deciding between priorities that nobody below you can settle, choosing and growing your direct reports, and representing the work to people who'll only take it from you. Everything else is habit, or pleasure.

Pleasure is allowed. Keep one technical thing that you enjoy, provided that **nobody's waiting for it**.

### Hand over outcomes, not chores

"Please review these designs every Tuesday" passes on a chore. "You own the quality of our designs. No serious fault should reach launch. Change the process if you like. Tell me at once if you see something that could hurt a customer" passes on a job. The first needs you to keep thinking. The second doesn't.

A handover has five parts: **the result, the limits, the authority, the help available, and when we'll look at it together.** You've met them before. They're what you give an agent.

## Where it breaks / what it is not (5 min)

**"Delegating means giving away the boring bits."** If you only pass on what you dislike, people notice. Growth is in the interesting ones.

**"I'll delegate when they're ready."** They become ready by doing it. "Not ready" can also mean "won't do it my way".

**"I need more people."** Perhaps. First ask what the present ones are doing that should stop. Adding people to a confused team adds confusion, and each new person needs time from the ones you've got.

**"A multiplier doesn't need depth."** You need enough to ask the right question and recognise a poor answer. Eighteen years of architecture gives you that. Use it as judgement, and not as labour.

**"Busy means valuable."** Go back to the queue on Day 40. A leader who's 99% busy is a team's slowest server.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "You're asking for two more people?" | "The team is stretched." | "One, at £125,500 in the first year. Today three of my engineers each lose a day a week on data preparation. This role gives that back: about 27 weeks of engineering a year. I've also stopped the image project, which freed £70,000 of it." |
| **CEO:** "Can you look at this design yourself? I trust you." | "Of course." | "Mei owns that, and she's good. I'll ask her to show you on Thursday. I'll be in the room. If you still want my view, you'll have it." |
| **CFO:** "Cut 10%." | "That'll hurt everything." | "£120,000. I'd switch off two products that 40 people use, for £95,000, and leave the reserve £25,000 lighter. I'd keep the new bets, because without them there's nothing to show you in two years." |
| **Your own team:** "Why don't you design with us any more?" | "I'm too busy." | "Because when I do, you wait for me. I'd like to spend an hour with you at the *start* of each design. After that it's yours." |

(Three people × one day × 45 working weeks = 135 days, or 27 weeks.)

**Three harder trade-offs**

1. **Spread thinly, or choose?** Giving every request a little money keeps everybody calm, and finishes nothing. Funding three things properly means telling four people no. Your allocation *is* your strategy: Day 25 on a spreadsheet. If the two disagree, people believe the spreadsheet.
2. **Your best person, on which problem?** Instinct puts them on the biggest crisis. But the crisis is often in the past: an old system, going wrong again. Consider putting them on the biggest *opportunity*, and accept a slower fix.
3. **Staying close enough.** Step back too far, and you'll be surprised by something you ought to have known. Choose two or three places to look in *depth* each month: read the actual errors, sit with a customer, follow one case from start to finish. Sampling isn't micromanaging. You do it for AI.

**For someone who's managed five people.** Interviewers for bigger jobs will ask about scale. You can't invent it. What you can show is *allocation*: "I had £X and N people. I stopped this to fund that. Here's what it produced." Ten people's work moved by one good decision is better evidence than thirty names on a chart. Start collecting such decisions now, even small ones.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Define a manager's output. Give the three forms of leverage. Then explain why delegation looks like a mistake in week one, with rough figures.

<details>
<summary>Hint</summary>

The cook. And 22 against 6.
</details>

<details>
<summary>Worked solution</summary>

A manager's output is that of their team, and of others they influence. Leverage: one act that affects many people, a short act with a long effect, and scarce knowledge at the right moment. In week one, teaching costs about 22 hours against 6 for doing it; the lines cross in week 5; after half a year it's 39 against 156. If you defined output as "what I deliver", you're still at the stove.
</details>

**Exercise 2: Direct application.** Take last week's calendar. Mark each block: **S** (should have stopped), **M** (needs me), **H** (hand over) or **T** (teach). Add up the hours. Choose one H and write the handover, with all five parts, in under 80 words. Send it this week.

<details>
<summary>Hint</summary>

Be suspicious of M. Whose authority or trust does it really need?
</details>

<details>
<summary>Worked solution</summary>

A typical first result for a senior technical leader with 45 working hours: S 6, M 14, H 15, T 10. If your M is above 30, ask someone who works with you to mark it again.

An example handover:

> *"Tom, from Monday you own our monthly AI cost report. **Result:** finance can see cost per customer and any change above 10%, by the 5th. **Limits:** don't change the definitions without asking Ruth. **Authority:** you can ask any team for data, and drop sections that nobody reads. **Help:** I'll sit with you for the first one. **Review:** let's talk after the third, in June."*

About 65 words. Check yours: does it name a *result*, or only a task? And did you write anything like "run it past me first"? If so, you've kept the job, and given Tom the typing.
</details>

**Exercise 3: Stretch.** Your budget is £1.2 million, as above. Three launches are about to push running costs to 60%. The CEO won't increase the budget. New bets would fall to nothing. Give three moves that restore at least £150,000 for bets, with a figure for each, and say who'll be unhappy.

<details>
<summary>Hint</summary>

Stop something, move a cost to its owner, make something cheaper. Only one of them is technical.
</details>

<details>
<summary>Worked solution</summary>

One possible set (figures are estimates that you'd need to check):

1. **Retire** the two least-used products: running cost £80,000. *Unhappy:* 40 loyal users and the engineer who built them. Speak to both before announcing it.
2. **Move** the running cost of one new product, £60,000, to the department that asked for it. *Unhappy:* its head. But if they refuse to pay £60,000 for something that they say saves £200,000, you've learned what they really think it saves.
3. **Make it cheaper:** send simple tasks to a smaller model, which cuts model costs of about £180,000 by a fifth: £36,000. *Unhappy:* no one, though it takes six weeks from somebody.

Total: **£176,000**. New bets are back to about £176,000.

Most architects start with the third and stop there. It's the smallest. The first two need difficult conversations and no code, and they're where the money is.
</details>

**Exercise 4: Spaced callback (Days 36 and 27).** (a) Apply the five lengths of rope to a *person* who's joined your team. How is trusting a person different from trusting an agent? (b) Day 27 asked whether your data gives you an advantage. Ask the same of your **team**: is it hard to copy, does it improve results, and what would a rival need in order to match it?

<details>
<summary>Hint</summary>

(a) What can a person do when the instructions run out? (b) Is the advantage in the individuals, or in how they work together?
</details>

<details>
<summary>Worked solution</summary>

(a) The same start: rope by task, longer as evidence grows, shorter where a mistake can't be undone. Three differences. A person **understands purpose**, so you can hand over an outcome where an agent needs limits in code. A person **notices that something's odd** and tells you, if they feel safe. And a person **is changed by how much you trust them**. Rope that's too short makes an agent slower. It makes a good person leave. So with people, lean towards giving slightly more than feels comfortable.

(b) Individuals can be hired away, for a higher salary, in about three months. That's a short lead. What takes a rival years is what the team has *built between them*: a shared sense of what good means, a history of failures they've learned from, trust with the departments. Measured in lead time, one star is worth months and a working team is worth years. It's also a reason to be careful with reorganisations: you can lose the lead without a single resignation.
</details>

**Transfer — apply it (all levels):**

> *"I spend about ______ hours a week on ______, which ______ could do 80% as well. Teaching them would cost ______ hours, and pay back after ______ weeks. I haven't done it because ______."* The last blank is the exercise.

## Connect it back

Yesterday you gave decisions to the people who should hold them. Today you did the same with your time and money. With five people, that's enough: you know everyone, and see most of the work. But what happens when each of those people has a team of their own? You'll no longer see the work at all, only what others tell you about it. Tomorrow is about leading people who lead people.

**The question you can now answer:** if you had £100,000 less, what would you stop, and why are you still doing it?

## Suggested readings for today

**Required if you have 15 extra minutes:** Andrew S. Grove, *High Output Management* (first published 1983; Vintage), the chapter on **managerial leverage**. *Written by an engineer who became a chief executive, and it reads like one. The examples are old, and the reasoning isn't.*

**If you want the deep version:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), Chapter 8, "Costs and Expenses: No Hard-and-Fast Rules". *Read it again with your own budget beside you. Which of your lines could you move, and which only look fixed?*

---

## Navigation

← **Previous:** [Day 40 — Who Gets to Decide?](./day-40-who-gets-to-decide.md)  
→ **Next:** [Day 42 — Leading Leaders](./day-42-leading-leaders.md)
