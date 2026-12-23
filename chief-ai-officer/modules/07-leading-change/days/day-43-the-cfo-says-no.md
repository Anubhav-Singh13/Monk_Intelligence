# Day 43 — The CFO Says No

> **Today's one idea:** An objection usually points to an unresolved risk or trade-off.
> **Reading time:** ~70 min, plus a 20-minute rehearsal with someone · **Prereqs:** Day 12, Day 30
> **Primary source for today:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), the part on return on investment
> **Before you start:** Without looking, name four parts of the context page that you'd give to a manager, and the first question to ask when they bring you a problem.

## The hook (2–4 min)

You go to the doctor. "It hurts when I do this," you say, and lift your arm.

A bad doctor says, "It shouldn't."

He can prove it, too. He's got the X-ray. He explains your shoulder to you, with diagrams, for ten minutes. Everything he says is correct. It still hurts, and you'll never go back.

A good doctor says, "Show me where." She presses. "Here? Or here?" She isn't agreeing with you, or arguing with you. **She's using the pain to find the problem.**

When a CFO says "I'm not comfortable with this", most of us reach for the X-ray.

## Building the intuition (15 min)

Harbour's memo from Day 30 has reached the leadership team. You're asking for £300,000 now, and perhaps £300,000 in June. Helen, the CFO, puts it down.

"No. I don't believe 30%."

**Version one.** "It's a conservative estimate. The market's moving very fast. If you look at the trend on page 7…" You're explaining her shoulder to her. Helen has heard the word "conservative" from everybody who's ever stood there. Twenty minutes later, the answer's still no. Now it's also *public*, and she'd have to back down in order to change it.

**Version two.**

"Which part of it?"

"All of it. Nobody has signed anything. And I don't think they'll pay £25. I'd say £20 at best."

"So it's adoption and price. Is that all, or is there something else?"

A pause. "I've got a covenant with the bank. I can't have £600,000 leaving in one half-year."

*There it is.* It was never in the memo, and no page 7 would have reached it. There were three objections, and only one had been spoken.

"Let's take your numbers. If only 15% adopt, and at £20, what happens?" You've already done this sum:

| | £25 | £20 |
| --- | --- | --- |
| **30% adopt** | £558,000 a year | £258,000 |
| **15% adopt** | £144,000 | **−£6,000** |

"On your worst case for both, we roughly break even each year, and don't recover what we spent. That's bad. But we wouldn't find that out after £600,000. We'd know by 12 June, after £300,000 at most. If I could show you by then that seven of ten had signed at £25, would adoption and price still worry you?"

"No. That'd do it."

"And the bank: when does the half-year end?"

"30 June."

"Then the second payment can wait until July. It costs us three weeks."

Another pause. "Could the first part be smaller?"

She's no longer saying no. She's *designing it with you*. And look at what changed her mind: not one new argument for the project. You found out what was in the way.

## The formal picture (25 min)

### Six kinds of no

The same word covers different problems, and each needs its own response:

| Kind of no | What you hear | What's really unresolved | What helps | What makes it worse |
| --- | --- | --- | --- | --- |
| **Evidence** | "I don't believe that number." | An assumption | A cheap test; their number in your model | Repeating it |
| **Risk** | "What if it goes wrong?" | The worst case | A limit, a stop date, a fallback | "It won't" |
| **Money** | "There's no budget." | Timing, or another use | Stages; moving money from something | A bigger benefit |
| **Priority** | "Not now." | What it competes with | "What would this have to beat?" | Urgency |
| **Trust** | "We've been here before." | You, or someone like you | A small promise, kept | Enthusiasm |
| **Loss** | Vague; long questions about detail | Somebody loses status, people or control | A private conversation | Winning in public |

The first two you can work on in the room. The last two hardly ever get spoken there. If a clever person's objections keep changing each time you answer one, you haven't found the real one yet, and it's probably *trust* or *loss*.

### Five moves

