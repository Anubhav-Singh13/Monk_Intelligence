# Day 26 — Swapping the Motor or Redesigning the Factory

> **Today's one idea:** Larger gains often need the surrounding system to change.
> **Reading time:** ~60 min · **Prereqs:** Day 3, Day 25
> **Primary source for today:** Agrawal, Gans & Goldfarb, *Power and Prediction* (2022), Chapters 1 and 2
> **Before you start:** Without looking, name the three parts of a strategy's kernel, and give Harbour Learning's diagnosis in one sentence.

## The hook (2–4 min)

A factory around 1890. One huge steam engine turns a long iron shaft along the ceiling, and leather belts run from the shaft down to every machine. Machines that need the most power stand nearest the engine. The building is tall and narrow, because long shafts waste power. Everything is arranged to please the shaft.

Then electricity arrives. Owners take out the steam engine, put in one big electric motor, and connect it to the same shaft. The bill falls a little. Many shrug: was that all?

The large gains came decades later, when each machine got its **own** motor. The shaft could go. So could the tall building. Machines could now stand in the order that the *work* flowed. The new factories were low, light and laid out around the product.

The motor hadn't been the breakthrough. The breakthrough was noticing that **the building had been designed for a constraint that no longer existed.**

## Building the intuition (15 min)

Harbour Learning is about to put an AI assessment into its business. Here's how a new kitchen worker gets a food-safety certificate today:

| Step | Days | Why it works this way |
| --- | --- | --- |
| Wait for the monthly intake | 14 | Assessors travel, so people are grouped |
| Take the 4-hour course, around shifts | 7 | Everyone takes all of it |
| Wait for an assessment slot | 5 | Few assessors |
| Assessment: 40 minutes | same day | |
| Wait for the certificate | 3 | Printed in weekly batches |
| **Total** | **29** | |

Until then, someone has to supervise the worker, at about £20 a day. That's £580, on top of £85 for the course hours, the assessor and the paperwork. **About £665 for each new worker.** (All these figures are invented.)

**Swap the motor.** The AI replaces the assessor. The slot wait disappears, and the assessment costs £3 and not £20. Total: 24 days, about **£548**. That's 18% better, and it'd make a respectable slide.

**Redesign the factory.** Now ask what each step was *for*. The monthly intake existed because assessors travel. The course came before the test because tests were expensive, so you only wanted people to take one when they were ready. Both reasons have just gone. So turn it round:

1. On day 1, the worker takes the AI assessment **first**.
2. Four in ten already know enough. They're certified that day.
3. The rest study only what they missed, about 1½ hours, and try again by day 4.
4. The certificate is issued at once.

| | Days | Process cost | Supervision | **Total** |
| --- | --- | --- | --- | --- |
| Today | 29 | £85 | £580 | **£665** |
| Swap the assessor | 24 | £68 | £480 | **£548** |
| **Test first** | about 3 | £35 | £56 | **£91** |

It's the same AI in both cases, with the same accuracy and the same £3. One version saves 18%, and the other 86%.

And now the uncomfortable part. Harbour sells **courses**. In the redesign, four in ten workers never take one. The best use of its AI attacks its own price list. That's why a competitor may do this before Harbour does, and why the decision belongs with the leadership team and not with the project team.

## The formal picture (20 min)

*Power and Prediction* distinguishes three ways to use a new technology:

| Kind | What changes | Factory | Harbour |
| --- | --- | --- | --- |
| **Point solution** | One existing decision is made better; nothing else moves | A new motor on the old shaft | AI marks the same assessment |
| **Application solution** | A new decision becomes possible, still on its own | An electric hand drill | Practise with an AI customer at any time |
| **System solution** | Decisions that *depend on each other* change together | A factory laid out around the work | Test first, targeted study, pay per certificate |

The authors' point is that the big returns tend to come from the third, and that it's also the slowest and the most political, because it changes who decides what.

### Why the first kind disappoints

You know this from computing. If a step takes a share $s$ of the total, then making it infinitely fast saves at most $s$:

