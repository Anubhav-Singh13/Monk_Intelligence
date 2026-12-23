# Day 19 — Roadmaps Made of Outcomes

> **Today's one idea:** A roadmap should commit to results, not a feature list.
> **Reading time:** ~60 min · **Prereqs:** Day 14, Day 16
> **Primary source for today:** Torres, *Continuous Discovery Habits* (2021), Chapter 3, "Focusing on Outcomes over Outputs"
> **Before you start:** Without looking, explain why a fair estimate needs a range and a source for each link, and name the link that technical teams most often forget.

## The hook (2–4 min)

You get into a taxi and say, "Turn left, go 400 metres, take the second right, then straight on for a mile."

The driver follows you exactly. There are roadworks at the second right, so you sit in traffic for half an hour. The driver did everything you asked.

Next day you say, "The station, please. My train's at 9:15."

Now the driver can see the roadworks, take another street, and warn you if 9:15 isn't possible.

Most roadmaps are lists of turns. Leadership signs off the turns in January, the roadworks appear in March, and the team drives into them on schedule.

## Building the intuition (10–15 min)

Here's an invented roadmap for the property-management company:

> **Q1:** AI repair sorter · **Q2:** Photo analysis · **Q3:** Contractor chatbot · **Q4:** Analytics dashboard

It looks clear and confident. Now suppose that in February the team learns what we learned on Day 13: the problem isn't sorting; it's vague messages. The sorter won't help.

What happens? The honest move is to change Q1. But the roadmap says "AI repair sorter", the board has seen it, and sales has told three customers. So the team ships a sorter, on time, that nobody needs. **The roadmap promised the wrong kind of thing.**

Now the same plan, promised differently:

| | Result we're aiming for | What we're trying | Confidence |
| --- | --- | --- | --- |
| **Now** | Late urgent repairs: 20% → 10% | Follow-up questions to tenants | High: test passed |
| **Next** | Wasted contractor visits: 8 → 5 per 100 requests | Photos, or arrival checks | Medium: counted, not tested |
| **Later** | Owner approvals: 3 days → 1 | Not decided | Low: two interviews |

What changed?

- **The promise is a result.** If the follow-up questions fail, the team tries something else and the promise still stands.
- **Detail fades with distance.** "Now" is specific. "Later" admits that you don't know.
- **Confidence is visible.** Nobody can mistake an idea for a commitment.

And the February surprise? It becomes a change of route. The station hasn't moved.

## The formal picture (20 min)

### What a line on the roadmap needs

| Part | Example |
| --- | --- |
| **Outcome** | Late urgent repairs, 20% → 10% by the end of June |
| **Why it matters** | Linked to renewals; about £300 a month to each customer |
| **Guardrail** | Serious damage after a "minor" ranking must not rise |
| **Current bet** | Follow-up questions |
| **Evidence** | 19 of 30 in the test; 200 requests counted |
| **Next decision** | 15 April: continue if 100 live cases show at least 50% useful replies |

The last line matters more than it looks. AI work is uncertain in a particular way: you often can't tell whether something will be *good enough* until you've tried it. So promise **dates for decisions**, and not dates for quality. "On 15 April we'll know" is a promise you can keep.

### Commitments and bets

Some things do need dates: a legal deadline, a contract, a trade show. Keep them, and separate them:

| | Commitment | Bet |
| --- | --- | --- |
| What you promise | This, by then | We'll pursue this result, and report on this date |
| Evidence needed | Already built, or clearly buildable | A credible test |
| Share with customers? | Yes | Only as a direction |
| If it slips | A failure to explain | Information |

Trouble comes from mislabelling. A bet dressed as a commitment damages trust. A commitment treated as a bet damages customers.

### Capacity: the sum nobody does

A team of 10 has 120 person-weeks in a 12-week quarter. Before you plan anything new:

| | Person-weeks |
| --- | --- |
| Total | 120 |
| Running what exists (35%) | −42 |
| Commitments already made | −30 |
| **Left for new bets** | **48** |

Fewer than half. If your roadmap assumes 120, it was late before it started. As Day 11 warned, the first line grows with every launch, so put it on the page where leadership can see it.

### What goes first?

Three improvements are ready to build, and the team can do one at a time:

| | Value each week once live | Weeks to build | Value ÷ weeks |
| --- | --- | --- | --- |
| A | £3,000 | 10 | 300 |
| B | £1,200 | 2 | **600** |
| C | £2,400 | 6 | 400 |

Instinct says to start with A, the most valuable. But while A is being built, B and C wait, and every week of waiting costs money. That's the **cost of delay**: the value you lose for each week something isn't live.

