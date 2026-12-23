# Day 39 — Why It Gets Worse Before Anyone Uses It

> **Today's one idea:** Gains lag because adoption needs hidden investment.
> **Reading time:** ~65 min · **Prereqs:** Day 10, Day 21, Day 26
> **Primary source for today:** Brynjolfsson, Rock & Syverson, "The Productivity J-Curve: How Intangibles Complement General Purpose Technologies" (2021)
> **Before you start:** Without looking, give the four steps of an incident's first hour, and say who mustn't fix the bug.

## The hook (2–4 min)

You've typed with two fingers for twenty years. You're quite quick at it. Today you decide to learn to type properly.

On Monday you're terrible. An email that took five minutes takes fifteen. By Wednesday, you hate it. A colleague walks past and says, "Weren't you faster before?" You were.

At this point, almost everyone goes back to two fingers. Not because touch-typing doesn't work, but because **it got worse first, and nobody had warned them.**

Every serious AI programme has a Wednesday. Yours will arrive around month five, at about the time when the CFO asks for a progress report.

## Building the intuition (15 min)

An invented logistics company gives 200 planners an AI assistant. The business case is simple. It costs £100,000 to set up and £20,000 a month to run. Once everyone uses it, it saves £80,000 a month. So it earns £60,000 a month, and pays for itself **in under two months**.

Here's what happens:

| Month | Share really using it | Saving | Hidden costs that month | Total so far |
| --- | --- | --- | --- | --- |
| 0 | — | — | — | −£100,000 |
| 1 | 5% | £4,000 | £40,000 | −£156,000 |
| 3 | 20% | £16,000 | £35,000 | −£247,000 |
| **5** | 45% | £36,000 | £20,000 | **−£277,000** |
| 8 | 75% | £60,000 | £5,000 | −£203,000 |
| 12 | 80% | £64,000 | 0 | −£27,000 |
| **13** | 80% | £64,000 | 0 | **+£17,000** |
| 18 | 80% | £64,000 | 0 | +£237,000 |

It works! After 18 months it's £237,000 ahead. But look at month 5. It's £277,000 down, nearly three times the set-up cost, and *getting worse every month until then*. Anyone comparing it with "under two months" would cancel it. Many do, close to the lowest point.

What were the hidden costs, £195,000 in all?

- Two weeks of slower work while each planner learned
- Training, and the time of those who gave it
- Running the old way alongside, "just in case"
- Rewriting procedures that no longer made sense
- Meetings about whose job had changed

None of these was in the business case. They aren't on any invoice. They're in everybody's timesheet, disguised as an ordinary bad month.

And what if adoption had stopped at 40%? It would save £32,000 and cost £20,000. After 18 months the company would still be **£209,000 down**. It's the same tool. The difference between a success and a disaster is 40 points of adoption.

## The formal picture (20–25 min)

### The J-curve

Economists Erik Brynjolfsson, Daniel Rock and Chad Syverson studied why productivity, as measured, often *falls* when a powerful new technology arrives. Their explanation: such technologies need large investments in things you can't touch, such as new processes, skills and ways of organising. While a firm is making them, the cost is visible and the asset isn't, so productivity looks worse than it is. Later the investments pay off, and it looks better. Drawn on a graph, it's the letter J.