```math
\text{greatest possible saving} = s
```

At Harbour, the assessment itself took 40 minutes out of 29 days. Even with the wait for a slot, that's 5 days of 29, so no AI assessor, however brilliant, could save more than about 17% of the time. **The rest was in the arrangement.** Whenever somebody shows you a tenfold improvement in a task, ask what share of the whole that task was.

### Rules that hold the old system together

Every organisation has rules that made sense when finding things out was slow or expensive. Agrawal and his co-authors describe rules as a kind of glue: people build other things on top of them. They're also the best places to look for a redesign:

| Rule you hear | The hidden constraint | If prediction or checking is cheap… |
| --- | --- | --- |
| "Everyone does the full course" | Can't tell who needs it | Test first |
| "Arrive two hours early" | Can't predict queues | Personal arrival times |
| "Inspect every site once a year" | Don't know which are risky | Visit the risky ones monthly |
| "Managers approve anything over £500" | Can't spot the odd ones | Approve the normal, check the strange |

A useful question for any process is: **"What did we once not know, that made us do it this way?"**

### When to swap, and when to redesign

Swapping isn't stupid. It's quick, cheap and teaches you whether the AI works. Choose by looking at four things:

| | Swap is enough | Redesign |
| --- | --- | --- |
| Share of the total in this step | Large | Small |
| Waiting between steps | Little | Most of the time |
| Rules built on the old constraint | Few | Many |
| Who loses if it works | Nobody | People with influence |

The last row doesn't argue against redesign. It tells you how much of the work is going to be persuasion.

### Start with one new building

Nobody rebuilds a working factory while it's running. The practical route has three steps:

```mermaid
flowchart LR
    A["1. Swap<br/>Prove the AI works<br/>inside today's process"] --> B["2. One new building<br/>Full redesign for a<br/>small, separate group"]
    B --> C["3. Move across<br/>Close the old way<br/>on a fixed date"]
    B -. "didn't work" .-> A
    classDef s fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef n fill:#dcfce7,stroke:#166534,color:#14532d
    class A s
    class B,C n
```

For Harbour, the "new building" is ten customers who hire a lot of people, on new contracts, with test-first certification and a price per certificate. It's small enough to survive a failure, and *complete* enough to show the real gain. A pilot that keeps the monthly intake would only prove that motors spin.

```python
SUPERVISION = 20  # pounds a day until certified


def per_worker(days: float, process_cost: float) -> float:
    return days * SUPERVISION + process_cost


today = per_worker(29, 85)
swap = per_worker(24, 68)

passed_first = 0.4
days = passed_first * 1 + (1 - passed_first) * 4
one_attempt = 0.5 * 14 + 3  # half an hour of the worker's time, plus the AI
study = 1.5 * 14
process = passed_first * one_attempt + (1 - passed_first) * (2 * one_attempt + study)
redesign = per_worker(days, process + 6)  # 6 = records and sampled human checks

for name, cost in (("today", today), ("swap", swap), ("test first", redesign)):
    print(f"{name:11}{cost:6.0f}  saves {1 - cost / today:.0%}")
```

## Where it breaks / what it is not (5 min)

**"So always redesign."** Most redesigns are expensive, slow and wrong in at least one place. If the AI step is most of the work, or you don't yet know whether the AI is good enough, swap first.

**"Redesign means replacing people."** Sometimes. In the new factories, what changed most was *where* people stood and what they decided. At Harbour, assessors stop travelling and start designing scenarios and checking samples. That's a different job, and not everybody will want it.

**"We'll add AI now and redesign later."** Later seldom comes. Each AI feature fitted to the old process becomes another reason to keep it. If you know you'll redesign, avoid spending much on the swap.

**"The process owner should lead it."** They know it best and have most to lose. You need their knowledge, and someone *above* the process to own the outcome.

