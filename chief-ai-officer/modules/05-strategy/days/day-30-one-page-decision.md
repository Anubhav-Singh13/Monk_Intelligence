# Day 30 — The One-Page Decision

> **Today's one idea:** A decision memo makes the choice, evidence, risk and request clear.
> **Reading time:** ~65 min · **Prereqs:** Day 5, Day 16, Day 29
> **Primary source for today:** Bryar & Carr, *Working Backwards* (2021), Chapter 4, "Communicating: Narratives and the Six-Pager"
> **Before you start:** Without looking, explain what a turnaround time is, and why a review that never stops anything is worth nothing.

## The hook (2–4 min)

A surgeon stops you in the corridor. "Your father's condition is complex. There are many factors, and we've made excellent progress on imaging. Here are 40 slides. Any questions?"

You want to shake them. *What do you want to do? What happens if we don't? What could go wrong? What do you need from me?*

A good surgeon says: "I recommend operating tomorrow. Without it, he'll probably lose the use of the leg within months. The main risk is infection, about 1 in 50, and here's how we watch for it. The alternative is medication, which I think is worse, because it only delays things. I need your signature by six o'clock."

It's shorter, and it's *more* honest. You could disagree with it. You can't disagree with 40 slides.

Executives stand in that corridor all day long.

## Building the intuition (15 min)

Here's Harbour's first draft. It's from an able team that has done everything right for five days:

> *"Over the past quarter, the AI team has made strong progress. We interviewed 14 customers and analysed 12 million records. Our AI assessor achieves 97.4% accuracy using a hybrid architecture. We've evaluated build, buy and partner options across nine criteria. We believe there's a significant opportunity in AI-enabled competence assurance, and we're excited to share next steps. We'd welcome the leadership team's thoughts."*

What decision is being asked for? None. The probable answer is "Great work, keep going", and in three months they'll write it again. It's Day 5's weather report in a better suit.

Rebuild it by answering the questions in the order in which an executive would ask them:

1. **What do you want?** £300,000 now, and permission to stop making new courses.
2. **Why now?** The thing we sell is losing its price.
3. **What do we get?** About £560,000 a year. It could be £140,000 or £970,000.
4. **What else could we do?** Carry on, or build it all ourselves. Here's why not.
5. **What if you're wrong?** Two ways we could be, and how we'd know by June.
6. **What do you need from me, and by when?** A yes or no on Thursday.

Notice what vanished: the architecture, the nine criteria, the progress. They aren't secret. They're in the appendix, waiting for someone to ask. **The memo is for deciding. The appendix is for checking.**

## The formal picture (25 min)

Here's the finished page. Read it as the CEO would, once and quickly.

---

> ### Decision: stop adding courses, and fund proof of competence
>
> **To:** Leadership team · **From:** Head of AI Product · **For decision:** Thursday 12 March
>
> **We ask you to approve** £300,000 from this year's course budget, to launch AI-assessed food-safety certificates with 10 customers by May, and to stop producing new courses. A further £300,000 would depend on the results on 12 June.
>
> **Why now.** Course prices have fallen 30% in two years, because AI makes content cheap. We've kept revenue flat only by selling more for less. In 14 interviews, no customer asked for more courses. They asked for proof that staff are competent, because inspectors ask them for it.
>
> **What we expect.** At 30% adoption (150 customers), **£558,000 a year** after running costs and lost course sales. At 15% it's £144,000, and at 45% £972,000. We cover running costs at 49 customers. We'd earn back the full £600,000 within two years of steady operation at 103.
>
> | Option | For | Against |
> | --- | --- | --- |
> | Carry on with courses | No disruption | Prices keep falling; no answer for inspectors |
> | Build everything ourselves | Full control | About 10 months later |
> | **Certificates, with a partner's engine (recommended)** | In the market by May; we own the standard | Depends on a supplier; replaces some course sales |
>
> **What could make us wrong.** (1) *Customers won't pay per certificate.* This is our weakest assumption: nobody has signed yet. (2) *Auditors won't accept AI assessment.* One has agreed in principle; none in writing.
>
> **We'll stop if,** by 12 June, 3 or fewer of the 10 have signed for a year, or no auditor has accepted in writing. We'd then have spent at most £300,000, and the assessors would return to their present work.
>
> **What this costs people.** Six course authors would move to designing assessments. We've spoken to all six. Two are unsure.
>
> **We need from you on Thursday:** a yes or no on the £300,000, and the CEO's call to the second auditor.

