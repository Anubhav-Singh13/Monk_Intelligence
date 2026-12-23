# Day 40 — Who Gets to Decide?

> **Today's one idea:** An operating model is mainly a set of decision rights.
> **Reading time:** ~60 min · **Prereqs:** Day 34, Day 39
> **Primary source for today:** NIST, *AI Risk Management Framework 1.0* (NIST AI 100-1, 2023), the Govern function, on accountability; and Rogers & Blenko, "Who Has the D?" (2006)
> **Before you start:** Without looking, name the four levels of adoption, and say at which one the savings appear.

## The hook (2–4 min)

Five friends are trying to choose a restaurant.

"I don't mind." "Anywhere's fine." "Not Italian." "We had Thai last week." Forty minutes later they're standing in the rain, eating crisps. They aren't stupid, and they don't disagree about much. **Nobody knows whose decision it is.**

Now give one of them the job. "Sam chooses. Ask Priya, because of her allergy. Tell the rest by six." You'll be eating by half past seven. The choice may not be perfect. It'll be better than crisps.

Most arguments about "the AI operating model" are about boxes on a chart: central team or not, who reports to whom. Underneath, there's nearly always a restaurant.

## Building the intuition (15 min)

An invented retailer has eight departments, and they all want AI. It's tried two ways of organising it.

**Year one: everyone for themselves.** Each department buys its own. By December there are eight contracts at about £60,000 each, five of them for the same thing. Three use the same supplier at three different prices. No one can say how many systems are live. Two have customer data in places where it shouldn't be. But things *happened*: 14 products went live.

**Year two: everything through the centre.** A new AI team of 12 must approve and build it all. One shared platform costs £180,000 rather than £480,000. Everything's safe, and documented. And there's a queue.

How long is it? The team can handle 10 requests a week. You know this sum from computing, and few managers do:

| Requests arriving each week | How busy | Average wait before anyone starts |
| --- | --- | --- |
| 8 | 80% | 0.4 weeks |
| 9 | 90% | 0.9 weeks |
| 9.5 | 95% | **1.9 weeks** |
| 9.9 | 99% | **9.9 weeks** |

A slightly busier team isn't slightly slower. Near its limit, the queue explodes. By spring, departments wait two months. By summer they're buying their own again, and not telling anyone. **Year two had turned back into year one, but secretly.**

So which is right, central or local? Both failed, for the same reason. Each gave *every* decision to one side. But "Which supplier may see customer data?" and "What should the wording on the returns page be?" aren't the same kind of decision. The first is dangerous to get wrong, and only needs deciding once. The second is harmless, and gets decided every week by someone who knows about returns.

**Don't ask where AI should sit. List the decisions, and ask who should make each.**

## The formal picture (20–25 min)

### Three shapes

| Shape | How it works | Good at | Bad at |
| --- | --- | --- | --- |
| **Central** | One team decides and builds | Consistency, scarce skills, early days | Speed; knowing the work |
| **Federated** | Each department has its own | Speed, closeness to the work | Duplication, risk, learning |
| **Hub and spoke** | A centre sets rules and shared tools; departments own their uses | A balance | Unclear edges, unless they're written down |

Most companies of any size end up near the third. It's often announced and seldom *defined*, so everyone imagines their favourite version. The definition is the table below.

### The table of decision rights

For each important decision, name **one** decider. The article "Who Has the D?" by Paul Rogers and Marcia Blenko makes the case that unclear decision roles slow companies down, and that each decision needs a single point of accountability. A simple version has four roles:

- **Decides:** one role. It makes the call and answers for it.
- **Must agree:** can say no. *Very* few of these.
- **Is asked:** gives input and doesn't have a veto.
- **Is told:** afterwards.

| Decision | Decides | Must agree | Is asked |
| --- | --- | --- | --- |
| Which problems the department works on | **Department head** | — | AI lead |
| Money for stage 1 (up to £50,000) | **Department head** | — | AI lead, finance |
| Money for stage 2 | **Leadership team** | CFO | AI lead |
| Which suppliers may be used | **AI lead** | Security, data protection | Departments |
| Shared platform and tools | **AI lead** | — | Department engineers |
| Quality and fairness limits for a *red* use | **Risk panel** | Legal | Use owner |
| Launching a *green* use | **The team** | — | — |
| Launching a *red* use | **Use owner** | Risk panel | Sales, service |
| Switching a system off in an emergency | **Duty manager** | *Nobody* | — |
| Closing the old process | **Department head** | — | Staff, HR |

