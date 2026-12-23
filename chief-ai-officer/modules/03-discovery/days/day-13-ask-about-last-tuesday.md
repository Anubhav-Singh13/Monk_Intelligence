# Day 13 — Ask About Last Tuesday

> **Today's one idea:** Past behaviour is better evidence than opinions about the future.
> **Reading time:** ~50 min, plus a 20-minute interview when you can arrange it · **Prereqs:** Day 2
> **Primary source for today:** Torres, *Continuous Discovery Habits* (2021), Chapter 5, "Continuous Interviewing"
> **Before you start:** Without looking, say which assumption held up the contract assistant's case, and what "break-even value" means.

## The hook (2–4 min)

Ask a friend, "How often do you plan to exercise next month?" You'll hear something like "three times a week".

Now ask, "What exercise did you do last week?" There's a pause. "Well, last week was unusual."

It's always unusual. Your friend isn't lying. The first question went to the person they'd like to be, and the second to the person who was there.

Most customer research on AI products interviews the first person. Then the company builds the product, and the second person turns up.

## Building the intuition (10–15 min)

You're considering an AI feature for property managers that sorts tenants' repair requests by urgency. You arrange a call with Priya, who manages 200 flats.

**Version one:**

> **You:** We're building an AI that automatically prioritises repair requests. Would that be useful?
> **Priya:** Oh, definitely. We get so many.
> **You:** How much time would it save, do you think?
> **Priya:** Loads. An hour a day, maybe?
> **You:** Would you pay for something like that?
> **Priya:** I should think so, if the price was right.

You leave delighted. You write, "Strong demand. Saves one hour a day. Willing to pay."

What do you know that you didn't know before? **Only that Priya is polite.** You described your idea, and she was kind about it. The hour is a guess she made up to help you.

**Version two:**

> **You:** Tell me about the last repair request that went wrong.
> **Priya:** *(laughs)* Last Tuesday. A tenant emailed about a damp patch. It sat in the shared inbox for two days, because it said "small mark on ceiling". Then the ceiling came down. £1,400 to fix.
> **You:** What happened after you got the email?
> **Priya:** Nothing, that's the point. My colleague opened it, thought it was minor, and there was no photo.
> **You:** What have you done since?
> **Priya:** I read the inbox myself every evening now. Half an hour, at home. My husband loves it.
> **You:** When did something like that last happen before Tuesday?
> **Priya:** March, I think. A boiler.

Now look at what you have: an event, a cost of £1,400, a cause that isn't the one you assumed, a workaround costing her half an hour every evening, and a rough frequency.

And look at the cause. **The problem wasn't sorting.** The colleague read the message and judged it sensibly on the information given. The information was bad. Your AI would have read "small mark on ceiling" and ranked it low as well.

Version one would have had you building the bridge to nowhere, with Priya cheering you on.

## The formal picture (15–20 min)

Evidence comes in strengths. When someone tells you something, ask which rung it stands on:

| Rung | Evidence | Example |
| --- | --- | --- |
| 5 | **They commit something** | Pays a deposit, gives you data, assigns staff |
| 4 | **You observe it** | Logs, or watching them work |
| 3 | **They already do something about it** | A workaround, a hired temp, a home-made spreadsheet |
| 2 | **A specific past event** | "Last Tuesday, the ceiling came down" |
| 1 | **A general statement** | "We often miss urgent ones" |
| 0 | **An opinion about the future** | "I'd definitely use that" |

Rungs 0 and 1 give you ideas about where to look. Never put them in a business case. Rung 3 is the most underrated: **a workaround is a customer already paying**, in time or money, for a poor solution.

### Turning weak questions into strong ones

| Weak | Why | Strong |
| --- | --- | --- |
| "Would you use X?" | Invites kindness | "How did you handle this the last time?" |
| "How often does it happen?" | People average badly | "When was the last time? And the time before?" |
| "Is this a big problem?" | Suggests the answer | "What happened as a result?" |
| "What features do you want?" | Makes them the designer | "Show me how you do it now." |
| "Would you pay for it?" | Costs nothing to say yes | "What have you spent on this so far?" |

### A 20-minute structure

