# Day 24 — From Pilot to Renewal

> **Today's one idea:** A pilot is a test of whether the customer will buy and stay.
> **Reading time:** ~65 min · **Prereqs:** Day 9, Day 22, Day 23
> **Primary source for today:** Ramanujam & Tacke, *Monetizing Innovation* (2016), Chapters 9 and 10, on the business case and communicating value
> **Before you start:** Without looking, name the four price metrics from the restaurant page, and say who carries the usage risk in each.

## The hook (2–4 min)

A couple have been "seeing how it goes" for six years. Everyone likes everyone. Neither has raised the subject of the future, because it's going so well.

Then one of them moves to Lisbon.

Many AI pilots are like this. The users are happy, the weekly calls are friendly, and the results look encouraging. Nobody has asked, "If this works, what happens next?" It feels pushy. So the pilot is extended, and extended again, until the sponsor changes jobs and it quietly ends.

Nobody said no. That's the problem: **nobody had been asked a question that could be answered yes.**

## Building the intuition (10–15 min)

An invented company runs 20 pilots a year of a claims-handling assistant. Each costs £15,000 of its own staff time. A customer who signs is worth £60,000 a year in contribution.

**The friendly way.** Pilots are free, open-ended, and offered to anyone interested. "Let's prove the value first." Twenty start, and four sign.

- Cost: 20 × £15,000 = £300,000
- First-year contribution: 4 × £60,000 = £240,000
- **Result: −£60,000**

**The serious way.** A pilot costs £5,000. It lasts eight weeks. Before it begins, the budget holder signs a page that says what success looks like, and what they'll buy if they see it. Eight prospects refuse and drop out. Twelve start, and seven sign.

- Cost: 12 × (£15,000 − £5,000) = £120,000
- First-year contribution: 7 × £60,000 = £420,000
- **Result: +£300,000**

(The numbers are invented to show the mechanism. Yours will differ.)

The sales team's first reaction is horror: "We've lost eight pilots!" But look at who those eight were. They were people who wouldn't risk £5,000, or couldn't find a budget holder to sign one page. **They were always going to say no. They've simply said it in week 0 and not in month 7.**

And the twelve behave differently. They've paid, so they send their good data and turn up to meetings. In a free pilot, you test the product. In a paid one, you also test the *customer*.

## The formal picture (20–25 min)

The road has four stretches, and AI products can fail on any of them:

```mermaid
flowchart LR
    A["Position<br/>Why us, instead<br/>of what?"] --> B["Pilot<br/>Will they buy?"]
    B --> C["Adopt<br/>Is it a habit?"]
    C --> D["Renew<br/>Would they<br/>miss it?"]
    D -- "expand" --> C
    B -. "no decision" .-> X["Pilot purgatory"]
    C -. "bought, unused" .-> Y["Shelfware"]
    classDef bad fill:#fee2e2,stroke:#991b1b,color:#7f1d1d
    classDef good fill:#dcfce7,stroke:#166534,color:#14532d
    class X,Y bad
    class D good
```

### 1. Position: say what you replace

Positioning answers the question in the customer's mind: "What is this, and why should I care?" Use this frame:

> *For **[who]**, who currently **[the alternative]**, we **[the difference that matters]**, proven by **[evidence]**.*

"An AI-powered claims intelligence platform" tells nobody anything. Try: "For claims teams who retype details from emails, we fill in the form in 40 seconds, and we show where each fact came from. At two insurers, it cut handling time by a third."

The alternative is usually a spreadsheet, a junior employee, or nothing at all. It's rarely the rival you worry about.

**Help the people who sell it.** Sales can't sell what they can't explain. Give them one page with: three questions that reveal a good customer, one story, one number with its source, the honest answer to the hardest objection, and **a list of customers to walk away from**. That last item is the one they'll thank you for.

### 2. Pilot: agree the ending first

| Part | A weak version | A strong version |
| --- | --- | --- |
| **Who decides** | "The innovation team" | The person whose budget pays, by name |
| **Success** | "Positive feedback" | Handling time falls by 25% against a comparison team |
| **Guardrail** | (none) | Errors no higher than today |
| **Length and size** | "A few months" | 8 weeks, 2 teams, 1,500 claims |
| **Price** | Free | £5,000, credited if they sign |
| **What we need** | "Access" | Data by 3 March; two named people, 4 hours a week |
| **What happens then** | "We'll review" | "If met, a 12-month agreement at £X, starting 1 June" |

The sample size comes from Day 9, the guardrail from Day 14, the price from Days 22 and 23. You've been building this page for three weeks.

**Start the slow work early.** Security review, legal and procurement can take longer than the pilot. If they begin only after success, your keen sponsor waits four months, and keenness doesn't keep. Begin them in week 1, in parallel.

### 3. Adopt: the sale isn't the finish

A signed contract gives you permission to be used. Decide what "in use" means, and watch it from day one:

| Signal | Healthy at week 6 | Worrying |
| --- | --- | --- |
| **Who uses it** | 70% of the intended people, weekly | Only the original enthusiasts |
| **What for** | The main job | Trying things out |
| **The old way** | Switched off | Still running "just in case" |
| **The sponsor** | Has shown the results to their boss | Hasn't mentioned it since signing |