| Order | B waits | C waits | A waits | Total cost of delay |
| --- | --- | --- | --- | --- |
| A, C, B | 18 weeks | 16 weeks | 10 weeks | **£90,000** |
| **B, C, A** | 2 weeks | 8 weeks | 18 weeks | **£75,600** |

The same three projects with the same team, and changing the *order* alone is worth £14,400. The rule is to do the highest **value per week of effort** first. It's Day 7's lesson again: earn the most from the scarce thing, which here is the team's time.

```python
def cost_of_delay(order: str, value: dict[str, float], weeks: dict[str, int]) -> float:
    clock, total = 0, 0.0
    for item in order:
        clock += weeks[item]
        total += value[item] * clock
    return total


value = {"A": 3000, "B": 1200, "C": 2400}
weeks = {"A": 10, "B": 2, "C": 6}
for order in ("ACB", "BCA"):
    print(order, f"{cost_of_delay(order, value, weeks):,.0f}")
```

Treat the formula as advice. It assumes that the values are known (they're ranges), that tasks are independent (they may not be), and that value is steady (Christmas features aren't). And it has a bias you must watch: it always prefers small, quick wins. Use it *within* a theme, and protect some capacity for the large, slow things that change your position.

## Where it breaks / what it is not (5 min)

**"Leadership wants dates and features. They'll never accept this."** They want *predictability*. Features and dates look predictable. Give them results, decision dates and a record of keeping your word, and most will come to prefer it. Start with one line of the roadmap.

**"Outcomes let teams off the hook."** The reverse. "We shipped it" is easy to claim. "Late repairs fell to 10%" can be checked by anybody.

**"We don't control the outcome."** Not entirely, which is why you choose a *product outcome* that the team can influence (Day 14) and set a guardrail. If the team can do nothing about it, you've picked the wrong level.

**"Now, next and later is an excuse for vagueness."** It is, if "Now" is vague. "Now" should be precise enough for somebody to be embarrassed by it.

**"Once a quarter is enough."** Review the *bets* every few weeks and the *outcomes* every quarter. If the outcomes change monthly, you don't have a direction.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "When will the AI assistant be finished?" | "End of Q2, hopefully." | "It'll be live with 20 customers on 1 April. On the 15th we'll know if it's good enough for everyone. If it is, full release is in May. If not, I'll bring you the alternative that day." |
| **Sales director:** "I need something to tell customers." | "Please don't share the roadmap." | "Tell them we're halving late repairs this year and they can join the trial. Don't promise photo analysis; we haven't chosen it yet. Here's a slide you can use." |
| **CFO:** "What am I getting for ten people?" | A list of 14 features. | "Three results, with a value on each. A third of the team keeps current products running. That share is rising, so I'd like to discuss retiring the old reports module." |
| **Board:** "You said photo analysis in Q2. Where is it?" | "It was deprioritised." | "We promised fewer wasted visits. A simpler fix got us from 8 to 5 per 100, so we didn't need it. That released six weeks, which we've put into approvals." |

**Three harder trade-offs**

1. **How much to keep back.** Fill the plan to 100% and the first surprise breaks it. AI brings a particular surprise, since a new model can make a planned feature trivial, or make last year's obsolete. Many leaders hold back 10–20%. Name it openly as reserve, because a hidden buffer looks like padding when it's found.
2. **When to break your own ordering.** A loyal customer, a rival's move or a tired team can all justify doing something out of turn. Do it knowingly: "This costs us about £14,000 of delay, and I think keeping the customer is worth that."
3. **Building for models that don't exist yet.** Should you build a workaround for a weakness that the next model may fix? Ask how much it's worth *until* then, and how easily it can be removed. If it pays back within a few months, build it. If it needs a year, wait and work on something models won't solve for you, such as access to data, workflow or trust.

**From taking orders to setting direction.** An outcome roadmap is the most practical tool you have for the shift you're making. While you own a list of features, anyone senior can add one. Once you own a *result* that leadership has agreed to, each request meets a fair question: "Will that get us to 10% faster than what we're doing?" You haven't refused anybody. You've given the conversation a judge.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Explain the taxi story in terms of roadmaps. Then name the two kinds of promise, and what you should promise a date for when quality is uncertain.

<details>
<summary>Hint</summary>

Turns or station? And what can you be sure of on 15 April?
</details>

<details>
<summary>Worked solution</summary>

