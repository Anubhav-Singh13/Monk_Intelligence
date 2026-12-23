# Day 44 — Asking for the Mandate

> **Today's one idea:** Authority grows when you trade a clear result for clear decision rights.
> **Reading time:** ~60 min · **Prereqs:** Days 40–43
> **Primary source for today:** Rumelt, *Good Strategy/Bad Strategy* (2011), Chapter 5, "The Kernel of Good Strategy", applied to your own role
> **Before you start:** Without looking, name the five moves to make when someone says no, and the six kinds of no.

## The hook (2–4 min)

Two people work in a village shop. Both would like to run it one day.

The first says to the owner, "I've been here six years, I work very hard, and I'd like to be manager." The owner says, "You're a great asset. Let's talk about it in the spring." It's been spring four times.

The second says, "The bakery corner loses about £200 a week, because we throw so much away. Give it to me for three months. I choose what we order and what it costs. I won't need any more money. If it isn't making £100 a week by June, take it back, and I'll tell everybody that it was my mistake."

What would you say to the second?

Yes, probably. Almost before she'd finished. **The first asked for a title. The second asked for a corner,** and offered something for it.

By next year she has the corner, then the shelves by the door. Nobody ever quite decides to make her manager. One day they notice that she is.

## Building the intuition (15 min)

Here's you, or somebody very like you, at an invented company that makes booking software for leisure centres. You're the AI architect, and in practice the product manager too. You report on progress each month. The CEO chooses what gets built.

There's an AI booking assistant. **120 of 400 customers** use it, at £100 a month each. Running it costs £15,000 a month. Do the sum:

- Revenue: 120 × £100 × 12 = £144,000 a year
- Running cost: £180,000 a year
- Result: **−£36,000**

Who owns that number? You ask around. Finance thought it was Product's. Product thought it was "an AI thing". Sales promised it in a deal. *Nobody.*

This is your bakery corner.

Compare two requests to the CEO:

> **A.** "I think it's time the company had a Head of AI Product. I've been doing the job for two years."

> **B.** "Our AI assistant loses £36,000 a year, and nobody owns it. I'd like to. By 30 September I'll have it at 200 customers, which would bring in £60,000 a year after its costs. I need three decisions to be mine: what we build in it, how we spend the £180,000 that we're already spending, and which customers we go to first. I'm not asking for more money. If we're below 160 by September, we should talk about closing it, and I'll bring you that paper myself."

(200 × £100 × 12 = £240,000, less £180,000.)

A asks the CEO to *recognise* something. It's about you, about the past, and about fairness. The only thing that she can do is agree or feel guilty.

B offers a trade. It's about her problem and about the future. It limits her risk. And look at how much is inside it: an outcome, a budget, a roadmap. That's most of a Head of Product's job, without anyone saying the title.

## The formal picture (20–25 min)

### The trade

A mandate has five parts. If one is missing, it breaks in a predictable way:

| Part | In B | Without it |
| --- | --- | --- |
| **Result** | £60,000 a year, 200 customers | You're busy, and nobody can say whether you've succeeded |
| **Rights** | Roadmap, £180,000, first customers | You're responsible for what others decide |
| **Resources** | Existing money, two engineers' time | You've got permission to do the impossible |
| **Date** | 30 September | It fades |
| **Exit** | Below 160, we discuss closing it | It's a risk for her, so she'll wait |

The second row is where people like you get hurt. **Never accept a result without the rights that produce it.** "We'd love you to drive AI adoption" is a result with no rights. Answer warmly: "I'd like that. To be answerable for it, I'd need to decide X and Y. Could we agree on those?"

### Build it like a strategy

Use Day 25 on yourself:

- **Diagnosis:** what's going wrong in the company *because* nobody has this mandate? Not "I'm underused". Try: "We have five AI features, no owner for their results, and three of them lose money."
- **Guiding policy:** one outcome, owned completely, before anything broader.
- **Coherent actions:** the first 90 days, in which each step makes the next one easier.

If you can't write a diagnosis that the CEO would recognise, it isn't time to ask. It's time to spend two weeks finding out.

### Climb by steps

You own no budget, no pricing and no revenue today. Don't ask for all three.

