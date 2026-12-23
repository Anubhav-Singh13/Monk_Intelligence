# Day 14 — Mapping the Opportunity

> **Today's one idea:** Separate the outcome, customer problems and solutions.
> **Reading time:** ~50 min · **Prereqs:** Day 13
> **Primary source for today:** Torres, *Continuous Discovery Habits* (2021), Chapter 6, "Mapping the Opportunity Space"
> **Before you start:** Without looking, say why a customer's workaround is stronger evidence than their enthusiasm.

## The hook (2–4 min)

A patient walks into a doctor's surgery and says, "I need antibiotics."

A poor doctor writes the prescription. A stubborn one says no. A good one says, "Tell me what's been happening," and discovers a sore throat, three days old, before a big presentation on Friday.

Now there are three separate things on the desk. The **outcome**: be able to speak on Friday. The **problem**: a painful throat. The **solution** the patient brought along: antibiotics, which won't touch a virus.

Business meetings are full of patients asking for antibiotics. "We need a chatbot." "We need an AI agent." The words arrive as a prescription, and the illness is seldom mentioned.

## Building the intuition (10–15 min)

You've interviewed eight property managers. Here's a page from your notes:

1. "Tenants write 'it's broken' and nothing else."
2. "We need a dashboard."
3. "I can't tell which ones are urgent."
4. "I'd like AI to phone the contractors."
5. "I never know whether the plumber actually turned up."
6. "Fewer angry landlords would be nice."
7. "Can you add a photo button?"
8. "Chasing the owner for approval takes days."

It feels like a feature list. If you treat it as one, you'll build a dashboard, a photo button and a phone agent, and next quarter you'll have eight more. That's the 200-dish menu again.

Sort them into three trays instead.

| Tray | What belongs there | From the notes |
| --- | --- | --- |
| **Outcome** | A result we want to change | 6 |
| **Problem** | A customer need or difficulty | 1, 3, 5, 8 |
| **Solution** | Something somebody could build | 2, 4, 7 |

Now ask of each solution: *what problem is it for?*

- The photo button (7) helps with vague messages (1).
- The phone agent (4) might be about getting hold of contractors, or about knowing whether they came (5). Ask.
- The dashboard (2) is a mystery. "When did you last wish you'd had one?" It turns out she wanted to know which contractors hadn't shown up. That's 5 as well.

Eight notes have become **four problems**. Three of the "features" were guesses about two of them.

One more step. Ask *why vague messages matter*, and you find that problem 3 (can't tell what's urgent) is largely **caused** by problem 1 (tenants say too little). The map has depth: some problems sit underneath others.

## The formal picture (15–20 min)

Torres calls the full picture an **opportunity solution tree**. "Opportunity" is her word for a customer need, pain or desire, and it's broader than "problem".

```mermaid
flowchart TD
    O["OUTCOME<br/>Urgent repairs left over 24 hours:<br/>from 20% to 5%"]
    O --> P1["Can't tell what's urgent"]
    O --> P2["Don't know if the<br/>contractor came"]
    O --> P3["Owner approval<br/>takes days"]
    P1 --> P1a["Tenants say<br/>too little"]
    P1 --> P1b["Night messages<br/>wait till morning"]
    P1a --> S1["Guided form<br/>with photo"]
    P1a --> S2["AI asks the tenant<br/>follow-up questions"]
    P1a --> S3["Train tenants<br/>when they move in"]
    S2 --> T1["Test: a person plays<br/>the AI for 2 weeks"]
    classDef outcome fill:#fef3c7,stroke:#92400e,color:#78350f
    classDef problem fill:#dcfce7,stroke:#166534,color:#14532d
    classDef solution fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef test fill:#f3e8ff,stroke:#6b21a8,color:#581c87
    class O outcome
    class P1,P2,P3,P1a,P1b problem
    class S1,S2,S3 solution
    class T1 test
```

### Level 1: the outcome

Outcomes come in layers, and the choice of layer decides how much a team can do about it:

| Layer | Example | Trouble if you use only this |
| --- | --- | --- |
| **Business outcome** | Renewals up from 80% to 88% | Too distant; teams can't tell if they're helping |
| **Product outcome** | Urgent repairs over 24 hours: 20% to 5% | Needs an argument linking it to the business |
| **Output** | Ship the AI sorter by June | Can succeed while nothing improves |

