# Day 21 — Designing for the Wrong Answer

> **Today's one idea:** Trust depends on how users detect and recover from errors.
> **Reading time:** ~55 min · **Prereqs:** Day 20
> **Primary source for today:** Dietvorst, Simmons & Massey, "Algorithm Aversion: People Erroneously Avoid Algorithms After Seeing Them Err" (2015)
> **Before you start:** Without looking, explain where the 1% limit for serious errors came from, and why visa questions had no percentage.

## The hook (2–4 min)

You miss a turning. Your satnav doesn't apologise, argue or give up. It says "Recalculating", and a moment later you have a new route. You've forgotten the mistake before the next junction.

Now imagine a satnav that's right more often, but when it's wrong it sends you confidently down a dead-end track, in the dark, and has nothing else to say.

You'd forgive the first one a hundred mistakes. You'd throw the second out of the window after one.

They differ in **what happens after the error**, and that isn't decided by accuracy. Somebody designed it, or forgot to.

## Building the intuition (10–15 min)

An invented finance team processes 10,000 invoices a month. An AI assigns each to an account, and it's right 97% of the time. So 300 are wrong each month. If a wrong one is found at year end, it costs £40 to put right.

Here's the same model in four different products.

**Design A: silent.** The AI posts everything automatically. Nobody sees a mistake until the year-end audit. Cost: 300 × £40 = **£12,000 a month**.

**Design B: check everything.** Every invoice waits for a person to click "Approve". Each takes 30 seconds, or 20p, so £2,000 a month. But after the fortieth correct one in a row, people stop reading. They catch only 40% of the errors. The other 180 cost £7,200. Total: **£9,200**.

**Design C: show doubt.** The AI marks the 10% it's least sure of. That 1,000 contains 70% of the errors, and people look properly, because there's a reason to. They spend a full minute on each (40p) and catch 90% of what's there: 189 errors. The other 111 slip through. Total: £400 + £4,440 = **£4,840**.

**Design D: show doubt, and make it easy to undo.** The same as C, plus a weekly list of unusual entries, and a button that corrects one everywhere. A mistake found this way costs £15, not £40. Total: £400 + £1,665 = **£2,065**.

| Design | Same model, 97% accurate | Monthly cost of errors |
| --- | --- | --- |
| A | Silent | £12,000 |
| B | Check everything | £9,200 |
| C | Show doubt | £4,840 |
| **D** | **Show doubt, easy to undo** | **£2,065** |

To match D by improving the model alone, design A would need to be more than **99.4%** accurate. That might take a year, if it's possible at all. The redesign might take a month.

And did you notice B? "There's a human in the loop" sounds like the safe choice. It's the second worst one here.

## The formal picture (15–20 min)

Every AI error passes through three gates, and each one is something you can design:

```mermaid
flowchart LR
    E["AI makes<br/>an error"] --> D{"Detected?"}
    D -- "No" --> H["Harm grows<br/>quietly"]
    D -- "Yes" --> R{"Easy to<br/>recover?"}
    R -- "No" --> L["Costly fix,<br/>trust lost"]
    R -- "Yes" --> G["Small cost,<br/>trust kept"]
    G --> F["Learn:<br/>feeds the<br/>next version"]
    classDef bad fill:#fee2e2,stroke:#991b1b,color:#7f1d1d
    classDef good fill:#dcfce7,stroke:#166534,color:#14532d
    class H,L bad
    class G,F good
```

### Detect: help people see it

| Technique | Example | Watch out for |
| --- | --- | --- |
| **Show doubt** | "Not sure: please check" on 10% | Only works if doubt is *calibrated*: the marked ones really must be wrong more often |
| **Show the source** | Link each figure to the line it came from | A link nobody clicks is decoration |
| **Point the eye** | Highlight the date, amount and name | Shows where to look, and also where people *won't* look |
| **Check by rule** | "The total doesn't match the lines" | Cheap and certain, so do it first |

### Recover: make it cheap to be wrong

Undo. Edit before sending. A delay before anything goes out. A clear route to a person. The earlier an error is caught, the less it costs, so **a reversible action needs much less accuracy than an irreversible one**. When you can't raise accuracy, ask whether you can make the action reversible.

### Learn: don't waste the correction

Each time somebody corrects the AI, they've given you a labelled example for free. Record what it said, what they changed it to, and why, if they'll tell you. A product that throws this away will make the same mistakes next year.

### What the evidence says about trust

In the 2015 experiments, people watched an algorithm and a human make forecasts. After seeing the algorithm err, they were less willing to use it, **even when it had done better than the human**. The authors called this **algorithm aversion**. People seem to forgive another person's mistakes more readily than a machine's.

A follow-up study by the same authors (2018) found something you can use: people were much more willing to rely on an imperfect algorithm **if they could adjust its output, even slightly**. So the "edit" button does more than fix errors. It's part of why people use the system at all.

