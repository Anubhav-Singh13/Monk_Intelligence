# Day 42 — Leading Leaders

> **Today's one idea:** Managing managers means setting context and standards, not solving their problems.
> **Reading time:** ~60 min · **Prereqs:** Day 41
> **Primary source for today:** Camille Fournier, *The Manager's Path* (O'Reilly, 2017), Chapter 7, "Managing Managers"
> **Before you start:** Without looking, define a manager's output, and say after about how many weeks teaching someone a six-hour weekly task pays back.

## The hook (2–4 min)

You're teaching your daughter to drive. She's at the wheel. You're in the passenger seat.

A lorry pulls out. Your right foot slams on the floor. There's no pedal there.

She saw the lorry. She'd already slowed. Now she's shaken, because of *you*, and she looks across to see what you're thinking when she ought to be watching the road.

What helped her was everything that came before: which roads to choose for a first lesson, "leave more room when it's wet", and the promise that she could always pull over. Once the car's moving, your job is mostly to sit still, look ahead, and speak early or not at all.

**Leading leaders is the passenger seat.** You're responsible for the journey, and you don't have a pedal. The hardest part is your right foot.

## Building the intuition (15 min)

You run AI and data at an invented company that makes hospital-appointment software. It has 28 people in four teams, each with its own manager.

On Monday, Sam comes in. "Two of my engineers disagree about the design. What should we do?" You know the answer. You tell him. Five minutes! He's grateful. You feel useful.

By Thursday, each of the four has brought you about five problems, at 45 minutes each: 4 × 5 × 45 minutes = **15 hours**. You solved nearly all of them well.

What did your 15 hours buy?

- Next week they'll bring five more. You've shown them where answers come from.
- Sam's engineers have learned that Sam doesn't decide.
- When you're on holiday, nothing moves.
- You haven't thought about next year since March.

Now replay Monday. "What should we do?" *"What are the options, and which would you choose?"* A pause. "The simpler one, probably." *"What worries you about it?"* "It may not cope in winter." *"How could you find out cheaply?"* "Oh. We could replay last January's data." *"Good. You decide. Tell me on Friday how it went."*

It took twelve minutes, not five. After a couple of months, each manager brings two problems a week, at 30 minutes: 4 × 2 × 30 minutes = **4 hours**. And they're better problems: the ones that only you can settle.

You gave up being the person with the answers. In return you've got eleven hours a week, and four people who can lead.

## The formal picture (20–25 min)

### What changes at this level

| | Leading a team | Leading leaders |
| --- | --- | --- |
| **You see** | The work | Reports *about* the work |
| **You fix** | Problems | The reasons that problems keep happening |
| **You give** | Answers | Context and standards |
| **You're judged by** | What the team delivers | Whether the teams can deliver without you |
| **Bad news arrives** | At once | Late, and politely |

The last row is the dangerous one. You're depending on four people to tell you things that don't flatter them.

### Context: enough for them to decide without you

Your managers will face choices on a Wednesday that neither of you foresaw. Give them what you'd use to decide. One page, each quarter:

| Part | Example |
| --- | --- |
| **What we're trying to change** | Fewer missed appointments: from 11% to 8% by December |
| **Why it matters now** | Two hospital groups renew in January, and both have named it |
| **What we won't trade** | Patient safety limits. Nobody works two weekends in a row |
| **What we'd give up first** | New reports, then speed of launch |
| **What's yours to decide** | Design, people, order of work, up to £20,000 |
| **What I want to hear at once** | Any risk to patients. Any date you no longer believe |

Test it this way: ask two managers, separately, what they'd do if the date slipped by three weeks. If their answers match, you've given context. If they both say "I'd ask you", you've given information.

### Standards: what "good" means here

A standard isn't "be excellent". It's something you can point to: *a good incident review, a good bet card, a good hiring decision.* Show real examples, a strong one and a weak one, and explain the difference. And hold to them. **The standard isn't what you write. It's the worst thing you walk past without comment.**

### How much rope for each leader?

Grove's useful idea is that the right style depends on the person's experience *of that task*, and not on their seniority:

| Their experience of this task | You |
| --- | --- |
| **New to it** | Say what, when and how; check often |
| **Some** | Ask questions; discuss; support |
| **Plenty** | Agree the goal; watch the results |