Give teams a **product outcome** and own the link to the business yourself. That link is a claim: "Customers with fewer late repairs renew more often." It can be tested against your own renewal data, and it should be, since everything below depends on it.

### Level 2: problems

A real problem passes the **more-than-one-way test**: could you solve it in at least three different ways? "Tenants say too little" passes. "There's no AI assistant" fails, because it can only be solved by an AI assistant. It's a solution wearing a problem's coat.

Compare problems with their siblings, not in isolation:

| Problem | Heard from | How often (counted) | Cost each time | Fits our strengths? |
| --- | --- | --- | --- | --- |
| Tenants say too little | 7 of 8 | 34% of requests | A wasted visit, sometimes a disaster | Yes, we own the tenant channel |
| Don't know if the contractor came | 5 of 8 | 1 in 10 jobs | 20 minutes of calls | Partly |
| Owner approval takes days | 2 of 8 | 1 in 25 jobs | Up to 3 days' delay | No, it's outside our product |

The third column comes from counting real records, as Day 13 advised. You're asking "Which of these matters most?", which is far easier to answer than "Is this one important?"

### Level 3: solutions

Produce at least three for the chosen problem, and **make at least one of them not use AI**. The guided form costs a tenth as much as the assistant. If it solves most of the problem, you've saved a fortune. If it doesn't, you now know precisely what the AI has to add. That's the right comparison from [Day 9](../../02-economics/days/day-09-compared-to-what.md).

## Where it breaks / what it is not (5 min)

**"The map is the truth."** It's your current understanding, on one page, so that others can argue with it. If it hasn't changed in a month, you've stopped listening.

**"Map everything before starting."** You'll never finish. Go deep on one branch. The other branches are there to remind you what you chose not to do.

**"Problems with more votes win."** Seven of eight mentions tells you a problem is common, not that it's costly. The rare one could be the ceiling coming down. Combine frequency with consequence.

**"Putting the CEO's idea on the map is rude."** It's the most respectful thing you can do with it. It gets a place, a problem it serves and some rivals to be compared with. An idea with no problem above it shows its weakness without anybody saying a word.

**"This is just a requirements hierarchy."** Requirements describe what to build. The upper half of this map contains nothing buildable at all, and that's the point.

## At the executive table (10 min)

| They say | A weak reply | A stronger reply |
| --- | --- | --- |
| **CEO:** "We need an AI agent by Q3." | "We'll scope it." | "What would be different for customers if we had it? If it's faster repairs, I have three ways to get there. The agent is one. Can I show you the comparison on Thursday?" |
| **CFO:** "How does this connect to revenue?" | "Better experience drives loyalty." | "We think late repairs drive cancellations. Of the 40 customers who left last year, I'm checking how many had more than the usual number. If there's no link, I'll change the target." |
| **Sales:** "Competitor X has a photo feature." | "We'll match it." | "It addresses vague messages, our biggest problem. We're testing whether a photo alone is enough, or whether follow-up questions do better." |
| **Board:** "What is our AI strategy for this product?" | A list of AI features. | "Cut late urgent repairs from 20% to 5%. The largest cause is poor information from tenants. We're testing three fixes, two of which use AI." |

**The harder trade-off: whose outcome?** Customers, users, your company and the people affected don't always want the same thing. Property managers want fewer call-outs. Tenants want their ceiling fixed. If you optimise "urgent call-outs per flat", the AI will learn that nothing is urgent. So pair every outcome with a **guardrail**, a measure that mustn't get worse. Here: "serious damage after a request was ranked minor". Choosing the guardrail is a leadership responsibility, and it's the first piece of AI governance you'll do, well before Module 6.

**Cascading.** At CAIO level you'll hold a map of maps. One business outcome at the top, three or four product outcomes under it, each owned by a team that chooses its own problems and solutions. You approve outcomes and guardrails, and question the evidence. If you find yourself approving solutions, you've taken the team's job, and nobody is doing yours.

## Try it yourself (10–15 min)

**Exercise 1: Retrieval.** Close the page. Name the three trays, and give the test that catches a solution disguised as a problem.

<details>
<summary>Hint</summary>

The patient brought in one of the three. How many ways could it be treated?
</details>

<details>
<summary>Worked solution</summary>