```mermaid
flowchart LR
    A["Context<br/>2 min<br/>Role, volumes"] --> B["One story<br/>10 min<br/>The last time..."]
    B --> C["Consequences<br/>4 min<br/>Cost, workaround"]
    C --> D["Frequency<br/>2 min<br/>And the time before?"]
    D --> E["Next step<br/>2 min<br/>Who else? Can I see it?"]
    classDef main fill:#dcfce7,stroke:#166534,color:#14532d
    class B main
```

Say almost nothing about your idea. If they ask, say, "I'd love to tell you at the end; I don't want to influence you." Afterwards, and within the hour, write down five things: **who, the story, the cost, the workaround, and one surprise**. If you have no surprise, you may have been talking too much.

### Who are you talking to?

When you sell to businesses, "the customer" is several people, and each has a different last Tuesday:

| Role | What they know | What they can't tell you |
| --- | --- | --- |
| **User** | What really happens, and the workarounds | Whether there's budget |
| **Budget holder** | What they've funded and why | Whether staff follow the process |
| **Blocker** (IT, legal, security) | What stopped the last purchase | Whether the problem matters |

Interview only users and you'll build something loved and never bought. Interview only budget holders and you'll sell something that's never used. You need at least one conversation of each kind before you believe a case.

### How many is enough?

There's no magic number, but there are signs. After five or six conversations with *similar* people, stories start to repeat, and you can describe the problem in their words. If the sixth is as surprising as the first, you're probably talking to several groups at once. Split them.

Interviews tell you **what happens and why**. They're weak at **how many**. Eight people can show you that vague messages cause late repairs; they can't show you that 34% of requests are vague. For that, count: ask for the last 200 requests and read them. Strong cases use both.

## Where it breaks / what it is not (5 min)

**"People can't imagine what AI could do, so asking is pointless."** You're right that they can't design it. You aren't asking them to. They're experts in their problem, and you're the expert in what's possible. Keep to your half.

**"I know this industry; I don't need interviews."** Experience tells you where to look. It also tells you what you expect to see. Write down three predictions before a call and check them after. If you're right every time, you'll have proof. You won't be.

**"The past can't tell you about something completely new."** Partly true. A new ability has no last Tuesday. But the *need* usually does. Nobody had a last time using a smartphone map; they did have a last time getting lost.

**"One dramatic story proves the case."** Priya's ceiling is memorable, which makes it dangerous. One vivid story in a leadership meeting can outweigh a hundred quiet facts. Use stories to explain and counts to decide.

**"This is research, so someone else can do it."** Someone else can help. But if you've heard it only through a summary, you'll fold at the first challenge. "I spoke to eight of them" is a different kind of sentence.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "I met a customer who wants an AI chatbot." | "Great, we'll look into it." | "Who was it, and what happened that made them ask? I'd like to call them this week. If others have the same problem, it could change our priorities." |
| **Sales director:** "Every prospect asks if we have AI." | "We're adding it to the roadmap." | "That's useful. In the deals we lost, did anyone choose a rival *because* of it? Can I join the next two calls?" |
| **CFO:** "Eight interviews isn't statistically significant." | "It's industry best practice." | "Agreed, and I'm not using them for the number. They told us the cause. The number comes from 200 real requests we counted." |
| **Board:** "How do you know customers want this?" | "Our survey says 78% are interested." | "Six of the eight have already built a workaround for it, and three have given us their data to work with." |

**The leadership job.** A Chief AI Officer can't do all the interviews. You can create the conditions in which decisions rest on evidence:

- Ask for the rung. "Is that a rung 1 or a rung 3?" becomes a shared habit surprisingly fast.
- Have every proposal name the last three customers someone spoke to, and when.
- Take one call a week yourself. It keeps you honest, and it signals that this isn't junior work.

**A warning about power.** When you're senior, people tell you what they think you want. Staff praise your pilot and customers praise your vision. The more important you become, the more you need questions about last Tuesday, because they're much harder to answer politely.

## Try it yourself (15 min, plus the interview)

**Exercise 1: Retrieval.** Close the page. Explain what version one of the Priya interview told you. Then name the rungs of evidence from weakest to strongest, as many as you can.

<details>
<summary>Hint</summary>

It starts with an opinion about the future and ends with giving something up.
</details>

<details>
<summary>Worked solution</summary>

Version one told you only that Priya is polite. Opinions about the future are weak evidence; past behaviour is much better. The rungs: opinion about the future, general statement, specific past event, existing workaround, observed behaviour, commitment. If you forgot workarounds, remember her half-hour in the evenings, a cost she was already paying.
</details>