"The old way is still running" is the one to fear. As long as it does, you're an extra.

### 4. Renew: earned in month 2, not month 11

Renewals are lost quietly and early. By the time procurement asks for a discount, the decision has usually been made. So send a **value review** each quarter: what we promised, what happened, compared with what, and what's next. If you can't write it, the customer can't defend you in their budget meeting either.

Two numbers tell you how you're doing. Take customers who paid £1,000,000 a year ago. Since then, some left (−£120,000), some cut back (−£40,000), and some bought more (+£150,000):

```math
GRR = \frac{1000 - 120 - 40}{1000} = 84\% \qquad NRR = \frac{1000 - 120 - 40 + 150}{1000} = 99\%
```

**Gross revenue retention (GRR)** shows how much you kept. **Net revenue retention (NRR)** also counts growth. Look at them together. 99% sounds stable, but £160,000 leaked out and a few growing customers hid it. With usage pricing, NRR can look splendid while customers are leaving.

```python
def pilots(started, cost, fee, signed, yearly_value) -> int:
    return signed * yearly_value - started * (cost - fee)


print(f"Friendly: {pilots(20, 15_000, 0, 4, 60_000):,}")
print(f"Serious:  {pilots(12, 15_000, 5_000, 7, 60_000):,}")

start, left, reduced, grew = 1000, 120, 40, 150
print(f"GRR {(start - left - reduced) / start:.0%}, NRR {(start - left - reduced + grew) / start:.0%}")
```

## Where it breaks / what it is not (5 min)

**"Charging for pilots will scare away customers."** Some. For a brand-new product with no references, a free pilot can be right, as long as the customer pays *in something*: data, staff time, a public case study, a signed commitment. Free of money is fine. Free of commitment isn't.

**"The pilot succeeded, so they'll buy."** Success for whom? The users may be delighted while the budget holder has never heard of you. If the person who'll sign wasn't there at the start, you haven't begun.

**"Let's extend it to be sure."** Sometimes that's legitimate, as when the sample was too small. More often it's a polite way to avoid a decision. Ask: "What would you see in the next month that you haven't seen yet?"

**"Pilots and rollouts are the same thing, only larger."** A pilot has your best people, a keen team and hand-picked cases. A rollout has none of them. Expect weaker results, and say so before the customer finds out.

**"This is sales' job."** Selling is. But whether the product can prove its value, be adopted without heroics and show its results is decided by *you*, in design.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "How many pilots have we got?" | "Fourteen, and growing." | "Fourteen. Five have a budget holder, agreed criteria and a decision date. I'd like to give the other nine two weeks to get there, or close them. That would free three engineers." |
| **CFO:** "Why's the pipeline not converting?" | "Enterprise sales cycles are long." | "Six pilots met their targets and then waited an average of four months for security review. From now on, that starts in week 1." |
| **Sales director:** "They love it! They just want one more feature." | "We'll add it." | "If we build it, will they sign on 1 June? If so, let's put it in writing. If it isn't enough, the feature isn't the real obstacle." |
| **Board:** "Is retention healthy?" | "NRR is 99%." | "NRR is 99%, but gross is 84%. We're losing smaller customers and three large ones are hiding it. The ones who left had switched off nothing: they never stopped using the old process." |

**Three harder trade-offs**

1. **The bespoke pilot.** A big name wants a special integration, a special report and a special price. Winning them helps you win others, *if* the work can be reused. Set a rule: no more than, say, 20% of the pilot's effort may be specific to one customer. Beyond that, you're being hired and not bought.
2. **Honest results, or a good story?** The pilot hit its target, but the comparison team improved too. Tell the customer. You may lose the odd sale. But they'd have found out at renewal, when it costs you more, and buyers in one industry talk to each other.
3. **Closing your own pilots.** You'll have pilots inside your company too, and they're worse, because no contract ever ends. Give each one a budget holder, a decision date and a default: *if nobody decides by then, it stops*. Changing the default from "continue" to "stop" may be the most effective piece of AI governance you ever introduce.

**The metric that tells the truth.** Report *decisions*, not pilots: how many ended in a clear yes, a clear no, or nothing, and how long it took. A quick "no" is a success. "Nothing" is the failure, and in most companies it's also the largest category.

## Try it yourself (15–20 min)

**Exercise 1: Retrieval.** Close the page. Why did losing eight pilots improve the result? Then name as many of the seven parts of a strong pilot agreement as you can.

<details>
<summary>Hint</summary>

Who refused, and when would they have refused otherwise? For the parts: who, what, how long, how much, what happens next.
</details>

<details>
<summary>Worked solution</summary>

The eight were never going to buy. Asking for £5,000 and a budget holder's signature revealed it in week 0, saving £15,000 each. The rest were more serious, so more of them signed. The seven: who decides, success, guardrail, length and size, price, what we need from them, and what happens then. The last is the one most often missing. Without it, you have a trial and not a pilot.
</details>