```mermaid
flowchart LR
    A["1. Own one number<br/>report it, explain it"] --> B["2. Own one roadmap<br/>that moves it"]
    B --> C["3. Own the budget<br/>that funds it"]
    C --> D["4. Own a say in price<br/>and the people"]
    D --> E["Head of AI Product,<br/>in fact, then in name"]
    classDef a fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef g fill:#dcfce7,stroke:#166534,color:#14532d
    class A,B,C,D a
    class E g
```

The first step needs nobody's permission. **Start reporting a number that no one owns.** Do it for three months, accurately, with one sentence on why it moved. By the time you ask for the rest, people will already think of it as yours.

### The first 90 days

| Days | Do | Show |
| --- | --- | --- |
| **1–30: listen and count** | Talk to 10 customers, of whom 5 don't use it. Get the real costs. Write the diagnosis | One page: "Here's what's true" |
| **31–60: one visible win** | Stop one thing. Fix the most painful problem. Cut a cost | One number that has moved |
| **61–90: decide** | Bring the first real recommendation, on one page | A decision that wouldn't have happened without you |

Resist the grand plan in week two. You'd be guessing, and everyone who'd been there longer would know it.

### The one-page request

> ### Proposal: one owner for the AI assistant
>
> **To:** Chief Executive · **From:** You · **For decision:** by 15 January
>
> **I ask you to make me** the owner of the AI assistant's results until 30 September.
>
> **Why.** It loses £36,000 a year. Three departments make decisions about it, and none of them answers for the result. In eight conversations, customers who don't use it told me the same thing: it can't change a booking, only make one.
>
> **What you'd get.** 200 customers (120 now) and £60,000 a year after costs, by 30 September. My range is £12,000 to £84,000.
>
> **What I'd need to decide.** What we build in it; how the £180,000 that we already spend is used; which customers we approach first. Price changes would stay with you and the CFO. I'd bring a proposal.
>
> **What I'd stop doing.** The monthly AI update, and design reviews for two other teams. Mei will take these over; she's agreed.
>
> **We'd stop if** we're below 160 customers on 30 September. I'd bring you a paper on closing it.
>
> **I need from you:** a yes, a sentence to the leadership team saying so, and 30 minutes a month.

(160 customers give £192,000 − £180,000 = £12,000. 220 give £84,000.)

```python
def yearly(customers: int, price: float = 100, running: float = 180_000) -> float:
    return customers * price * 12 - running


for customers in (120, 150, 160, 200, 220):
    print(f"{customers} customers: {yearly(customers):>8,.0f}")
```

At 150, it breaks even. Know that number, because it's the first thing she'll ask.

Notice the line that people leave out: **what I'd stop doing.** Without it, you're offering to do two jobs, both of them badly. And notice "a sentence to the leadership team". Authority that nobody else has heard about isn't authority.

### What about the title and the money?

They matter, and it's fair to want them. Three suggestions:

- **Ask for them separately, and in order.** Rights first, evidence second, title third. If you open with the title, everything becomes a conversation about grades.
- **Put a date on it.** "If I reach this in September, I'd like us to agree my role and pay for next year. Is that reasonable?" That isn't pushy. Not saying it, and being resentful in October, is worse for both of you.
- **Get it in writing,** in a friendly email the same day. CEOs move on. Emails don't.

### If the answer's no

Use yesterday's page. Which kind of no is it? Often it's *trust* ("Can they do this?") or *loss* ("Whose is it now?"). Ask: *"What would you need to see from me to say yes in three months?"*

- **A clear condition?** Excellent. Do it, and come back.
- **A smaller corner?** Take it, if it comes with a number *and* a decision.
- **Fog?** ("You're very valuable. Let's see how the year goes.") Ask once more, with a date. If there's still fog after about six months, you've learned something true about this company, and it's kinder to believe it than to wait for a fifth spring.

Then look outside, with no anger. Everything that you'd have used inside is what an interviewer wants to see: a diagnosis, a number, a decision, a stop condition. Use Day 40's five questions to check that the new place would give you real decisions.

## Where it breaks / what it is not (5 min)

**"I'll wait until I'm ready."** You'll be the last to notice. Ask for something slightly too big, with an exit.