**Exercise 2: Direct application.** This one needs a real person. Choose someone who does work your AI product touches. Prepare three questions starting with "Tell me about the last time…", hold a 20-minute conversation, and write down who, story, cost, workaround and surprise. Until you can arrange it, rewrite these as strong questions:

1. "Would an AI summary of customer calls help your team?"
2. "How many hours do you spend on monthly reports?"
3. "Is data quality a challenge for you?"

<details>
<summary>Hint</summary>

Each needs a specific moment in the past. Take your product out of the question entirely.
</details>

<details>
<summary>Worked solution</summary>

1. "Think of the last customer call you had to go back to. What were you looking for, and how did you find it?" You may learn that nobody ever goes back.
2. "Talk me through the last monthly report. When did you start, what held you up, and when did it go out?" You'll get the hours *and* the cause.
3. "When did wrong data last cause you a problem? What happened next?" If they can't think of one, that's an answer.

To review your real interview, count how much of it was you talking. Above a quarter is too much. Then check your notes for a date, a cost and a workaround. If one is missing, that's the follow-up email.
</details>

**Exercise 3: Stretch.** Your head of sales says, "You can't contact customers directly. You'll confuse the relationship." You need evidence within two weeks. What do you propose?

<details>
<summary>Hint</summary>

What is sales actually worried about? And who else has seen last Tuesday?
</details>

<details>
<summary>Worked solution</summary>

Treat it as a real concern. They've probably seen a technical person promise something in a meeting. So lower their risk:

- "Pick three customers yourself. Join the calls. I'll ask only about how they work today, I won't mention the roadmap, and you'll get my notes the same day."
- Offer something back: they learn what customers struggle with, which helps with renewals.

Meanwhile, gather evidence that needs no permission: support tickets, recorded calls, lost-deal notes, usage logs, and colleagues who used to do the customer's job. Tickets are full of last Tuesdays.

If access is still refused, take it to leadership as a cost and not a complaint: "I can't tell you whether this £170,000 is well spent until I've spoken to users. Can we agree on three calls?"
</details>

**Exercise 4: Spaced callback (Day 8).** You need the cost of each kind of error for the repair sorter: ranking an urgent repair as minor, and ranking a minor one as urgent. Write one interview question for each. Who should you ask?

<details>
<summary>Hint</summary>

Both have a last time. They may happen to different people.
</details>

<details>
<summary>Worked solution</summary>

- **Miss:** "Tell me about the last repair that turned out to be more serious than it looked. What did it end up costing?" Ask the manager, who sees the bill and the angry tenant.
- **False alarm:** "When did you last send someone out urgently and find it could have waited? What did the visit cost, and what got pushed back?" Ask whoever books the contractors, since the manager may never hear about it.

One person rarely sees both costs. If you interview only the manager, misses will look dreadful and false alarms free, and you'll set the threshold much too low.
</details>

**Transfer — apply it (all levels):**

> Write the strongest customer claim behind your current project: *"Customers ______."* Give it a rung from 0 to 5. Then write the one question about the past that would move it up a rung, and the name of the person you'll ask.

## Connect it back

The tornado told you *what* you need to find out. Today gave you a way to find it out without fooling yourself. After a few of these conversations you'll have a different problem: a pile of vivid, contradictory stories, each demanding action. Tomorrow we turn the pile into a map.

**The question you can now answer:** why might ten customers saying "I'd definitely use that" be worth less than one who has already built a bad spreadsheet?

## Suggested readings for today

**Required if you have 15 extra minutes:** Eric Migicovsky, "How to Talk to Users", Y Combinator Startup School (July 2019), about 30 minutes, on Y Combinator's YouTube channel. *A clear, practical version of today's idea, including the most common mistakes: pitching, and asking hypothetical questions.*

**If you want the deep version:**

- Teresa Torres, *Continuous Discovery Habits* (2021), Chapter 5, "Continuous Interviewing". *It shows how to make this weekly and not occasional, which is where most teams fail.*
- Rob Fitzpatrick, *The Mom Test* (2013). *A short, funny book on asking questions so good that even your mother can't lie to you.*

---

## Navigation

← **Previous:** [Day 12 — Which Assumption Can Sink You?](../../02-economics/days/day-12-which-assumption-can-sink-you.md)  
→ **Next:** [Day 14 — Mapping the Opportunity](./day-14-mapping-the-opportunity.md)