A superb engineering manager who's making someone redundant for the first time is *new to it*. Treating her as "senior, so she'll be fine" isn't respect. It's neglect.

### Seeing past the reports

Four ways to know what's going on, without taking over:

1. **Meet the people below your managers,** two or three times a year each. These are often called *skip-level* meetings. Tell the managers, and say why. Ask, "What should I know that nobody's telling me?" Never overturn a manager's decision in the room.
2. **Read the raw material:** real errors, one incident review, one customer call each month.
3. **Reward bad news.** The first time a manager tells you something awful, your face decides whether there'll be a second time.
4. **Look for silence.** The team that never has a problem has either an excellent manager or a frightened one. Find out.

```mermaid
flowchart TD
    Y["You"] -->|"context,<br/>standards"| M["Four managers"]
    M -->|"decisions,<br/>results,<br/>early bad news"| Y
    M -->|"direction, support"| T["Their teams"]
    T -->|"work, problems"| M
    T -.->|"skip-level talks:<br/>listen, don't decide"| Y
    classDef b fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    class Y,M b
```

Notice which arrow is missing: a solid one from you to their teams. Each time you draw it, by giving an engineer an instruction directly, you erase a manager.

### Hiring a leader

It's the decision with the longest effect that you'll make. And most interviews are chats.

A 2022 review by Paul Sackett and colleagues re-examined decades of research on hiring. **Structured interviews** came out as the best single predictor of later performance, with a correlation of about 0.42. Unstructured ones managed about 0.19. Neither is wonderful. One's more than twice as good as the other.

Structured means: the same questions, in the same order, linked to the job; a scale written *beforehand*; and each interviewer scoring alone *before* anyone speaks.

Suppose that you choose the best of five candidates. If their real quality follows the usual bell curve, the expected gain over picking at random is:

```math
\text{gain} = r \times 1.16
```

Here $r$ is the correlation, and 1.16 is how far the best of five stands above average, in standard deviations.

```python
from random import gauss, seed

seed(7)


def gain(r: float, candidates: int = 5, trials: int = 40_000) -> float:
    total = 0.0
    for _ in range(trials):
        people = []
        for _ in range(candidates):
            quality = gauss(0, 1)
            score = r * quality + (1 - r * r) ** 0.5 * gauss(0, 1)
            people.append((score, quality))
        total += max(people)[1]
    return total / trials


for name, r in (("Chat", 0.19), ("Structured", 0.42), ("Perfect foresight", 1.0)):
    print(f"{name:18}{gain(r):.1f} standard deviations above average")

before, after = 4 * 5 * 45 / 60, 4 * 2 * 30 / 60
print(f"Hours a week on their problems: {before:.0f} before, {after:.0f} after")
```

Even a good process leaves a lot to luck. So take references seriously ("What would you *not* hire them for?"), give a realistic task, and agree what success looks like after 90 days, while you can both still be honest about it.

For a leader, ask about the past and not about beliefs (Day 13, once more):

- *"Tell me about someone who got better under you. What did you do?"*
- *"Tell me about somebody you had to let go. What did you do too late?"*
- *"When did your team know something important before you did?"*

Someone who has only ever succeeded either hasn't led for long, or isn't telling you.

### When a manager isn't working out

This is what separates people at this level. Three steps, and don't let the first one slide:

1. **Say it early and exactly.** "Your team's found out about three changes from someone else this month. I need them to hear it from you first."
2. **Help honestly, for a fixed time.** What would good look like by the end of next month? What will I do to help?
3. **Decide.** If it hasn't changed, act, with HR's advice and with kindness. The team has known for months, and is waiting to see whether you do.

## Where it breaks / what it is not (5 min)

**"I hire good people and get out of the way."** Half of it. Good people without context go quickly in four directions.

**"Asking questions means never answering."** If there's a fire, give the answer. If they've asked three times and are stuck, help. Questions as a game are infuriating.

**"My best engineer should be the manager."** Perhaps. It's a different job, not a prize. Let them try it for a while, with an honourable way back.

**"We're like a family."** Families don't have performance reviews. Say "team": we care about one another, and we have to do well.