```mermaid
flowchart LR
    A["1. Pause<br/>don't defend"] --> B["2. Find it<br/>Which part?<br/>Anything else?"]
    B --> C["3. Say it back<br/>better than they did"]
    C --> D["4. Test it<br/>with their numbers"]
    D --> E["5. Ask for<br/>the condition"]
    E --> F["Yes, no, or<br/>yes if…"]
    classDef b fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef g fill:#dcfce7,stroke:#166534,color:#14532d
    class A,B,C,D,E b
    class F g
```

1. **Pause.** Breathe. Write down their exact words. It gives you four seconds, and shows that they matter.
2. **Find it.** "Which part worries you most?" And then the most valuable question in the building: *"Is there anything else?"*
3. **Say it back,** more clearly than they said it. "So even if it works, you'd be explaining to the bank why cash fell. Is that right?" People don't listen until they've been heard.
4. **Test it with their numbers.** Don't defend 30%. Put 15% in and look together. If the case survives, *they've* shown it. If it doesn't, they were right, and you've been saved from something.
5. **Ask for the condition.** *"What would you need to see in order to say yes?"* This turns a no into a specification. If the honest answer is "Nothing", you've learned that too, cheaply.

### Be ready with the sums

You can only do move 4 if you know your model by heart. Before any big meeting, work out:

```math
\text{result} = C \times \big(400 \times (p - 1.20) - 4000\big) - 270{,}000
```

Here $C$ is the number of customers and $p$ the price of a certificate; the other numbers come from Day 30.

```python
def result(share: float, price: float) -> float:
    per_customer = 400 * (price - 1.20) - 4_000
    return 500 * share * per_customer - 270_000


for price in (25, 20):
    print(price, [f"{result(share, price):,.0f}" for share in (0.30, 0.15)])

for price in (25, 20, 15):
    needed = 270_000 / (400 * (price - 1.20) - 4_000)
    print(f"At {price}: {needed:.0f} customers ({needed / 500:.0%}) cover running costs")
```

The answers fit on a card: *at £25, we need 49 customers; at £20, 77; at £15, 178.* When Helen says "What if it's £15?", you say, "Then we need 36% of all customers, and I wouldn't do it." **A leader who can say where their own idea fails is believed about where it works.**

### What to trade, and what not to

| You can offer | Example | Be careful |
| --- | --- | --- |
| **Less at a time** | £120,000 for four customers | Four may prove nothing (Day 9) |
| **Smaller scope** | One industry | Keep the *complete* process (Day 26) |
| **Later** | Second payment in July | What does the delay cost? (Day 10) |
| **More control for them** | Helen approves the June report's format | Not a weekly approval |
| **An earlier exit** | A check at week 6 | Only if week 6 can show something |

**Never trade the test's ability to give an answer.** If you agree to half the money with the same goal, you've accepted a project that's designed to fail, and your name's on it. Say: "With £120,000 I can find out whether auditors will accept it. I can't find out whether customers will pay. Which would you like to know first?"

And don't trade the truth. If you raise adoption to 40% because she looked doubtful at 30%, you'll live with that number for two years.

### After the meeting

- **If it's yes:** write down what was agreed, that same day, with the stop condition in it.
- **If it's "yes, if":** repeat the condition, the date and who judges it. *"If seven of ten have signed by 12 June, the second payment is approved. Have I got that right?"*
- **If it's no:** thank them, and mean it. Ask, "What would have to change?" Put it on Day 29's list of things to look at again. Then stop. Tell your team honestly: "They said no. Here's why, and I think it was a fair decision."

How you take a no decides whether you'll be listened to next time. Every CFO remembers those who came back with the same paper, slightly angrier.

## Where it breaks / what it is not (5 min)

**"A good case wins by itself."** Good cases lose every week, to objections that no one uncovered.

**"The CFO's against innovation."** She's paid to be the person who asks. If nobody does, you get Day 4's menu with 200 dishes. In a strange way she's your colleague on the other side of the scales.

**"Handle the objection."** You're not handling it. Sometimes it's *right*. If you can't imagine changing your mind, you aren't listening. You're waiting.

**"Get the CEO to overrule her."** It works once. After that, you have a CFO who's been humiliated and is in charge of your budget.

**"Everything can be solved with questions."** Sometimes there simply isn't any money. Accept it quickly. "Then what's the cheapest thing I could do this quarter that would make next quarter's decision easier?"