But the opposite failure is just as real. When a system is usually right, people stop checking, as in design B. This is **over-reliance**, and it gets *worse* as the model improves:

| | People trust it | People don't |
| --- | --- | --- |
| **It's right** | Value | Wasted: the good model that nobody uses |
| **It's wrong** | Harm: the error goes through | Protection |

You aren't aiming for more trust. You're aiming for trust **in the right places**: high where it's reliable, low where it isn't. This is called calibrated trust, and the interface has to teach it, case by case.

```python
def monthly_cost(errors, reviewed, cost_per_review, caught, cost_if_missed) -> float:
    return reviewed * cost_per_review + (errors - caught) * cost_if_missed


ERRORS = 300
designs = {
    "A silent": monthly_cost(ERRORS, 0, 0, 0, 40),
    "B check all": monthly_cost(ERRORS, 10_000, 0.20, ERRORS * 0.4, 40),
    "C show doubt": monthly_cost(ERRORS, 1_000, 0.40, ERRORS * 0.7 * 0.9, 40),
    "D plus undo": monthly_cost(ERRORS, 1_000, 0.40, ERRORS * 0.7 * 0.9, 15),
}
for name, cost in designs.items():
    print(f"{name:13} {cost:7,.0f}")
```

## Where it breaks / what it is not (5 min)

**"There's a human in the loop, so we're covered."** A person is a safeguard only with four things: **time** to look, **information** to judge, **authority** to disagree, and a **reason** to stay alert. Take away any of them and you have someone to blame, not a control.

**"Show a confidence percentage."** "87% confident" means little to most people, and language models' own statements of confidence aren't dependable. Two or three plain levels, tested against real error rates, usually work better.

**"Add a disclaimer."** "AI can make mistakes" helps nobody find *this* mistake. It protects the company's feelings.

**"Explanations build trust."** They can, including when the answer is wrong. A fluent, mistaken explanation is persuasive. Evidence that people can check beats reasoning they can only admire.

**"Good design makes up for a bad model."** Only to a point. If a third of outputs are wrong, people will spend their day correcting. Fix the model, or narrow the task.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **Board:** "Is there a human in the loop?" | "Yes, always." | "For the 10% it's unsure of, and for anything we can't undo. We tested the reviewers with planted errors last month, and they caught 9 in 10. When we asked them to check everything, they caught 4." |
| **CFO:** "Why spend on design? The model's accurate." | "User experience matters." | "The model costs us £12,000 a month in errors as it stands. This redesign takes it to about £2,000 with no change to the model." |
| **COO:** "My team doesn't trust it. They redo everything." | "They need training." | "They've seen it fail with no warning. We're adding source links and an edit step, and letting them choose which cases it handles first. I'd expect use to rise once they can correct it." |
| **CEO:** "Can we remove the reviewers now that it's better?" | "Let's keep them for safety." | "For small invoices, yes: we can undo those. Above £10,000, not yet. I'd rather move the reviewers to the risky cases than remove them." |

**Three harder trade-offs**

1. **The reviewer you're wearing out.** Reviewing AI output is dull, and vigilance fades. If the job becomes clicking "Approve" 800 times a day, your best people leave and the rest stop looking. Plan the job, not only the screen: fewer and harder cases, variety, and planted test errors with feedback.
2. **The skill that disappears.** If juniors never do the easy cases, who'll be able to judge the hard ones in five years? Sometimes you deliberately leave work with people as training. It costs money now, and only a senior leader is likely to argue for it.
3. **Friction on purpose.** Your product team wants everything smooth. Sometimes a pause is the safety feature: "You're about to send this to 4,000 customers. Type the number to confirm." Decide where you *want* it to be hard.

**Who carries the blame?** When a reviewer approves an AI error, whose fault is it? If your procedures say "the human is responsible" but the design made catching it unlikely, you've built a place to put blame. Regulators and courts increasingly look past the signature to ask whether oversight was real. So should you.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Name the three gates, explain why "check everything" did badly, and describe what the follow-up study found that you can use.

<details>
<summary>Hint</summary>

After the error: seen? fixed? used? And think of the edit button.
</details>

<details>
<summary>Worked solution</summary>

Detect, recover, learn. Checking everything failed because nearly everything was right, so people stopped looking and caught only 40%. It cost a lot and gave a false sense of safety. The follow-up study found that people rely on an imperfect algorithm far more readily when they can adjust its output, even slightly. If you wrote that "trust depends on accuracy", look at the four designs again: accuracy never changed.
</details>

**Exercise 2: Direct application.** A council uses AI to draft 4,000 letters a month. 2% contain a serious error, costing about £50 each to put right if sent. In design 1, staff read each letter for a minute (£24 an hour) and catch half the errors. In design 2, the system highlights dates, amounts and names, with links to the source; checking takes 20 seconds, and staff catch 80%. Compare the costs. Then sketch design 3, which should beat both, and say how you'd find out whether it does.