**"Skip-level meetings undermine managers."** Only if you act on what you hear without them. Listen, thank, and take it back as a question.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "What's wrong with Sam's project?" | A full technical explanation. | "It's two weeks late. Sam's cut the scope and has a new date, and I believe it. He'll tell you the details tomorrow. If I'd needed to step in, I'd have told you before you asked." |
| **CEO:** "Can your best people work on my idea this month?" | "I'll sort it out." | "They could. It'd delay the missed-appointments work by a month, which two renewals depend on. Which would you like? I'll ask the managers how we'd do it with the least damage." |
| **HR:** "You've had that vacancy for four months." | "We can't find anyone good." | "Two came close. Both scored 2 out of 5 on developing people, and that's what this team needs. I'd rather wait six weeks than spend a year putting it right. Meanwhile, Mei's covering, with extra pay." |
| **Interviewer:** "You've only managed five people. Why should we give you thirty?" | "I'm a fast learner." | "I haven't led thirty, and I won't pretend I have. I've led work across four departments where nobody reported to me: here's the result. Here's someone I developed, who now leads a team. And here's how I'd spend my first 90 days with your managers." |

**Three harder trade-offs**

1. **Letting someone fail.** You can see that a manager's plan won't work. Do you say so? Weigh it as you did with agents: consequence, and reversibility. If it'll cost two weeks and teach something, ask one question and let it run. If it'd hurt a customer or a person, use your authority, and say why.
2. **Loyalty upwards and downwards.** The CEO makes a decision that you argued against. In front of your managers, do you say so? Say, "I argued for something else, I was heard, and this is what we're doing. Here's why it can work." Privately blaming the CEO wins you a warm afternoon, and teaches four leaders to do the same to you.
3. **Fairness and speed with people.** You've lost confidence in someone, and you're still following the proper steps. It feels slow. Those steps protect them from your bad week, and protect everyone else, who are watching to see how you treat people when they're no longer useful to you.

**Building this experience before you have the title.** You can't get thirty reports next month. You can: lead a cross-department programme through its *leads* and not by yourself; coach two people who lead others; run a properly structured hiring process and keep the scores; stand in for your boss for three weeks. Write down what you tried and what happened. Each is a true story for the interview above.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. What does the passenger seat stand for? List as many of the six parts of the context page as you can, and explain why solving Sam's problem made Sam weaker.

<details>
<summary>Hint</summary>

Change, why, won't trade, give up first, yours, tell me at once.
</details>

<details>
<summary>Worked solution</summary>

You're responsible for the journey without controlling the car, and reacting late makes the driver worse. Context: what we want to change, why now, what we won't trade, what we'd give up first, what's theirs to decide, what you want to hear at once. Solving it taught Sam to bring the next one, and taught his team that decisions come from you. If you remembered only "delegate more", that was yesterday. Today is about what they need so that they can decide *well*.
</details>

**Exercise 2: Direct application.** Write the one-page context sheet for a group that you lead, formally or not: a project, a working group, your present team. Then test it. Ask two of them, separately: "If we lost three weeks, what would you drop?" Compare the answers with yours.

<details>
<summary>Hint</summary>

"What we'd give up first" is the line that people leave blank. It's the useful one.
</details>

<details>
<summary>Worked solution</summary>

An example, for a working group on AI in an invented building-supplies company:

- **Change:** quotes for trade customers from 2 days to 2 hours, by September.
- **Why now:** 3 of our 10 biggest customers have said that they order elsewhere when they're in a hurry.
- **Won't trade:** prices must be right. Nobody's pay is affected during the trial.
- **Give up first:** the mobile version, then the nicer design.
- **Yours:** how the trial runs, which branch, up to £5,000.
- **Tell me at once:** any wrong price sent to a customer; any branch manager who's lost faith.

**The test:** both should say "the mobile version". If one says "We'd test less", you've found a quality problem before it happened, for the price of a conversation. Rewrite the sheet, and thank them.
</details>

**Exercise 3: Stretch.** In a skip-level meeting, an engineer says that her manager, Priya, takes credit for the team's ideas, and that two people are looking for other jobs. She asks you not to tell Priya. Priya's results are the best in your organisation. What do you do in the next two weeks?