## At the executive table (10 min)

Cover the right-hand column. Answer each aloud, then compare.

| They say | A weak answer | A stronger answer |
| --- | --- | --- |
| **"Your last project overran by 40%."** | "That was different." | "It did, by £80,000. I found out in week 9 and told you in week 14. This time there's a check at week 6, and you'll see the figures the same day I do." |
| **"Can you guarantee it?"** | "I'm very confident." | "No. I can guarantee the most that we'd lose, £300,000, and the date when we'd know." |
| **"Why can't the vendor just do this?"** | "They don't understand our business." | "They could do about two-thirds, and we're using them for that. What's left is the standard, and that's the part customers pay for." |
| **"Everyone says AI's a bubble."** | "This time it's real." | "It may be. That's why there's nothing here that depends on prices rising. If the partner closed, we'd need about 10 weeks to move. The need for proof was there before AI." |
| **"Do it with half."** | "We'll make it work." | "With half I can answer one of the two questions. Shall we pick which?" |
| **"Come back next quarter."** | "Okay." | "I can. It costs us about £140,000 in delay, if we're right. What will you know then that you don't know now? If it's something I could find out in two weeks, I'd rather do that." |

(Delay: a quarter of the £558,000 expected each year. It assumes the memo is right, and says so.)

**Three harder trade-offs**

1. **Raise the weakness yourself, or wait to be asked?** Raise it. You choose the words, and she stops searching. The exception is a detail that doesn't matter: listing eleven small risks hides the two large ones.
2. **When you disagree about values.** Helen says, "Ten languages costs £40,000. Leave it out for now." This isn't about evidence. Say clearly what you'd be choosing: "We can. It means that we know competent people will be failed because of their English. I'm not willing to launch that. I'd rather launch in three months." Have very few such lines, and know them before you enter the room.
3. **When to stop.** You've asked three times, with better evidence each time. At some point, persistence becomes a cost to everybody. Decide beforehand what your last attempt is. A clean no can be useful, if you listen to it: about the project, or about the company, or about whether this is where you'll be able to do the job.

**Meet before you meet.** Everything on this page works better on Tuesday, privately, with coffee, than on Thursday in front of six people. In private, people can say "I don't understand this bit". In public, it comes out as "I'm not convinced".

## Try it yourself (25 min, with a partner if you can)

**Exercise 1: Retrieval.** Close the page. Name the five moves in order, and as many of the six kinds of no as you can. What did Helen say only when asked, "Is there anything else?"

<details>
<summary>Hint</summary>

The good doctor. And something about a bank.
</details>

<details>
<summary>Worked solution</summary>

Pause, find it, say it back, test it with their numbers, ask for the condition. Kinds: evidence, risk, money, priority, trust, loss. She had an agreement with the bank, so the timing of the cash mattered more than the project's merits. If your first instinct was a better argument for 30%, you were treating a money objection as an evidence objection. It's the most common mistake that technical leaders make.
</details>

**Exercise 2: Direct application.** Take your memo from Day 30 or Day 31. Write down the five hardest things your *real* CFO (or whoever holds the money) might say. For each: which kind of no is it, what's underneath, your first question, and your answer in two sentences. Then ask a colleague to play the part for ten minutes, with one instruction: *"Don't be nice. And keep one worry to yourself unless I ask the right question."*

<details>
<summary>Hint</summary>

If all five are about evidence, you've listed the ones you'd *like* to be asked.
</details>

<details>
<summary>Worked solution</summary>

An example of one row, for a memo about AI scheduling in an invented chain of gyms:

- **They'd say:** "Managers already have a scheduling tool."
- **Kind:** trust, dressed as priority. She approved that tool, two years ago, and it was never used.
- **First question:** "What happened with that one, from where you sat?"
- **Answer:** "It was bought for head office, and the managers weren't asked. This starts with four managers who asked for it, and stops in week 8 if they aren't using it every week."

After the role-play, ask your partner three things: *Did I find the hidden worry? When did I start defending? Would you have said yes?* The second answer is the valuable one. Most people start defending within the first 30 seconds, and don't notice.

If you don't have a partner, record yourself answering the five aloud. Count how often you begin with "Yes, but".
</details>