---

That's about 300 words, and it contains five days of work.

### What each part is doing

| Part | Its job | Common failure |
| --- | --- | --- |
| **Title** | States the decision | "AI Strategy Update Q1" |
| **Request** | Amount, permission, date | Buried on the last page, or missing |
| **Why now** | The diagnosis, in facts | The history of the project |
| **What we expect** | A likely value, a range, a break-even | One precise, unsupported number |
| **Options** | Shows that you looked, including at doing nothing | Two silly ones beside your favourite |
| **What could make us wrong** | The weakest assumption, named by you | "Risks: resource constraints" |
| **We'll stop if** | The turnaround time | Absent |
| **What this costs people** | The thing everyone will ask in the corridor | Discovered later |
| **We need from you** | One action each | "Your thoughts" |

### Where the numbers come from

Each figure in the memo must be traceable in under a minute. Here's the working that sits in the appendix:

| Link | Value | How we know |
| --- | --- | --- |
| Customers | 500 | Billing records |
| Adoption | 30% (15–45%) | **Assumption, to be tested** |
| Workers certified a year | 400 per customer | HR data from 12 customers |
| Price | £25 a certificate | **Assumption, from 6 price conversations** |
| Engine cost | £1.20 each, £90,000 a year | Partner's quote |
| Review, support and upkeep | £180,000 a year | Estimate, checked by finance |
| Course sales lost | £4,000 a year per adopting customer | **Estimate** |

```math
\text{yearly result} = C \times (400 \times (25 - 1.20) - 4000) - 270{,}000
```

Here $C$ is the number of customers who adopt. Each one brings £5,520, and the £270,000 is the two yearly costs together.

```python
PER_CUSTOMER = 400 * (25 - 1.20) - 4_000
FIXED = 90_000 + 180_000


def yearly(share: float, customers: int = 500) -> float:
    return customers * share * PER_CUSTOMER - FIXED


for share in (0.15, 0.30, 0.45):
    print(f"{share:.0%} adopt: {yearly(share):,.0f}")
print(f"Cover running costs at {FIXED / PER_CUSTOMER:.0f} customers")
print(f"Repay 600,000 in two years at {(300_000 + FIXED) / PER_CUSTOMER:.0f}")
```

Note that the lost course sales are *in* the sum. If the CFO had found them, the memo would have been finished, and its author with it.

### Writing it

1. **Begin with the request.** If you can't write it in two sentences, you aren't ready, and no amount of context will help.
2. **Write sentences, not bullets.** Bullets let you place two ideas side by side without saying how they're connected. A sentence makes you choose "because", "so" or "although". This is the main argument in today's reading, which describes how Amazon's leaders replaced slides with written narratives, read in silence at the start of the meeting.
3. **Cut every sentence that wouldn't change the decision.**
4. **Read it aloud** to somebody outside the project. Wherever they frown, rewrite.
5. **Show it to your toughest critic before the meeting.** Fix what they find, or put it in the memo as a risk.

### The meeting before the meeting

A decision of this size shouldn't surprise anyone. In the week before, spend 15 minutes with each person who'll be there. Ask one question: *"What would stop you from supporting this?"*