**Exercise 2: Direct application.** Write a one-page pilot agreement for a real or planned AI product, inside or outside your company, using all seven parts. Then write its positioning sentence. If you need a case: AI that drafts replies to supplier queries, for a retailer with 40 buyers.

<details>
<summary>Hint</summary>

Begin at the bottom of the table: what will they do if it works? If you can't write that, stop and find the person who can.
</details>

<details>
<summary>Worked solution</summary>

For the retailer:

- **Decides:** Head of Buying, who pays for two agency staff to answer queries
- **Success:** median reply time falls from 2 days to 4 hours, against a similar group of 20 buyers
- **Guardrail:** no more corrections or disputes than the comparison group
- **Size:** 20 buyers, 6 weeks, about 1,200 queries
- **Price:** £4,000, credited on signing
- **Needs:** mailbox access by the 5th; one buyer for 3 hours a week
- **Then:** if met, a 12-month agreement at £3,000 a month from 1 September, *and the two agency contracts aren't renewed*

**Positioning:** "For buying teams who answer supplier queries by hand, we draft a reply from your own order records in seconds, with the source shown, so that suppliers hear back the same day."

Look at the last part of "Then". The customer has said where the money comes from. If yours doesn't, their CFO will ask, and your sponsor won't have an answer.
</details>

**Exercise 3: Stretch.** A pilot has met every target. On the decision date, the sponsor says, "Fantastic results. We'd like another three months, to get everyone comfortable." What might be going on, what do you ask, and what do you offer?

<details>
<summary>Hint</summary>

"Everyone" is a name you haven't heard yet.
</details>

<details>
<summary>Worked solution</summary>

Likely causes: somebody with influence objects (IT, a union, a manager whose team is affected); there's no budget; or the sponsor is nervous about putting their name to it.

Ask, warmly: "Who isn't comfortable yet, and what are they worried about?" Then: "What would you see in three months that you haven't seen now?" and "Is there anything about the price or the timing that I should know?"

Then offer choices that all *end* somewhere:

- **Sign now, start small:** 12 months for the two pilot teams, with an option to expand at a fixed price.
- **Sign now, with a way out:** a break at month 3 if a named measure falls short.
- **A paid extension:** four weeks, one question, one named person to satisfy, and the agreement attached.
- **Stop:** "If now isn't the time, let's close it properly and talk in the spring."

Offering to stop isn't a trick. If they accept, you've saved three months. If they protest, you'll learn what's really in the way.
</details>

**Exercise 4: Spaced callback (Days 19 and 10).** (a) A pilot takes 3 months and costs you £15,000. After it, contracts and security take 4 more months. The customer then brings in £5,000 a month. When do you get your money back? What if the contract work ran in parallel? (b) During the pilot, the customer asks for a feature "by the summer". Is this a commitment or a bet, and what do you say?

<details>
<summary>Hint</summary>

(a) Count months from the start of the pilot. (b) What evidence would you need before you could promise it?
</details>

<details>
<summary>Worked solution</summary>

(a) £15,000 ÷ £5,000 = 3 months of income. In sequence: 3 + 4 + 3 = **10 months**. In parallel, with the contract ready when the pilot ends: 3 + 3 = **6 months**. You've brought £20,000 forward for the price of sending a form earlier. Across 12 pilots, that's a meaningful amount of cash.

(b) Until it's built, or clearly buildable, and matters to more than one customer, it's a **bet**. Say: "We're working on faster replies for buyers, and that feature is one way we may do it. I can't promise it by summer. I can tell you on 10 May whether we're building it." If the sale depends on it and it's worth doing, make it a **commitment**: written down, with a date, and with something else moved to make room. Never let a pilot turn a bet into a commitment by accident.
</details>

**Transfer — apply it (all levels):**

> List the AI pilots you know of, and choose one. *"The person who'll pay is ______. They've agreed that success means ______. If it's met, on ______ they will ______."* For each blank you can't fill, you have one phone call to make.

## Connect it back

Module 4 is complete. You can set a result, a quality limit, a safe design, a price and a path to a signature. Every tool so far has helped you make *one product* work. But a company can run each product well and still be heading nowhere in particular. From tomorrow, the question gets bigger: of everything we could do with AI, what should this company become good at, and why us?

**The question you can now answer:** what should be agreed before a pilot begins, so that it can't end in "Let's see how it goes"?

## Suggested readings for today

**Required if you have 15 extra minutes:** Ramanujam & Tacke, *Monetizing Innovation* (2016), Chapter 10, on communicating value. *Good products fail because nobody explained what they're worth. Read it with your positioning sentence beside you.*

**If you want the deep version:** April Dunford, *Obviously Awesome: How to Nail Product Positioning so Customers Get It, Buy It, Love It* (Ambient Press, 2019). *A practical, step-by-step method for positioning, and good company if your product is described as "an AI platform".*

---

## Navigation

← **Previous:** [Day 23 — Who Pays for the Heavy User?](./day-23-who-pays-for-the-heavy-user.md)  
→ **Next:** [Day 25 — Diagnosis Before Ambition](../../05-strategy/days/day-25-diagnosis-before-ambition.md)