**"History proves AI will do the same."** It's an analogy. It tells you where to look, not how it ends. Electricity also took decades, and you'll be asked about next quarter.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "We've launched nine AI features. Why can't I see it in the results?" | "Adoption takes time." | "All nine speed up steps that were a small part of the whole. In certification, the work takes 40 minutes and the process 29 days. I'd like to redesign that one process fully, instead of launching a tenth feature." |
| **CFO:** "Test first means people skip our courses. You're cutting our own revenue." | "We need to disrupt ourselves." | "Yes, on some of it. A certificate at £25 replaces part of a course price that's already down 30%. I'd rather we replaced it than a rival did. Ten customers will show us the net effect before we go further." |
| **COO:** "Can't we just start with the easy part?" | "It's all or nothing." | "We have: the AI marks as well as our assessors. But if we keep the monthly intake, the customer waits 24 days and not 29, and won't notice. The benefit is in the waiting." |
| **Board:** "Who else has done this?" | "Everyone's doing it." | "I don't know of anyone in our market who's gone this far, and I'd treat that as a warning as well as an opportunity. So the first version is ten customers and a decision in June." |

**Three harder trade-offs**

1. **Who pays for the change, and who gains?** In the redesign, the customer's kitchen saves about £570 per worker, and Harbour loses course fees. If the gain lands in someone else's accounts, the redesign won't happen unless the price or the contract shares it. Look for this *inside* companies too, where one department spends and another saves.
2. **Two systems at once.** While old and new run side by side, costs go *up*. Finance will see that before it sees any benefit (Day 39 comes back to it). Agree the date on which the old one closes before you open the new one, or you'll have both for ever.
3. **How much authority do you need?** A system change crosses departments. If you own only the AI, you can recommend and not decide. Ask for a sponsor who controls all the parts, or choose a smaller system that you do control. Taking responsibility for an outcome with no authority over its causes is a common way for AI leaders to fail.

**A question for your next job interview.** "Can this role change a process, or only add to one?" The answer tells you whether you'd be fitting motors or laying out factories.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Tell the factory story in four sentences, and say what the constraint was in Harbour's monthly intake. Then explain why a perfect AI assessor could save only 17% of the time.

<details>
<summary>Hint</summary>

What was the shape of the building for? And how many of the 29 days did assessment touch?
</details>

<details>
<summary>Worked solution</summary>

Factories were laid out around one steam engine and its shaft. Owners swapped in an electric motor and gained little. Later, small motors on each machine made the shaft unnecessary. The big gains came from laying out the building around the work. Harbour's intake was monthly because human assessors travel. Assessment and its wait took about 5 of 29 days, so removing it altogether saves at most 5 ÷ 29 ≈ 17%. If your story ended with "electricity was better", you've told it as an owner in 1890 would.
</details>

**Exercise 2: Direct application.** Choose a real process that you or your company uses AI in, or plans to. Write down each step, how long it takes, how long people *wait* before it, and why it's done in that order. Then: (a) what share of the total does the AI touch? (b) which rule exists because something used to be unknown or expensive? (c) sketch the redesign in four steps, and name who loses.

<details>
<summary>Hint</summary>

Waiting is usually most of it. Follow one real case, and not the official diagram.
</details>

<details>
<summary>Worked solution</summary>

An example, hiring at an invented retailer:

- Advert closes after 3 weeks → a person reads 200 CVs in 2 days → interviews arranged over 2 weeks → panel decides at a fortnightly meeting. Total: about 7 weeks.
- (a) AI reads the CVs, so it touches 2 days of about 49: **4%**.
- (b) "Wait for the closing date, then compare everybody" exists because reading was slow, so it was done in one go.
- (c) Assess each applicant against a fixed standard within a day of applying; offer interview slots at once; let the hiring manager decide the same day; close the advert when the job is filled. **Who loses:** the panel, which gives up its meeting and some control.