**Exercise 3: Stretch.** Helen agrees to £300,000. Then the Head of Content, Marcus, who's said nothing for an hour, starts asking detailed questions about data formats. Each time you answer, he finds another. Which kind of no is it? What do you do in the room, and what do you do afterwards?

<details>
<summary>Hint</summary>

Reread the memo. Whose six authors are moving, and whose budget pays for it?
</details>

<details>
<summary>Worked solution</summary>

It's **loss**. The plan takes £600,000 from his budget, freezes his library and moves six of his people. Data formats are the only ground on which he feels able to fight.

**In the room:** don't expose him ("Is this really about your budget?"), and don't try to win on formats. *"Those are good questions, and I don't want to rush them. Can you and I take an hour tomorrow, and bring back what we agree?"* You've protected his dignity, and the decision as well.

**Afterwards,** alone: *"This plan takes a lot from your area. If I were you, I'd be worried about what's left. What worries you most?"* Then listen for a long time. There may be a real answer in it. Who's going to define what "competent" means in 40 subjects? His authors know that better than anyone. **He could own the standard,** which is the very part that sets Harbour apart (Day 28).

And admit the mistake: he should have heard this from you *before* the meeting. Day 30 said so. If you'd spent 15 minutes with him on Tuesday, he might have presented that part himself.
</details>

**Exercise 4: Spaced callback (Days 38, 29 and 40).** (a) Helen: "Last month your assistant gave customers wrong information. Now you want more money?" Answer in three sentences, using Day 38. (b) Turn her condition ("seven of ten signed") into the full wording of a bet card. (c) By Day 40's table, whose decision is the £300,000? What follows if *you* had been the decider up to £50,000?

<details>
<summary>Hint</summary>

(a) What happened, how long, what changed. (b) Continue, stop, in between, nobody decides. (c) Which stage?
</details>

<details>
<summary>Worked solution</summary>

(a) *"Yes: it was wrong for an afternoon, and it cost us about £5,000. The duty manager switched it off within half an hour of the first report, everybody affected was put right, and policy changes are now tested first. I'd ask you to judge us on how it was handled, because something will go wrong here as well, and you've just seen what we do."*

(About £4,200 from before 4pm, plus up to £750.)

(b) **Continue** (release £300,000 in July) if at least 7 of 10 have signed for a year at £25 by 12 June, *and* one auditor has accepted in writing. **Stop** if 3 or fewer have signed, or no auditor has accepted. **In between:** four more weeks, once, with no extra money. **If nobody decides** by 10 July, it stops. *Judge:* Helen, on figures from the billing system.

(c) It's stage 2 money, so the leadership team decides and the CFO must agree. That's why her no matters. If you'd held £50,000 for first stages, you could have bought the answer to "Will anyone sign?" *before* this meeting, and walked in with three signatures. Small decision rights make large decisions easier. Tomorrow you'll ask for some.
</details>

**Transfer — apply it (all levels):**

> *"The last time someone important said no to me, they said ______. I answered with ______. I now think it was a ______ objection, and what I never asked was ______."*

## Connect it back

You've met the hardest person in the building, and found that she was pointing at something real. You can now argue for a *project* and be believed. One request remains, and most people never make it clearly. They hint at it in reviews, and hope somebody notices. Tomorrow you'll use everything from this page, and ask for something for yourself.

**The question you can now answer:** when somebody says "I'm not convinced", what are the first two things you say?

## Suggested readings for today

**Required if you have 15 extra minutes:** Berman & Knight, *Financial Intelligence* (revised ed., 2013), the part on **return on investment**. *You read it on Day 10 to learn the method. Read it now as Helen would: where do the authors say that such figures go wrong?*

**If you want the deep version:** your own [Day 12](../../02-economics/days/day-12-which-assumption-can-sink-you.md) workbook. *Rebuild the break-even for your present proposal, and write on a card the point at which you yourself would say no. No book can give you that.*

---

## Navigation

← **Previous:** [Day 42 — Leading Leaders](./day-42-leading-leaders.md)  
→ **Next:** [Day 44 — Asking for the Mandate](./day-44-asking-for-the-mandate.md)