- The **CFO** may want the money released in two halves. (That's how the memo got its second paragraph.)
- The **Head of Content** needs to hear about the six authors from you, and first.
- The **Sales Director** may ask what to tell customers next Monday.

This isn't politics in the bad sense. It's Day 13's interview, held with your colleagues. If you learn something that changes the recommendation, change it. If you go round collecting promises while hiding objections, it becomes the bad kind, and people will notice.

## Where it breaks / what it is not (5 min)

**"One page can't do justice to the complexity."** It isn't supposed to. It's supposed to show that you've understood the complexity well enough to say what matters. The rest is in the appendix.

**"Admitting risks will kill it."** They'll find them anyway. A risk you name shows judgement. The same risk named by the CFO shows an oversight.

**"I should present options and let them choose."** Offer options *and* a recommendation. Without one, you're a librarian. They're paying for your judgement.

**"Get AI to write it."** Use it to challenge a draft: "What would a sceptical CFO ask?" But if a machine writes the first version, you'll skip the thinking that the writing was for. And it'll sound like everybody else's.

**"They said yes, so we're done."** Send a two-line note the same day: what was decided, by whom, what happens next, and when you'll report. Decisions that aren't written down change shape within a week.

## At the executive table (10 min)

You've sent the memo. It's Thursday.

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CFO:** "What's the weakest number here?" | "They're all solid." | "Adoption. We've assumed 30% with no signed customers. We need about 10% to cover running costs. That's what the first £300,000 finds out." |
| **CEO:** "Why not wait six months and see where AI goes?" | "We'd fall behind." | "Waiting keeps the content team making things that lose value, at £900,000 a year. And the auditors are talking to others. If you'd like to wait on one part, I'd wait on the second £300,000, which we've already built in." |
| **Head of Content:** "You're ending what this company is known for." | "It's just business." | "I'm asking to stop *adding* to it. We'll still sell and maintain what we have. The people who know what good looks like are the ones who'll design the standard. I'd like you to lead that." |
| **Board member:** "Can we do both? New courses *and* certificates?" | "We could look at that." | "Not with this budget. If we keep making courses, the certificates start next year. I'd rather you chose courses than chose both, because both would mean neither." |

**Three harder judgements**

1. **They say "Interesting, let's discuss it again next month."** This is the commonest result, and it isn't neutral. Ask, politely: "What would you need to see to decide next month?" If there's a clear answer, go and get it. If there isn't, ask who's uncomfortable, and with what. You may be looking at an unspoken "no", which is worth hearing.
2. **They say yes to something smaller.** "Have £100,000 and keep the courses going." It feels like progress. Before you accept, check whether the smaller version can still *answer the question*. A bridge that's built halfway is worth less than none. Say: "With £100,000 I can test the auditors but not the price. Is that the question you'd like answered?"
3. **You disagree with the decision.** You argued well, and they chose otherwise. Say so once, clearly, and have it noted. Then carry it out as if it were your own, unless it crosses an ethical or legal line. Leaders who sulk don't get asked for their recommendation twice.

**What this page is.** On Day 5, you rewrote an update as a recommendation. This is that idea, fully grown. The ability to hand a leadership team one page that they can decide on, and that you'd still stand behind in a year, is the thing you set out to learn. Tomorrow you'll drill it. After that it only needs using.

## Try it yourself (20 min)

**Exercise 1: Retrieval.** Close the page. List the six questions an executive asks, in order. Then write from memory one line of Harbour's memo that answers each.

<details>
<summary>Hint</summary>

The surgeon: what, why now, what do we get, what else, what if, what from me.
</details>

<details>
<summary>Worked solution</summary>

1. *What do you want?* £300,000, and to stop making new courses.
2. *Why now?* Course prices are down 30%, and customers want proof.
3. *What do we get?* About £558,000 a year at 30% adoption (£144,000 to £972,000).
4. *What else could we do?* Carry on, or build it all ourselves and arrive 10 months later.
5. *What if you're wrong?* Customers may not pay, or auditors may not accept. We stop on 12 June if so.
6. *What do you need?* A yes or no on Thursday, and a call to the auditor.

If your first line was background, move it. The request always comes first.
</details>

**Exercise 2: Direct application.** Write your own one-page memo for a real decision at work. Use every heading in Harbour's. Keep to 350 words. Then give it to somebody for **60 seconds**, take it back, and ask: "What am I asking for? How much is it worth? What could go wrong?" This is the course's most important exercise so far, so give it a full hour on another day if you can.

<details>
<summary>Hint</summary>

Write the request first and "We'll stop if" second. Everything else has to connect those two.
</details>

<details>
<summary>How to mark it</summary>

One point each:

1. The title is a decision
2. The request has an amount or a permission, and a date
3. "Why now" is made of facts, and would still be true if your project didn't exist
4. The value has a range and a break-even
5. "Do nothing" is treated fairly
6. The weakest assumption is named, and called the weakest
7. There's a stop condition with a date
8. Someone who loses by it is mentioned
9. Your reader could answer all three questions after 60 seconds
10. It has no word that your CFO would have to look up

**8 or more:** send it. **5–7:** fix the lowest items; most people lose 5, 7 and 8. **Below 5:** the problem is probably in the thinking and not in the writing. Return to the evidence ledger from Day 16.
</details>

**Exercise 3: Stretch.** Harbour's CEO reads the memo and says, "I love it. Let's go bigger! Take the full £600,000 now and launch with 50 customers." What's attractive about this, what's dangerous, and what do you say?

<details>
<summary>Hint</summary>

What was the right to stop worth yesterday? And what happens to 40 more customers if an auditor says no?
</details>

<details>
<summary>Worked solution</summary>

**Attractive:** the CEO's energy, faster learning about adoption, less time for rivals. Don't pour cold water on it.

**Dangerous:** it removes the gate. If auditors refuse, you'll have 50 customers holding certificates that inspectors won't accept. That damages the trust that the whole strategy depends on. It's also Plan A from yesterday: the same bet, without the right to stop.

**Say:** "Thank you. Here's how I'd use that energy. The thing that limits us is the auditors, not the money. If you call the second one this week, we could have both in writing by late April. Then we go to 50 in May, and I'd ask for the second half early. If I launch 50 customers before an auditor has agreed and they say no, we'll have broken our promise to all 50."

You've turned "more money" into "sooner evidence", and given the CEO something only they can do. Managing enthusiasm is as much a part of the job as managing doubt, and people are less prepared for it.
</details>

**Exercise 4: Spaced callback (Days 25 and 16).** (a) Which sentences in the memo are the diagnosis, the guiding policy and the actions? (b) The CFO asks you to lower the price in the model from £25 to £20. Work out the new yearly result at 30% adoption, and the number of customers needed to cover running costs. Does the recommendation still hold?

<details>
<summary>Hint</summary>

(b) Each customer now brings 400 × (20 − 1.20) − 4,000.
</details>

<details>
<summary>Worked solution</summary>

(a) **Diagnosis:** "AI makes content cheap… They asked for proof that staff are competent." **Guiding policy:** the title: stop adding courses, and fund proof of competence. **Actions:** move the £300,000, launch with 10 customers, use the partner's engine, win the auditors, move the six authors. They support each other, which is why "Can we do both?" gets a firm answer.

(b) Each customer brings 400 × £18.80 − £4,000 = **£3,520**. At 150 customers: £528,000 − £270,000 = **£258,000** a year. Running costs are covered at **77** customers, or about 15% adoption.

A 20% lower price cuts the result by more than half, because the costs and the lost course sales don't shrink with it. The recommendation still holds at 30% adoption, but at 15% it now makes a small loss. So **price matters as much as adoption**, and the memo should say so. It also explains the bet card: customers signing at £20 count as success only if enough of them do. Add a line: "At £20 we'd need 77 customers rather than 49."
</details>

**Transfer — apply it (all levels):**

> Before your next leadership meeting, finish these two sentences. If you can't, move your item to another day: *"I'm asking you to approve ______ by ______. If we're wrong, we'll know by ______, because ______."*

## Connect it back

In 30 days you've gone from a lemonade stand to a page that a leadership team can act on. Every piece is there: the money, the evidence, the product, the strategy, the exit. Reading Harbour's memo is easy, though, and it was written for you. Tomorrow there's no story and no company to lean on. You'll get messy evidence, a clock, and a CEO who's waiting.

**The question you can now answer:** if your CEO gave you 60 seconds today, what would you ask for?

## Suggested readings for today

**Required if you have 15 extra minutes:** Colin Bryar and Bill Carr, *Working Backwards: Insights, Stories, and Secrets from Inside Amazon* (St. Martin's Press, 2021), Chapter 4, "Communicating: Narratives and the Six-Pager". *Two former Amazon executives explain why written narratives replaced slides, and how to run the meeting. Their format is longer than one page. The discipline is the same.*

**If you want the deep version:** Rumelt, *Good Strategy/Bad Strategy* (2011), Chapter 5, "The Kernel of Good Strategy". *Read it again, now that you've written one. Check your memo against it, line by line.*

---

## Navigation

← **Previous:** [Day 29 — A Portfolio With Exits](./day-29-portfolio-with-exits.md)  
→ **Next:** [Day 31 — Drill II: Evidence to Decision](./day-31-drill-evidence-to-decision.md)