```mermaid
%%{init: {"themeVariables": {"xyChart": {"plotColorPalette": "#1e40af, #b91c1c"}}}}%%
xychart-beta
    title "Total so far (thousands of pounds)"
    x-axis "Month" 0 --> 18
    y-axis "Pounds, thousands" -300 --> 300
    line [-100, -156, -208, -247, -273, -277, -264, -238, -203, -159, -115, -71, -27, 17, 61, 105, 149, 193, 237]
    line [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

(The red line is zero.) The paper is about whole economies, and your programme is one firm, so borrow the shape and not the numbers. It's Day 26's factory seen from the accounts department: rearranging the building shows up as a loss.

**A warning.** "It's a J-curve" is also what people say about things that are simply failing. A real dip has *early signs of the climb*: use is spreading, the old way is being switched off, and people who've finished learning are faster. If none of those is happening, it isn't a J. It's a slope.

### Showing it before it happens

Put the curve in the original request, with three numbers: **the lowest point, the month it comes, and the signs you'd expect by then.**

> "We'll be about £280,000 down in month 5. That's the plan. By then I'd expect 45% weekly use, and one depot with the old system closed. If we're below 25%, I'll recommend that we stop."

The same £277,000 is a scandal if it's discovered, and a milestone if it's been predicted. That sentence is worth more than any amount of explaining afterwards. It also contains a turnaround time (Day 29), which makes the patience you're asking for believable.

### Four levels of "adoption"

"85% of staff have logged in" tells you almost nothing. Measure the right step:

| Level | The sign | What it's worth |
| --- | --- | --- |
| **1. Access** | Has an account | Nothing |
| **2. Tried** | Used it once | Nothing |
| **3. Habit** | Uses it weekly for the main job | Some |
| **4. Relied on** | **The old way is closed** | Nearly all of it |

The value comes at level 4, because only then do the old costs stop. Until then you're paying for both.

### Why aren't they using it?

"They're resistant to change" is a diagnosis that ends thinking. There are four different reasons, and each needs a different cure:

| Reason | What you hear | Cure | Doesn't help |
| --- | --- | --- | --- |
| **It doesn't help them** | "It takes longer." | Fix the product; watch them work | Training |
| **They can't yet** | "I tried it once." | Practice on real tasks, with help at their desk | An email with a link |
| **They're afraid** | Silence. "Interesting." | An honest answer about jobs | "Nobody needs to worry" |
| **They're not rewarded** | "I'm measured on calls per hour." | Change the measure or the target | Enthusiasm |

Start with the first. It's the most common, and teams like yours are the least willing to hear it. Ask five non-users, in Day 13's way: "Talk me through your last plan. Where did you think of using it, and what happened?"

Then the third. If people think that the tool's purpose is to replace them, then using it well is an act of self-harm. What do you say? **Only what's true, and what the CEO will stand behind.** "We expect to need fewer hours on routine planning. Nobody will lose their job because of this in the next 12 months. We'll retrain anyone who wants to move to customer planning, starting in April. After that I don't know, and I'll tell you when I do." People can deal with bad news. They can't deal with a smile they don't believe.

Day 21 adds something practical here: people accept an imperfect algorithm more readily when they can *adjust* it. An edit button does more for adoption than a launch party.

### The order that works

1. **One team, completely,** through all four levels, before a second team starts. Twenty people relying on it teach you more than 200 trying it.
2. **Choose respected sceptics,** and not only enthusiasts. When the sceptic says "It's all right, actually", the building hears.
3. **Give people time.** If learning costs two weeks, lower their targets for two weeks. If you don't, you've asked them to pay for your programme out of their evenings.
4. **Change what's measured** at the same time as the tool.
5. **Name the day on which the old way closes,** and keep to it.

```python
ADOPTION = [0.05, 0.10, 0.20, 0.30, 0.45, 0.60, 0.70, 0.75] + [0.80] * 10
HIDDEN = [40, 40, 35, 30, 20, 15, 10, 5] + [0] * 10


def curve(ceiling: float = 1.0) -> list[float]:
    total, path = -100.0, []
    for used, hidden in zip(ADOPTION, HIDDEN):
        total += 80 * used * ceiling - 20 - hidden
        path.append(total)
    return path


