# Day 4 — The Menu With 200 Dishes

> **Today's one idea:** Direction means choosing what not to do.
> **Reading time:** ~50 min · **Prereqs:** Day 2
> **Primary source for today:** Rumelt, *Good Strategy/Bad Strategy* (2011), Chapter 1, "Good Strategy Is Unexpected"
> **Before you start:** Without looking, explain why a better forecast is worth nothing to Ben, the man whose umbrella never leaves his bag.

## The hook (2–4 min)

You sit down in a restaurant and open the menu. Two hundred dishes: sushi, lasagne, tacos, a full English breakfast, and "Chef's Curry (Ask)".

Are you reassured? Most of us quietly close the menu. We know what 200 dishes means: a big freezer, a tired kitchen and nothing done well.

Now ask the owner how it happened. Nobody planned it. A regular asked for tacos. A supplier had cheap salmon. The owner's cousin loves lasagne. **Every single addition was sensible.** The menu as a whole is a disaster.

Now picture your AI roadmap.

## Building the intuition (10–15 min)

Why does adding good things make the whole worse? Start with simple arithmetic.

A team has four projects. Each takes three months if the team works on nothing else. Compare two ways of running them.

| Project | One at a time: finishes | All at once: finishes |
| --- | --- | --- |
| 1 | Month 3 | About month 12 |
| 2 | Month 6 | About month 12 |
| 3 | Month 9 | About month 12 |
| 4 | Month 12 | About month 12 |
| **Average** | **Month 7.5** | **Month 12** |

Same team, same work, same total effort. Doing everything at once means customers wait until month 12 for *anything*, and that's before counting the cost of switching between projects.

There's a second benefit, and it's bigger. If you go one at a time, you learn something in month 3. Perhaps project 1 shows that project 3 is pointless. The team doing everything at once finds out after it has paid for everything.

**Now a real-sounding meeting.** An invented company sells booking software to dental clinics. Its AI ideas:

1. Predict which patients will miss appointments
2. Draft clinical notes
3. Answer patient phone calls
4. Analyse X-rays
5. Give managers a "chat with your data" assistant

The leadership team publishes its AI strategy:

> *"We will use AI to delight patients, empower staff and drive efficiency across the entire clinic journey."*

Which of the five ideas does that sentence rule out? None. It's a 200-dish menu in one line.

Compare:

> *"For small clinics, we will use AI to keep the appointment book full. We will not build clinical AI, even though customers ask for it, because it needs medical approval and expertise we don't have, and our advantage is in scheduling."*

Now you know what to do on Monday. Ideas 1 and 3 may stay, since missed appointments and unanswered calls both leave empty chairs. Ideas 2 and 4 are out. Idea 5 has to show how it fills chairs, or wait.

The second statement might turn out to be wrong. That is a strength: **it says enough to be wrong.** The first can never be wrong because it never says anything.

## The formal picture (10–15 min)

A **focus statement** has four parts:

> *For **[a specific customer]**, we will solve **[one problem]** by **[an approach that uses our strengths]**. We will not **[an attractive alternative]**, because **[reason]**.*

The last part does the work. Two tests tell you whether you've actually chosen:

**1. The opposite test.** Could a sensible competitor choose the opposite?

| Statement | Opposite | A choice? |
| --- | --- | --- |
| "We will build high-quality AI" | "We will build poor AI" | No, nobody would choose that |
| "We will serve small clinics" | "We will serve hospital groups" | Yes, a rival could thrive on it |
| "We will put customers first" | "We will ignore customers" | No |
| "We will not build clinical AI" | "We will lead in clinical AI" | Yes |

**2. The pain test.** Does the "not" disappoint someone real? If nobody is annoyed, you've only rejected things that no one wanted.

A good "no" is also specific about time and conditions:

```mermaid
flowchart TD
    I["New idea"] --> Q1{"Solves the chosen problem<br/>for the chosen customer?"}
    Q1 -- "No" --> N["Not now<br/>record the reason and<br/>what would change our mind"]
    Q1 -- "Yes" --> Q2{"Better than what<br/>we'd have to stop?"}
    Q2 -- "No" --> N
    Q2 -- "Yes" --> S["Start it, and name<br/>what stops"]
    classDef yes fill:#dcfce7,stroke:#166534,color:#14532d
    classDef no fill:#fee2e2,stroke:#991b1b,color:#7f1d1d
    class S yes
    class N no
```

The second question is the one organisations skip. A team at full capacity can't add anything. It can only **swap**.

Rumelt's fuller account of strategy has three parts: a diagnosis, a guiding policy and coherent action. We'll build that on Day 25. For now, hold on to the piece that everything else depends on: a policy that rules nothing out guides nothing.

## Where it breaks / what it is not (3–5 min)

**"Saying no means being negative."** You are protecting a yes. "No" alone sounds like obstruction. "If we do this, X slips to autumn; is it worth that?" sounds like leadership.

**"We're small, so we must stay flexible."** Smaller teams have less capacity to spread, so focus matters more. You can change direction every quarter and still have only one direction at a time.

**"We need to try many things to learn."** Yes, with small, cheap tests. Running ten one-week experiments is exploring. Funding ten half-staffed products is a 200-dish menu. Day 29 covers how to hold several bets sensibly.

**"I don't have the authority to say no."** Perhaps not. But you can make the trade-off visible: list what's in progress, show what would slip, and recommend. Many "priorities" survive only because nobody has written down what they cost.

## At the executive table (10 min)