<details>
<summary>Hint</summary>

There are 80 errors. For design 3: could software check any of those highlighted facts?
</details>

<details>
<summary>Worked solution</summary>

- **Design 1:** 4,000 × 40p = £1,600, plus 40 missed × £50 = £2,000. Total **£3,600**.
- **Design 2:** 4,000 × 13.3p ≈ £533, plus 16 missed × £50 = £800. Total **about £1,330**.

**Design 3:** software compares every date, amount and name with the case record, and only mismatches go to a person. Letters about sensitive matters (evictions, benefit cuts) are always read in full. Letters wait an hour before sending, so mistakes can be recalled.

To test it, plant 50 known errors among real letters, without telling the reviewers which, and count what gets caught. Tell staff beforehand that this happens, so that it feels like a fire drill and not a trap.
</details>

**Exercise 3: Stretch.** From earlier sampling, you know that about 3% of AI outputs are wrong. Your reviewers approve 99.5% of them. A manager says, "Excellent, quality is high." What does this tell you, and what do you do on Monday?

<details>
<summary>Hint</summary>

If the reviewers caught everything, what would the approval rate be?
</details>

<details>
<summary>Worked solution</summary>

If they caught every error, they'd reject about 3%. They reject 0.5%. So, even if every rejection is right, they catch **at most about 1 error in 6** (0.5 ÷ 3 ≈ 17%). The high approval rate is evidence of a *failing* check.

On Monday: confirm it with planted errors. If it holds, don't blame the reviewers, because the design asks for something people can't do. Cut the number they see, mark the doubtful ones, and show the evidence next to each decision. In the meantime, treat the process as unreviewed: is anything irreversible going out? If so, slow that part down today.

Also change your report. "99.5% approved" should never appear again without "and they caught X% of planted errors".
</details>

**Exercise 4: Spaced callback (Days 16 and 7).** (a) Calculate the error-related cost per invoice under designs A and D. (b) You're building the case for D. Put its key numbers in an evidence ledger, and name the weakest link.

<details>
<summary>Hint</summary>

(a) Divide by 10,000. (b) Which figure depends on people staying alert?
</details>

<details>
<summary>Worked solution</summary>

(a) A: £12,000 ÷ 10,000 = **£1.20** an invoice. D: £2,065 ÷ 10,000 ≈ **21p**.

(b)

| Link | Likely | Source needed | Strength |
| --- | --- | --- | --- |
| Error rate | 3% | Expert-checked sample | Good, if recent |
| Errors inside the marked 10% | 70% | Test on past invoices | Good; check it monthly |
| **Reviewers catch** | **90%** | Planted errors | **Weak until tested over time** |
| Cost if found late | £40 | Finance records | Good |
| Cost if found weekly | £15 | Estimate | Weak |

The weakest is the 90%. It may be true in week one and 60% in month six, as boredom sets in. At 60%, 174 errors slip through and D costs about £3,010: still far better than A. So the case survives its weakest link, and that's the sentence to put in your proposal.
</details>

**Transfer — apply it (all levels):**

> Pick an AI output that people rely on. Write: *"When it's wrong, ______ would notice by ______, after about ______ (time). Fixing it takes ______. If nobody noticed, ______ would happen."* If the first blank is "probably someone", you have design A.

## Connect it back

Day 20 set the limit on how often you may be wrong. Today decided what each wrong answer costs, and gave you a lever that's often cheaper than a better model. You now have something valuable, tested and recoverable. The next question is one that most technical leaders are happy to leave to others: what would somebody give up to have it?

**The question you can now answer:** why might adding a human check to every output make a product less safe?

## Suggested readings for today

**Required if you have 15 extra minutes:** Berkeley J. Dietvorst, Joseph P. Simmons and Cade Massey, ["Algorithm Aversion"](https://doi.org/10.1037/xge0000033), *Journal of Experimental Psychology: General* 144(1), 2015. *Read the introduction and general discussion to see how quickly confidence disappears after one visible error.*

**If you want the deep version:**

- The same authors, ["Overcoming Algorithm Aversion"](https://doi.org/10.1287/mnsc.2016.2643), *Management Science* 64(3), 2018. *The more hopeful sequel, on letting people modify the output.*
- Google PAIR, *People + AI Guidebook*, ["Errors + Graceful Failure"](https://pair.withgoogle.com/chapter/errors-failing/). *Practical design patterns, with a worksheet you can run with a product team.*

---

## Navigation

← **Previous:** [Day 20 — Evals as Business Assurance](./day-20-evals-as-business-assurance.md)  
→ **Next:** [Day 22 — What Would They Give Up?](./day-22-what-would-they-give-up.md)