**"If I do great work, they'll see it."** They'll see great *work*, and give you more of it. People rarely guess that you want something different.

**"It's political."** You're telling the person responsible what you could do for the company, what you'd need, and what happens if you fail. It's hard to be more straightforward than that.

**"Promise something impressive."** Promise what you'd bet your own money on. Missing a bold number costs you more trust than reaching a modest one earns.

**"Take the results and argue about rights later."** Later never comes. This is the only moment at which you've got something to trade.

## At the executive table (10 min)

| They say | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "You're our best architect. I can't lose you from that." | "I can do both." | "You won't for the big ones: an hour at the start of each. Mei's been doing the reviews with me since October, and here are her last four. What would worry you about her taking over?" |
| **CEO:** "You've never owned a number." | "I've worked closely with the business." | "That's true. It's why I'm asking for a small one, for nine months, with a way out. I've been reporting this one since October, and I can tell you why it moved each time." |
| **CPO:** "Isn't this my area?" | "I just want to help." | "It is, and I'd like to do it with you. I can report to you on this. What matters to me is that one person can decide what's in it. Would you rather that was somebody else? If so, who?" |
| **CEO:** "Fine, go ahead. We'll sort out the details." | "Great, thanks!" | "Thank you. May I send you three lines tonight, so that we both remember the same thing? And could you mention it on Monday, so that nobody's surprised?" |

**Three harder trade-offs**

1. **A sick number or a healthy one?** A failing product is easier to be given, and you'll look good if it recovers. It might also be failing for reasons that you can't fix. Spend two weeks finding out *before* you ask. The best corner is one that's neglected and not one that's cursed.
2. **Going round your own manager.** If you go straight to the CEO, you may win the project and lose the person who writes your review. Speak to your manager first: "I'd like to propose this. Would you support it? What would you change?" If they say no, ask whether they'd mind your raising it yourself. Never let them find out afterwards.
3. **Here, or elsewhere?** Growing inside is faster at first: you're trusted, and know where everything is. But some companies will always see you as the person you were when you joined. Set yourself a date, tell someone who'll hold you to it, and don't let the decision be made by default.

**On your new story.** By the autumn, you should be able to write one line for your CV that's *true*: *"Took over an unowned AI product losing £36,000 a year. Reached £60,000 a year in nine months by stopping two features and adding the one that customers were asking for."* It shows a number, a decision and a stop. That's a product-facing AI leader in two sentences. If it ended at £12,000, write £12,000, and say what you learned. People who hire at that level can tell the difference, and they ring your old CFO.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Why did the second shop assistant get a yes? List the five parts of a mandate, and say what happens if "rights" is missing.

<details>
<summary>Hint</summary>

She asked for a corner. What did the owner risk?
</details>

<details>
<summary>Worked solution</summary>

She offered a clear result on the owner's problem, asked for particular decisions, needed no money, set a date, and made it safe to say yes. The five: result, rights, resources, date, exit. Without rights, you answer for what others decide, which is how a mandate becomes a way of having someone to blame. If you answered "because she was more confident", read the first assistant again. Confidence wasn't the difference.
</details>

**Exercise 2: Direct application.** Find your corner. List three numbers in your company that matter, that you could influence, and that *nobody clearly owns*. Choose one. Write your own one-page request, with all the parts, for the person who could say yes. Don't send it yet: it's part of tomorrow's capstone.

<details>
<summary>Hint</summary>

Ask finance, "Which AI cost surprises you?" Ask support, "Which AI problem keeps coming back?"
</details>

<details>
<summary>Worked solution</summary>

Mark it out of 10, one point each:

1. The first sentence is a request.
2. The diagnosis is about the *company* and not about you.
3. There's a number today and a number by a date.
4. There's a range.
5. The rights are named decisions, and not "influence" or "input".
6. It says what stays with others.
7. It uses existing money, or says exactly how much more.
8. It says what you'd stop doing, and who's agreed to take it.
9. There's an exit that you'd really carry out.
10. It asks for the decision to be announced.

Below 7, rewrite it before anyone sees it. Points 5 and 8 are the ones that people most often miss. If you couldn't find a number that no one owns, look at what your AI systems *cost to run*. In most companies nobody can tell you by product, and it's the easiest place to start.
</details>