<details>
<summary>Hint</summary>

It's one report, from one side. What did Day 16 say about evidence? And what can you promise?
</details>

<details>
<summary>Worked solution</summary>

**In the room:** thank her. Be honest: *"I won't say it was you. I can't promise to do nothing. What would you like to see happen?"* Ask for examples: "When did it last happen?"

**Check without accusing.** One person is a signal and not a finding. Look at what you can see for yourself: whose names are on recent presentations? What do the leaving figures say? Hold the skip-level talks that you'd already planned with others on the team, using the same open question for everyone.

**Talk to Priya** about the *standard*, and not the complaint: *"In the last three reviews I've heard your name and not your team's. I'd like to hear who did what. Could Ines present next time?"* You can say that from your own observation, so nobody is exposed. Watch what she does. Many people simply don't realise.

**If it's a pattern,** use the three steps: say it exactly, help for a fixed time, decide. Her results don't cancel it out. If two good people leave, the results will leave with them, about six months later. This quarter's numbers are a lagging measure of how someone leads.

**What not to do:** march in and tell Priya that someone's complained. She'll know who by lunchtime, and nobody will tell you anything again.
</details>

**Exercise 4: Spaced callback (Days 37 and 28).** (a) A manager tells you, "Everything's on track." Treat it as content from outside your control (Day 37). What limits the damage if it isn't true? (b) You need someone to lead AI safety testing. Use build, buy or partner on *people*: grow somebody, hire, or use a consultancy? When does each make sense?

<details>
<summary>Hint</summary>

(a) Not suspicion: layers. (b) Does it set you apart? How soon do you need it?
</details>

<details>
<summary>Worked solution</summary>

(a) You're not assuming bad faith. You're arranging things so that a mistaken report does little harm. Agree *evidence* and not adjectives: "Show me the last 20 real cases." Have more than one source: customers, raw data, skip-level talks. Limit the blast radius with short stages and decision dates. And make honest reports cheap: "It's red" should bring help, and never an audience.

(b)
- **Grow** when you've got six months or more, the skill sets you apart, and someone is keen. Cheapest over time, and it shows everyone else that they can grow here.
- **Hire** when it's lasting, you need it soon, and nobody inside can judge it well. Allow four to six months, including the search and the slow start.
- **Consultancy** when it's urgent or temporary, or you need an outside view. Put it in the contract that they work *beside* one of your people, who'll take over by a named date. Otherwise you're renting your own judgement, for ever.

Safety testing sits close to what makes customers trust you, so aim to own it. A good answer is often two of them: a consultant for three months, paired with the person that you're growing.
</details>

**Transfer — apply it (all levels):**

> *"The person who brings me the most problems is ______. The last one was ______. Next time I'll ask ______ rather than answer. What they're missing, and I haven't given them, is ______."*

## Connect it back

Forty-two days ago you began with a lemonade stand. You can now find value, prove it, choose a direction, make it safe and lead people through it. Notice, though, that nearly everybody in these last pages has been *on your side*. There's still one person across the table who controls the money, has seen a hundred confident plans and remembers how most of them ended. Tomorrow, she says no.

**The question you can now answer:** if you were away for a month, which decisions would wait for you, and why?

## Suggested readings for today

**Required if you have 15 extra minutes:** Camille Fournier, *The Manager's Path: A Guide for Tech Leaders Navigating Growth and Change* (O'Reilly, 2017), Chapter 7, "Managing Managers". *Practical and honest, by someone who moved from engineering to CTO. If you have longer, Chapter 8 describes the step after.*

**If you want the deep version:**

- Paul Sackett and colleagues, ["Revisiting meta-analytic estimates of validity in personnel selection"](https://doi.org/10.1037/apl0000994), *Journal of Applied Psychology* 107(11), 2022. *The evidence on hiring methods. Read the abstract and find the summary table.*
- Marty Cagan, *Inspired* (2nd ed., 2017), the part on product teams. *A picture of teams that are given problems and not features. Compare it with your context page.*

---

## Navigation

← **Previous:** [Day 41 — From Doing to Multiplying](./day-41-from-doing-to-multiplying.md)  
→ **Next:** [Day 43 — The CFO Says No](./day-43-the-cfo-says-no.md)