A feature list is a set of turns: followed exactly, it can drive you into roadworks. An outcome is the station, which lets the team change route when it learns something. The two kinds are **commitments** (this, by then) and **bets** (we'll pursue this result and report). When quality is uncertain, promise the date of a *decision*: "On 15 April we'll know whether it's good enough."
</details>

**Exercise 2: Direct application.** Take your team's current roadmap, or last quarter's. Choose three items and rewrite each with an outcome, a guardrail, a current bet, a confidence level and a decision date. Then do the capacity sum. How many person-weeks are really free?

<details>
<summary>Hint</summary>

For each feature, ask, "If this worked, what number would move, and for whom?" If no number moves, you've learned something.
</details>

<details>
<summary>Worked solution</summary>

An example of one line:

- **Before:** "Launch AI meeting summaries, Q3."
- **After:** "Account managers find past commitments in under 2 minutes, now about 15. Guardrail: no confidential meeting is summarised without consent. Current bet: searchable summaries. Confidence: medium, from 6 interviews and no test. Decision date: 20 August, after 10 account managers have used it for three weeks."

Check yours:

- Could you reach the outcome *without* the feature? If not, it's an output in disguise.
- Would the guardrail stop you doing something tempting?
- Is there a result that would make you drop the bet on the decision date?
- On capacity: if more than 70% is free, ask your engineers. You've probably forgotten upkeep.
</details>

**Exercise 3: Stretch.** Four items are ready, for one team:

| | Value a week once live | Weeks |
| --- | --- | --- |
| P | £4,000 | 8 |
| Q | £900 | 1 |
| R | £2,000 | 5 |
| S | £1,500 | 6 |

(a) What order does value per week suggest? (b) S is a legal requirement due in week 9. What now? (c) A new model due in about three months may make R unnecessary. How does that affect your plan?

<details>
<summary>Hint</summary>

(b) S must *finish* by week 9. What fits around it? (c) How long would R be earning before it became pointless?
</details>

<details>
<summary>Worked solution</summary>

(a) Value ÷ weeks: Q 900, P 500, R 400, S 250. So **Q, P, R, S**, with S finishing in week 20.

(b) S takes 6 weeks, so it has to start by week 3. Only Q (1 week) fits in front of it: **Q, S, P, R**. S is a commitment, and commitments aren't ranked by value. But it's worth asking what the smallest version is that satisfies the law. If that takes 3 weeks, everything else moves up.

(c) After Q, S and P, R would start in week 15, which is after the new model may have arrived. So the delay costs you little, and waiting gives you information. Keep R last, and set a decision date: "In week 15 we'll check whether the new model covers it." If R came first and took 5 weeks, it would earn about £2,000 × 8 weeks = £16,000 before week 13. Whether that's worth it depends on what 5 weeks of the team could earn elsewhere: P would pay more.
</details>

**Exercise 4: Spaced callback (Days 14 and 5).** The CEO sends a message: "Saw a great demo. Put an AI voice agent on the Q2 roadmap." Write a reply of no more than 70 words that uses Day 14's three trays and ends with a decision, as on Day 5.

<details>
<summary>Hint</summary>

It's a solution. What problem, and what result? Then ask for something specific.
</details>

<details>
<summary>Worked solution</summary>

*"It looks promising. In Q2 we've committed to cutting late urgent repairs from 20% to 10%. A voice agent could help by taking details from tenants who phone. I'll compare it with our current approach, and bring you the numbers on Thursday. If it's faster, I'd propose moving arrival checks to Q3 to make room. Would you support that swap if the numbers hold?"*

It treats the idea as a candidate solution, links it to an agreed result, gives a date, names the trade, and asks for a decision. It doesn't say no, and it doesn't say yes.
</details>

**Transfer — apply it (all levels):**

> Write the one line you'd most like leadership to hold you to: *"By ______, ______ will go from ______ to ______, without ______ getting worse. We're currently trying ______, and on ______ we'll decide whether to continue."*

## Connect it back

You have results to aim for, an order to do things in, and dates for decisions. But look at those decision dates: "On 15 April we'll know if it's good enough." Good enough by what standard, and who says so? You've run evals for years. Tomorrow you'll turn them into something a board can sign.

**The question you can now answer:** what can you promise leadership when you honestly don't know if the AI will work?

## Suggested readings for today

**Required if you have 15 extra minutes:** Teresa Torres, *Continuous Discovery Habits* (2021), Chapter 3, "Focusing on Outcomes over Outputs". *You may have met it on Day 2 or Day 14. Read it now as a negotiation guide: how do teams and leaders agree on an outcome?*

**If you want the deep version:** Donald G. Reinertsen, *The Principles of Product Development Flow: Second Generation Lean Product Development* (Celeritas, 2009), on cost of delay and sequencing. *Dense and rewarding, it's the source of the "value per week" ordering idea, and explains when it fails.*

---

## Navigation

← **Previous:** [Day 18 — Rest & Synthesize I](../../03-discovery/days/day-18-rest-and-synthesize-1.md)  
→ **Next:** [Day 20 — Evals as Business Assurance](./day-20-evals-as-business-assurance.md)