Read down the "Decides" column and you've got the operating model. The chart with the boxes is an illustration of it.

### Four rules for placing a decision

1. **Put it where the knowledge is,** unless there's a reason not to.
2. **Move it to the centre if** a mistake would hurt everybody, if it's rarely made, or if doing it once is much cheaper than eight times.
3. **Whoever decides must also feel the result.** If the centre picks the tool and the department carries the target, both will be unhappy, and both will be right.
4. **Count the vetoes.** If five people must agree, and each does so 90% of the time, only 59% of good ideas get through (0.9⁵).

```mermaid
quadrantChart
    title Where should this decision sit?
    x-axis "Made once" --> "Made every week"
    y-axis "A mistake stays local" --> "A mistake hurts everyone"
    quadrant-1 "Centre sets limits, local decides"
    quadrant-2 "Centre decides"
    quadrant-3 "Local, share the lesson"
    quadrant-4 "Local decides"
    "Supplier list": [0.2, 0.85]
    "Shared platform": [0.3, 0.7]
    "Red launches": [0.62, 0.88]
    "Prompt wording": [0.9, 0.15]
    "Which problem": [0.42, 0.24]
    "Green launches": [0.78, 0.32]
```

The top right matters most as you grow. When something's both frequent and dangerous, the centre can't decide each case without becoming a queue. So it decides the *rule*, and lets others apply it. That's what Day 34's lanes were.

### Don't run at 99%

For a central team with random arrivals, the average wait before starting is roughly:

```math
W = \frac{\rho}{\mu (1 - \rho)}
```