Outcome (the result we want to change), problem or opportunity (what gets in the customer's way), and solution (what we might build). The test: could you solve it in at least three different ways? If only one thing would solve it, that thing is hiding inside the statement. "We have no chatbot" fails. "Customers wait two days for simple answers" passes.
</details>

**Exercise 2: Direct application.** Draw a map for a product you work on: one product outcome with a number, three problems, and three solutions for the biggest one, including one without AI. Mark every problem with its rung of evidence from Day 13. Then finish this sentence: "We're choosing ______ over ______ because ______."

<details>
<summary>Hint</summary>

If you know the solution but not the problem, work upwards: "What would get better for whom, if this existed?"
</details>

<details>
<summary>Worked solution</summary>

Check yours against these questions:

- **Outcome:** does it have a current figure, a target, and somebody outside your team who'd be pleased? "Launch the assistant" is an output.
- **Problems:** would a customer say them in those words? "Poor model recall" is yours, not theirs.
- **Evidence:** a map resting on rungs 0 and 1 is a sketch of your own beliefs. That's a fine start. Mark it honestly.
- **Solutions:** is the one without AI a real contender, or a straw man? If you're a little afraid that it might win, it's real.
- **Choice:** "because it's strategic" doesn't count. Use frequency, cost or strength.
</details>

**Exercise 3: Stretch.** Leadership has already announced "an AI assistant for property managers" to the press, for launch in six months. You have eight interviews suggesting that the real problem is vague messages from *tenants*. What do you do?

<details>
<summary>Hint</summary>

The announcement fixed a word and a date. What did it leave open?
</details>

<details>
<summary>Worked solution</summary>

Don't fight the announcement. Use the freedom it left.

"An AI assistant for property managers" is wide enough to include one that gathers better information *on the manager's behalf*, by questioning tenants. So propose: "The assistant's first skill will be getting clear details from tenants. Vague messages were the most common problem in our interviews, at seven of eight, and they lie behind a third of requests."

Then bring the evidence, the outcome (late urgent repairs, 20% to 5%) and a test you can finish in three weeks. You've kept the promise, improved the product and given leadership a better story to tell.

If the announcement had truly fixed the wrong thing, you'd owe them a plain warning with a cost attached, early, while a change was still cheap.
</details>

**Exercise 4: Spaced callback (Day 9).** Your outcome is "urgent repairs left over 24 hours: from 20% to 5%". Winter ends just as you launch, and boilers stop failing. How could you fool yourself, and what would you set up now to prevent it?

<details>
<summary>Hint</summary>

Listen for the rooster.
</details>

<details>
<summary>Worked solution</summary>

With fewer urgent requests in spring, managers have more time for each, and late repairs fall without your help. A before-and-after comparison would credit the product with the weather.

Set up now: record the current rate by customer, and launch to a random half of customers first. Compare changes in both halves over the same weeks. If you can't randomise, compare with the same weeks last year *and* with similar customers who don't have it yet. Also watch the definition of "urgent": if the new system decides what counts, the number can improve while the repairs don't.
</details>

**Transfer — apply it (all levels):**

> Take the most recent request you received that began "We need…". Write: *"They asked for ______. The problem behind it is probably ______. The result they want is ______. I'd check by asking ______."*

## Connect it back

Yesterday gave you stories. Today they became a map: a result worth reaching, the obstacles in the way, and several routes past the biggest. But look at the bottom of the tree. Every solution rests on things you *believe*: that tenants will answer questions, that their answers will help, that it won't cost too much. Tomorrow you'll find out which beliefs are wrong, without paying for the whole product to do it.

**The question you can now answer:** when someone says "we need an AI agent", what are the two questions that come before "how"?

## Suggested readings for today

**Required if you have 15 extra minutes:** Teresa Torres, *Continuous Discovery Habits* (2021), Chapter 6, "Mapping the Opportunity Space". *She works through building a tree from interviews, with the messy middle that today's tidy example leaves out.*

**If you want the deep version:** the same book, Chapter 3, "Focusing on Outcomes over Outputs". *It covers business and product outcomes, and how to negotiate one with leadership.*

---

## Navigation

← **Previous:** [Day 13 — Ask About Last Tuesday](./day-13-ask-about-last-tuesday.md)  
→ **Next:** [Day 15 — The Cheapest Way to Be Wrong](./day-15-cheapest-way-to-be-wrong.md)