| They say | A weak reply | A stronger reply |
| --- | --- | --- |
| **CEO:** "Can we add this one? It's small." | "We'll fit it in." | "We can. It takes three weeks and moves the booking release from May to June. Do you want the swap?" |
| **Board:** "What's our AI strategy?" | "To be AI-first across the business." | "To keep small clinics' appointment books full. We've turned down clinical AI, which a rival does better, and I can tell you what would make us reconsider." |

**Focus across a portfolio.** As a CAIO you'll need several bets, so focus means *proportions*, not a single project. Decide in advance how much goes to improving what earns money now, how much to the next product, and how much to exploration. Publish the split. When someone brings a new idea, the question becomes "Which pot, and what does it replace?" That's a much calmer conversation than "yes or no".

**Watch for the quiet yes.** Few leaders openly approve a 200-dish menu. It grows through half-commitments: "keep an eye on it", "do a quick prototype", "just support the partner". Each takes a slice of your best people. Once a quarter, list everything that takes more than a day a week of anyone's time, official or not. Then stop something in public. Teams believe the strategy the first time they see it cost you something.

## Try it yourself (10–15 min)

**Exercise 1: Retrieval.** Close the page. State today's idea. Then recall the opposite test and apply it to "We will be a data-driven company".

<details>
<summary>Hint</summary>

What would a rival have to say to choose the reverse?
</details>

<details>
<summary>Worked solution</summary>

Direction means choosing what not to do. The opposite test asks whether a sensible competitor could choose the reverse. The opposite here is "we will ignore data", which nobody would choose, so it's a slogan and not a choice. A real version might be: "We will let the model set prices without manual approval." Plenty of sensible companies would refuse.
</details>

**Exercise 2: Direct application.** Take the AI product or portfolio you actually work on. Write its focus statement with all four parts. Then name the person most likely to object to the "not", and write the two sentences you'd say to them.

<details>
<summary>Hint</summary>

If the "not" comes easily, it's probably not attractive enough. Pick something a real colleague or customer has asked for.
</details>

<details>
<summary>Worked solution</summary>

There's no single answer, so check yours against this example:

> *For independent opticians, we will reduce unsold stock by predicting demand by frame style, using the sales history we already hold. We will not build a customer chatbot, because it uses none of that history and three rivals already offer one.*

To a sales director who wants the chatbot: "I know it would help in demos. If we build it this quarter, the stock product slips past the buying season, and that's the one we can win with. If we lose three deals in a row over it, I'll reopen the decision."

Check that yours has: a customer narrow enough to exclude somebody, a problem rather than a technology, a "not" that hurts, and a condition that would change your mind.
</details>

**Exercise 3: Stretch.** A customer who provides 25% of your revenue demands a feature on your "not" list and hints that they may leave. Does a good strategy mean refusing? Set out how you'd decide.

<details>
<summary>Hint</summary>

Bring in Day 2. What problem is behind the demand? Also ask what this situation tells you about your business.
</details>

<details>
<summary>Worked solution</summary>

Not automatically. Focus is a policy, not a vow. Work through it:

1. **Find the problem behind the request** (Day 2). The feature may be their guess at a solution, and something you already offer might do.
2. **Price the swap.** What slips, for how long, and what is it worth, compared with the revenue at risk?
3. **Look for a third option:** a partner's product, a paid one-off, or an integration.
4. **If you say yes, say it honestly:** "This is an exception to protect revenue", with an end date. Don't rewrite the strategy to make the exception look planned.

There's a deeper finding too. Depending on one customer for 25% of revenue means they partly set your direction already. That belongs in front of leadership whatever you decide.
</details>

**Exercise 4: Spaced callback (Day 3).** Yesterday's idea was that a prediction has value only if it changes a decision. Apply the same test to a strategy document. How would you find out whether last year's AI strategy was worth anything?

<details>
<summary>Hint</summary>

What would Ben do with a strategy document?
</details>

<details>
<summary>Worked solution</summary>

Look for a decision that went differently because of it: a project stopped, a request refused, people moved from one thing to another. If every project would have happened anyway, the strategy was Ben's forecast: perhaps accurate, but worth nothing.

A practical check is to ask three team leads, "What did you say no to because of the strategy?" Blank faces are your answer.
</details>

**Transfer — apply it (all levels):**

> List everything your team is working on now. Write one sentence: *"If we could finish only one of these this quarter it would be ______, because ______, and the first thing I'd pause is ______."* Notice how it feels to write the last blank. That discomfort is what choosing feels like.

## Connect it back

You now have four questions. What does the meter say? How big is the ceiling? What will change? What are we not doing? They're enough to form a view about almost any AI proposal. But a view that stays in your head changes nothing, and by Day 3's logic it has no value. Tomorrow we turn it into something leadership can act on.

**The question you can now answer:** how can a roadmap made entirely of good ideas be a bad roadmap?

## Suggested readings for today

**Required if you have 15 extra minutes:** Rumelt, *Good Strategy/Bad Strategy* (2011), Chapter 1, "Good Strategy Is Unexpected". *Look for the account of Apple's recovery in the late 1990s, a well-known case of simplifying by cutting.*

**If you want the deep version:** the same book, Chapter 3, "Bad Strategy". *Its signs of bad strategy, including fluff and mistaking goals for strategy, make a sharp checklist for any AI strategy document, including your own.*

---

## Navigation

← **Previous:** [Day 3 — The Forecast and the Umbrella](./day-03-forecast-and-umbrella.md)  
→ **Next:** [Day 5 — Weather Report or Flight Plan?](./day-05-weather-report-or-flight-plan.md)