(An AI that ranks job applicants also raises fairness and legal questions. Days 33 and 35 cover them. A redesign that ignores them isn't finished.)

If your (a) came out above 50%, a swap may be right. That's a perfectly good result.
</details>

**Exercise 3: Stretch.** A hospital has an AI that predicts, with good accuracy, which patients will be ready to go home tomorrow. After a year, the length of stay hasn't changed. Give two reasons why a correct prediction might change nothing, and describe the system change that would make it valuable.

<details>
<summary>Hint</summary>

What has to happen before somebody can actually leave a hospital, and who controls it?
</details>

<details>
<summary>Worked solution</summary>

Two possible reasons:

- **Nobody can act on it.** Leaving requires medicines, transport and perhaps home care, each arranged by a different team, and each *starting* only when a doctor signs the discharge on the day.
- **Nobody gains from acting.** An empty bed is quickly filled with a new patient who needs more work, so wards have no reason to hurry.

The system change is to let the *prediction* start the work. When a patient is likely to leave tomorrow, the pharmacy prepares medicines tonight and transport is booked, on the understanding that some of this will be wasted when the prediction is wrong. Then use Day 8: what does a wasted medicine pack cost, against a bed for a day? If one is £20 and the other £400, act even at fairly low certainty.

The umbrella from Day 3 is back. A forecast has value only if somebody's able, allowed and willing to pick up the umbrella.
</details>

**Exercise 4: Spaced callback (Days 21 and 12).** (a) In the test-first design, the AI might certify a worker who isn't competent. Use detect and recover to design protection. (b) The redesign saves £574 per worker, and £524 of it is supervision. Which assumption is that most sensitive to, and how would you check it?

<details>
<summary>Hint</summary>

(a) Which certificates are easy to take back? (b) What if supervisors would be there anyway?
</details>

<details>
<summary>Worked solution</summary>

(a) **Detect:** human assessors re-check a sample of passes, with more from doubtful ones; the first week's supervisor confirms three critical behaviours, such as hand-washing and temperature checks. **Recover:** the certificate is provisional for 14 days and can be withdrawn, with a short retraining session. Critical items must all be right. A reversible pass needs less certainty than a permanent one.

(b) **The £20 a day.** If the supervisor is in the kitchen anyway, and nobody goes home earlier, then it's soft money (Day 9). If it fell to £3, today's process would cost 85 + 87 = £172, and the redesign 35 + 8 = £43. That's still 75% cheaper, but the saving drops from £574 to about £129.

Check it at three customers: "When someone is certified, what changes on the rota the next day?" If the answer is "nothing", sell on the hours of study avoided, and on workers being ready for their first shift, and not on supervision.
</details>

**Transfer — apply it (all levels):**

> Finish this: *"We still ______ (rule or step), because we once couldn't ______. AI now makes that ______. If we started again today, we'd ______ instead."* If the last blank describes the same process with an AI in the middle, try once more.

## Connect it back

Day 25 gave Harbour a direction. Today showed that following it means rebuilding part of the company, including the part that brings in the money. That's a large bet, and a board member is bound to say, "But surely we have an advantage. We've got ten years of data!" It's the most comfortable sentence in AI strategy. Tomorrow we'll see if it's true.

**The question you can now answer:** when an AI makes a task ten times faster and the customer notices nothing, where has the time gone?

## Suggested readings for today

**Required if you have 15 extra minutes:** Agrawal, Gans & Goldfarb, *Power and Prediction* (2022), Chapter 1, "A Parable of Three Entrepreneurs". *The electricity story, and the source of point, application and system solutions.*

**If you want the deep version:**

- The same book, Chapter 6, "Rules Are Glue", and Chapter 17, "The Blank Slate". *The first explains why systems resist change; the second, how to imagine one from scratch.*
- Paul A. David, "The Dynamo and the Computer: An Historical Perspective on the Modern Productivity Paradox", *American Economic Review* 80(2), 1990. *A short, classic paper by an economic historian on why electricity took so long to pay off.*

---

## Navigation

← **Previous:** [Day 25 — Diagnosis Before Ambition](./day-25-diagnosis-before-ambition.md)  
→ **Next:** [Day 27 — Is Your Data Really a Moat?](./day-27-is-your-data-a-moat.md)