**Exercise 3: Stretch.** The CEO reads your request and replies: "Love the ambition! Let's make you *Head of AI*, starting Monday. We'll announce it to the whole company. We can't give you budget or people this year, and Product keeps the roadmap. But you'll have a seat at my leadership meeting, and responsibility for AI across the business." What do you say?

<details>
<summary>Hint</summary>

It's what you wanted, isn't it? Run the five parts over it.
</details>

<details>
<summary>Worked solution</summary>

Check: **result:** undefined ("AI across the business"). **Rights:** none, since Product keeps the roadmap. **Resources:** none. **Date:** none. **Exit:** none. It's a title and a chair. In a year someone will ask what AI has achieved, and they'll be looking at you.

But don't refuse. She's generous and means well, and the seat has real value: you'd hear things early. *Trade:*

*"Thank you. I'm delighted that you'd consider it. I'd like to do it in a way that makes us both look good in a year. If the title comes with one thing that's really mine, I can show you a result: the assistant, with its roadmap and the £180,000 that we're already spending. For the rest, I'd advise and not own it, until we've seen September. Could we agree on that before we announce anything? And I'd like Product's head to hear it from both of us first."*

If she agrees: excellent, you have more than you asked for. If she says, "Let's just announce it, and work it out", then slow down. The announcement is the only thing you have to trade.

If in the end she'll only offer the title? That's a judgement for you. It might open doors elsewhere, and it'll come with a year of being blamed. Decide with open eyes, and give yourself a date.
</details>

**Exercise 4: Spaced callback (Days 39, 30, 41 and 42).** (a) Your results will probably get worse before they get better. Where in the request does that belong, and what do you write? (b) Which of your current tasks would you hand over, to whom, and what would it cost you in the first month? (c) Two engineers will now work on this, and report to somebody else. What do they need from you in week one?

<details>
<summary>Hint</summary>

(a) Lowest point, date, signs. (b) 22 hours in week one. (c) One page.
</details>

<details>
<summary>Worked solution</summary>

(a) Beside "What you'd get": *"Expect it to look worse first. We'll stop two features in February, and I'd expect to lose 5 to 10 customers. By the end of April, I'd want to see at least 140, and booking changes working for ten of them. If neither has happened, let's not wait for September."* It's far better coming from you in January than from the CFO in March.

(b) One example: the design reviews, to Mei. 20 hours of teaching and about 8 of checking in the first month, against 24 for doing them myself. So I'm slightly *slower* in month one. That's why the first 30 days are for listening, and not for promising things.

(c) The context page: what we want to change (120 to 200), why now, what we won't trade, what we'd give up first, what they can decide, what I want to hear at once. Agree it with their manager *first*. They have one boss and one goal from you. If the two ever conflict, it's for their manager and you to settle, and never for them.
</details>

**Transfer — apply it (all levels):**

> *"By ______ I'll move ______ from ______ to ______. To do it, I need to decide ______ and ______. I'll stop doing ______. If it isn't at ______ by then, I'll ______. I'll say this to ______ on ______."* The final blank is a date. Put it in your calendar now.

## Connect it back

On Day 5 you turned a weather report into a flight plan. It was a small change: ending with a request. Since then you've earned the right to make a bigger one, with the money worked out, the evidence tested, the risks named and the people considered. One day remains. There's nothing new in it. It asks you to do all of this once, for real, in front of somebody who can say no.

**The question you can now answer:** what exactly are you offering, and what exactly do you need to decide?

## Suggested readings for today

**Required if you have 15 extra minutes:** Rumelt, *Good Strategy/Bad Strategy* (2011), Chapter 5, "The Kernel of Good Strategy". *Your third visit. This time, write a diagnosis, a guiding policy and three actions for your own next twelve months, on a single page.*

**If you want the deep version:** Camille Fournier, *The Manager's Path* (O'Reilly, 2017), Chapter 8, on senior leadership. *What the job looks like once you have the mandate, including the parts that nobody mentions in the interview.*

---

## Navigation

← **Previous:** [Day 43 — The CFO Says No](./day-43-the-cfo-says-no.md)  
→ **Next:** [Day 45 — Capstone: Set the Direction](./day-45-capstone-set-the-direction.md)