Here $\mu$ is how many requests it can handle in a week, and $\rho$ is how busy it is, as a share. As $\rho$ approaches 1, the bottom approaches zero, and the wait goes through the roof. (It's a simple model, but the shape is universal.)

There are only three remedies, and hiring is the slowest:

- **Send fewer:** let green cases skip the queue.
- **Make each one quicker:** templates, tools, one page and not ten.
- **Keep slack:** plan for 80%, and defend it when somebody calls it idle.

```python
def wait(arrivals: float, capacity: float = 10) -> float:
    busy = arrivals / capacity
    return busy / (capacity * (1 - busy))


for arrivals in (8, 9, 9.5, 9.9):
    print(f"{arrivals:4} a week: {wait(arrivals):4.1f} weeks before anyone starts")

without_green = 9.9 * 0.4  # six in ten requests are green and skip the queue
print(f"Green cases skip: {wait(without_green):.2f} weeks")
for vetoes in (1, 3, 5):
    print(f"{vetoes} vetoes: {0.9**vetoes:.0%} of good ideas pass")
```

Letting the green cases skip the queue turns ten weeks into less than one day. No one was hired.

### Who pays?

Money decides more than charts do.

| Model | Effect |
| --- | --- |
| **The centre pays for everything** | Departments ask for the moon. It's free. |
| **Departments pay for everything** | Only rich ones do anything. Nobody pays for shared tools. |
| **The centre pays for the platform and first stages; departments pay for running costs** | Trying is easy, and *keeping* something needs a real owner |

The third usually works best. When a department has to put the running cost in its own budget, you find out quickly what it's worth to them (Day 22).

### Where should the AI leader report?

It matters less than people think, and more than nothing. Under the **CTO**: strong on building, and weaker on changing how departments work. Under the **COO**: strong on processes. Under the **CPO**, or as a product role: strong on customers. To the **CEO**: broad reach, with the danger of owning nothing in particular. Ask which of the decisions in your table you'd actually hold. **Three real decisions under a CTO beat a seat beside the CEO with none.**

## Where it breaks / what it is not (5 min)

**"We're all aligned, so we don't need this."** You're aligned until two people want different things on the same Tuesday. The table is for that Tuesday.

**"We'll use a RACI chart."** You can. The trouble comes when four people are marked "accountable" for the same line, to avoid upsetting anyone. One decider for each line, or it isn't finished.

**"One decider means a dictator."** The decider has to ask those who must be asked, and explain the decision. What they don't have to do is wait for everybody to be happy.

**"Set it up once."** A company with three AI systems needs a different model from one with 80. Start more central, while skills are scarce, and hand decisions over as departments learn. Say so at the start, or it'll feel like losing ground each time.

**"The committee decides."** Committees advise. If a group really must decide, name the person who chairs it as the decider, and set a time limit.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "Should AI be centralised?" | "We recommend a hub-and-spoke model." | "Some decisions should. Suppliers, the platform and high-risk launches: once, in the centre. What to work on and when to launch something harmless: in the departments. Here are the ten decisions. I need you to settle two of them, where we disagree." |
| **Department head:** "I don't want to ask permission to improve my own department." | "It's company policy." | "For seven of these ten you don't. For the other three, a mistake would hit everyone. If my team takes more than a week, go ahead and copy me in." |
| **CFO:** "Why does each department have its own AI people?" | "They need dedicated support." | "Five do, because that's where the knowledge of the work is. They share one platform, which saves about £300,000 a year. I'd rather have five people close to the work than fifteen in a queue." |
| **Head of the central team:** "If they decide, what do we do?" | "You'll still be very important." | "You'll stop building everything, and make the other eight faster: the platform, the test tools, the hard cases. I'll measure you on *their* results." |

**Three harder trade-offs**

1. **Consistency or speed?** The centre will want one way of doing things. Two departments will be faster with their own. Let them differ where customers can't see it and risk is low. Insist where data, safety or the brand are involved. "One company, one way" sounds good and costs more than anyone calculates.
2. **Giving decisions away.** You'll be tempted to keep the interesting ones. Each decision that you keep is one that waits for you. Look at your calendar: how many things last week needed *you*, and how many needed only somebody? (That's tomorrow's page.)
3. **When someone ignores the table.** A powerful department head buys their own system. If nothing happens, the table is dead by Friday. If you make a scene, you'll be "the AI police". Go and see them: "What did you need that we were too slow to give you?" Fix that. *Then* bring the system inside the rules. If it happens again, it's the CEO's to settle, and you've agreed that with the CEO beforehand.

**How to introduce it.** Don't send a finished table to eight department heads. Take a blank one with the ten decisions down the side. Ask each of them, separately, "Who decides this today?" You'll get eight different answers. Show them side by side, without comment. The meeting that follows will be the easiest you've ever chaired.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Why did both year one and year two fail? Give the four roles in a decision, and say what happens to a queue when a team goes from 95% busy to 99%.

<details>
<summary>Hint</summary>

Each gave all of something to one side. And 1.9 weeks becomes…?
</details>

<details>
<summary>Worked solution</summary>

Year one gave every decision to the departments: fast, and duplicated, expensive and risky. Year two gave every decision to the centre: safe, and so slow that people went round it. Neither had sorted the decisions. The roles: decides (one), must agree (few), is asked, is told. The wait goes from about 2 weeks to about 10, though the team is only four points busier. If you wrote "hub and spoke" as today's idea, look again: that's a shape. The idea is who holds which decision.
</details>

**Exercise 2: Direct application.** Write down the ten most important AI decisions in your company. For each, put who decides *today* (be honest: "nobody" and "whoever shouts" are allowed) and who *should*. Mark the two where the difference costs most. Then ask one colleague to fill in the first column without seeing yours.

<details>
<summary>Hint</summary>

Include "Who may stop something?" and "Who decides that we've finished?"
</details>

<details>
<summary>Worked solution</summary>

An example of four lines, from an invented publisher:

| Decision | Today | Should be |
| --- | --- | --- |
| Which AI ideas get people | Whoever knows the CTO | Leadership team, each quarter |
| Which supplier may see authors' manuscripts | Nobody; three teams use three | **AI lead; Legal must agree** |
| When a tool is good enough to launch | The engineers who built it | **Use owner, against agreed limits** |
| Stopping a project | Never happens | Sponsor, on the bet card's date |

The two in bold cost most: one could end in a court case with authors, and the other means that the builders mark their own homework.

If your colleague's first column matches yours in seven or more lines, your company is unusually clear, and you need today's page less than most. Four or five is typical. Bring the two versions to your next leadership meeting. The gap is your argument.
</details>

**Exercise 3: Stretch.** You've been offered a job as Chief AI Officer at a mid-size firm. There's a good salary, a seat on the leadership team, two staff and "a mandate to drive AI across the business". Write five questions about decision rights for the final interview. Which answers would make you turn it down?

<details>
<summary>Hint</summary>

"Drive" isn't a decision. Which lines of the table would be yours?
</details>

<details>
<summary>Worked solution</summary>

1. *"Which decisions will be mine alone on the first day?"* Listen for verbs: choose, stop, spend. "Influence" and "champion" aren't decisions.
2. *"What's the budget, and can I move it without asking?"*
3. *"Tell me about the last time someone here tried to change how another department works. What happened?"* It's Day 13 again: ask about the past, and not the intention.
4. *"If the Head of Sales wants to launch something and I think it's unsafe, who wins? Who'd settle it?"*
5. *"Which business result will I be judged on after a year, and which of its causes will I control?"*

**Turn it down,** or negotiate, if: there's no budget *and* no decision that's yours; if they're surprised by question 4; or if question 5 gets "adoption of AI", with nothing about customers or money. Two staff isn't a problem in itself. Two staff and responsibility for "transforming the business" is a way of having somebody to blame.

You may still accept with your eyes open, by asking for two things in writing: the right to choose suppliers, say, and £200,000. A company that wants you will respect the question. Day 44 turns this into a method.
</details>

**Exercise 4: Spaced callback (Days 35 and 26).** (a) Who should decide *which kind of fairness* a product aims for? Place it in the table, with who must agree and who's asked. (b) Harbour's test-first redesign needs changes in sales, content, pricing and assessment, which have four different heads. What decision right has to exist before it can start?

<details>
<summary>Hint</summary>

(a) It's a value and not a calculation. (b) Who can settle a disagreement between the four?
</details>

<details>
<summary>Worked solution</summary>

(a) **Decides:** the leadership team, or one named executive, because it's a choice of values that the company will have to defend. **Must agree:** legal. **Is asked:** the data team, for options and costs; the use owner; and people who are affected, such as workers. **Is told:** customers and auditors, in public. What must *not* happen is a data scientist choosing it alone on a Thursday by picking a setting. That's the usual way, and it's unfair to them.

(b) One person must have the right to decide **across all four** for the ten pilot customers: price, contract, content and process. That could be the CEO or a named leader with the CEO's written backing. It can be limited: ten customers, six months, up to £300,000. Without it, each head can stop the redesign by politely looking after their own part, and none of them would be doing anything wrong. System changes fail less often through opposition than through four reasonable people each protecting a quarter of it.
</details>

**Transfer — apply it (all levels):**

> *"In my company, the decision to ______ is made by ______ today, and it should be made by ______. It costs us ______ each time. To change it, I need ______ to agree."*

## Connect it back

Yesterday you needed eight people's help. Today you know which decisions are theirs, which are yours and which belong to nobody. Look once more at the column that's yours. If you're honest, it holds things you could give away and haven't. You're quick, you're good at them, and it's easier to do it yourself. That instinct built your career. From tomorrow, it's the thing in your way.

**The question you can now answer:** when two departments disagree about an AI launch, whose decision is it, and does everybody know?

## Suggested readings for today

**Required if you have 15 extra minutes:** Paul Rogers and Marcia Blenko, "Who Has the D? How Clear Decision Roles Enhance Organizational Performance", *Harvard Business Review* 84(1), January 2006. *A classic, practical article on giving each decision one clear owner. Its roles are slightly different from today's four.*

**If you want the deep version:** NIST, [*AI Risk Management Framework 1.0*](https://doi.org/10.6028/NIST.AI.100-1) (2023), **Govern 2**, on accountability, roles and training. *Check your table against it: does it say who's responsible for each risk, and do they know?*

---

## Navigation

← **Previous:** [Day 39 — Why It Gets Worse Before Anyone Uses It](./day-39-worse-before-better.md)  
→ **Next:** [Day 41 — From Doing to Multiplying](./day-41-from-doing-to-multiplying.md)