full = curve()
low = min(full)
print(f"Lowest point: {low:.0f} thousand in month {full.index(low) + 1}")
print(f"Back above zero in month {next(m for m, t in enumerate(full, 1) if t > 0)}")
print(f"Month 18: {full[-1]:.0f} at 80% use, {curve(0.5)[-1]:.0f} at 40%")
```

## Where it breaks / what it is not (5 min)

**"If we build something good, they'll use it."** Some will. People who are already coping have little reason to change, and most people are coping.

**"Make it compulsory."** You'll get logins. People told to use something that doesn't help will do the job the old way and then type it in. Compulsion works *after* the tool has been shown to help, as the way of closing the old one.

**"We need more training."** Sometimes. First check reason one. Training people in something that slows them down teaches them only that you don't listen.

**"Productivity is down, so it's not working."** Or it's month four. Look at the signs, not only at the total.

**"Adoption is HR's job."** You own the outcome. If they don't use it, there's no product, whatever the model scores.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO, month 5:** "You said two months. We're £277,000 down." | "These things take time." | "In March I showed you £280,000 at this point, and here we are. Weekly use is 45%, against a plan of 45%. The Leeds depot closed its old system on the 1st, and it's saving its full share. I expect us to be back to zero in April." |
| **CEO:** "Everyone has access. Why isn't it transforming anything?" | "We need a culture change." | "Because 60% have tried it and 20% rely on it. The planners are paid by plans completed per hour, and it slows them for two weeks. I need you to agree lower targets for those two weeks." |
| **Head of operations:** "My people are too busy to learn it." | "It'll save time in the long run." | "They are. So let's take one team of twenty, and I'll pay for two temporary staff to cover them. If they aren't faster by week six, I'll leave the others alone." |
| **Staff meeting:** "Are you replacing us?" | "AI will free you for higher-value work." | "It'll do much of the routine planning. We've promised no redundancies from this before next December, in writing. After that I can't promise. What I can do is pay for training now, and here's how to sign up." |

**Three harder trade-offs**

1. **How much truth about jobs, and when?** If you know that roles will go and you say nothing, people will find out, and nobody will believe the next programme. If you speak too early, you'll frighten people over something that may not happen. A decent rule: say what you know, say what you don't, and give the *date* when you'll know more. Consult staff representatives where the law requires it, and probably before that.
2. **Whose saving is it?** If the assistant gives each planner five hours a week, who gets them? If the company takes all five, planners will quietly hide the gain. Share it openly: "Three for more customers, one for training, one so that you go home on time." You'll receive three real hours instead of five imaginary ones.
3. **When to stop pushing.** You've had six months, and one team simply won't move. Before you escalate, consider that they may be right. Teams with unusual work often are. An honest exception costs less than a false victory.

**What separates leaders here.** Technical leaders tend to treat adoption as something that happens after the work. It *is* the work. In the example, £120,000 went on buying and starting the tool, and £195,000 on people learning to live with it. If your plan spends nine-tenths of its attention on the first number, it's a plan to buy software.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Draw the J and mark on it: the lowest point, two signs that it's a J and not a slope, and where the hidden costs are. Then name the four reasons why people don't use something.

<details>
<summary>Hint</summary>

Typing on Wednesday. And the most common reason isn't fear.
</details>

<details>
<summary>Worked solution</summary>

It falls from the start, reaches its lowest point (month 5, −£277,000), and climbs through zero (month 13). Hidden costs are in the falling part: slower work, training, running two systems, rewriting procedures. Signs of a real J: use spreading at the *habit* level, the old way closing, people who've finished learning getting faster. The four reasons: it doesn't help, they can't yet, they're afraid, they aren't rewarded for it. If you wrote "resistance to change", which of the four did you mean?
</details>

**Exercise 2: Direct application.** Choose an AI tool at your company. Find out, with real numbers if you can, how many people are at each of the four levels. Ask three non-users to talk you through their last task. Which of the four reasons is it? Write the one change you'd make, and the date on which the old way would close.

<details>
<summary>Hint</summary>

If the old way has no closing date, which level is the highest that anyone can reach?
</details>

<details>
<summary>Worked solution</summary>

An example: an AI that writes visit notes for 60 field engineers at an invented lift company.

- **Access** 60, **tried** 48, **habit** 14, **relied on** 0. The old form is still required "for the records".
- **Three non-users:** all said the same: "I dictate it, and then I have to fill in the form as well."
- **Reason:** it doesn't help them. It *adds* work. Nobody was afraid, and nobody needed training.
- **One change:** the AI's note fills in the form. The engineer checks and signs.
- **Old form closes:** 1 March, depot by depot, starting with Bristol.

It looked like 80% adoption (48 of 60) and was in fact zero at the level that saves money. Three conversations found what two satisfaction surveys had missed. If your three people gave three different reasons, talk to three more before you choose.
</details>

**Exercise 3: Stretch.** It's month 5. You're £290,000 down against a planned £280,000. Weekly use is 28%, against a plan of 45%. In your request, you'd said that you'd recommend stopping below 25%. Your best team is at 70% and clearly faster. Three teams are below 10%. The CFO has asked for your recommendation. What is it?

<details>
<summary>Hint</summary>

An average of 28% describes none of the teams. And what does your own rule say?
</details>

<details>
<summary>Worked solution</summary>

By your rule, 28% is above the stopping line and well below plan. So it's the "in between" zone: not a success, and not an automatic stop.

Don't defend the average. Look at the split. It works where it's been adopted fully (70%), so the *product* isn't the problem, at least for that kind of work. Find out in a week why three teams are below 10%. Different work? A manager who's against it? Targets?

**Recommend:**

*"We're behind. Use is 28% against 45%. In one depot it's 70%, and that depot saves its full share. In three it's hardly used. I recommend that we stop the rollout to those three, put all the support into the two teams that are halfway, and close the old system in the first depot on the 1st. That cuts the monthly cost by about a third. If the two halfway teams aren't above 50% in eight weeks, I'll recommend keeping it only where it works. I'd forecast payback in month 17 and not 13."*

(The cost cut and the new date are estimates, and should be worked out before you say them.)

You've kept your promise about the rule, reduced the spending, given a new date for a decision, and told the truth first. A CFO will remember that longer than the £290,000.
</details>

**Exercise 4: Spaced callback (Days 34 and 25).** (a) Design a small control loop for *adoption*: limit, sensor, action. (b) A company says, "Our strategy is to get 100% of staff using AI." Apply Day 25: what's missing, and what might go wrong if they succeed?

<details>
<summary>Hint</summary>

(a) What would you measure weekly at level 3 or 4? (b) Is that a diagnosis, a policy or an action?
</details>

<details>
<summary>Worked solution</summary>

(a) **Limit:** in each team that's gone live, at least 50% weekly use for the main task by week 6. **Sensor:** weekly use from the system, *plus* two conversations a week with non-users. **Action if below:** pause that team's rollout, and watch three people work, within five days. No second email. **Trigger:** any new version, or a change in targets, starts the clock again.

(b) It's neither a diagnosis nor a policy. It's a measure of activity, posing as a strategy. There's no foot in it: what's wrong that this would cure? If they succeed, staff will use AI in order to be counted. You'd see more emails, longer documents and summaries of summaries, with the bill rising each month (Day 1) and nothing better for a customer. A better version begins with a problem: "Customers wait nine days for a quote because three teams retype the same information. We'll use AI, where it helps, to make that one day." Some staff may never need it. That's fine.
</details>

**Transfer — apply it (all levels):**

> *"We've given ______ to ______ people. ______ of them rely on it. The main reason that others don't is ______. The old way closes on ______. At our lowest point we'll be ______ down, in ______."*

## Connect it back

Six months ago the problem was the model. Then it was the money, the evidence, the strategy, the risk. Today it's 200 people, their targets and their fears, and none of them reports to you. You needed the Head of Operations to lower a target, HR to make a promise and IT to close a system. Who's allowed to decide each of those? If the answer is "It depends who's in the room", then tomorrow's page is the one you need.

**The question you can now answer:** how do you tell your CFO, *before* it happens, that things will get worse?

## Suggested readings for today

**Required if you have 15 extra minutes:** Erik Brynjolfsson, Daniel Rock and Chad Syverson, ["The Productivity J-Curve"](https://doi.org/10.1257/mac.20180386), *American Economic Journal: Macroeconomics* 13(1), 2021. *Read the introduction only. The modelling that follows is for economists; the intuition is for you.*

**If you want the deep version:** Paul A. David, "The Dynamo and the Computer", *American Economic Review* 80(2), 1990. *You met it on Day 26. This time, read it as a story about how long people take to change, and not about machines.*

---

## Navigation

← **Previous:** [Day 38 — When It Goes Wrong at 4pm on Friday](../../06-governance/days/day-38-when-it-goes-wrong.md)  
→ **Next:** [Day 40 — Who Gets to Decide?](./day-40-who-gets-to-decide.md)
