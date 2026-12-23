# Day 15 — The Cheapest Way to Be Wrong

> **Today's one idea:** Test the riskiest assumption before building the product.
> **Reading time:** ~55 min · **Prereqs:** Day 12, Day 14
> **Primary source for today:** Torres, *Continuous Discovery Habits* (2021), Chapters 9 and 10, "Identifying Hidden Assumptions" and "Testing Assumptions, Not Ideas"
> **Before you start:** Without looking, give the test that catches a solution disguised as a problem.

## The hook (2–4 min)

You need to cross a frozen lake. How do you find out if the ice will hold?

You could walk to the middle. It's a thorough test, with realistic conditions and very clear results.

Or you could stand on the bank and tap the ice ahead of you with a long stick. Tap, step, tap, step. If it cracks, you've lost nothing but a dry sock.

Nobody chooses the first method on a lake. Companies choose it all the time: build the whole product, launch it, and find out in the middle whether the ice was thick enough.

## Building the intuition (10–15 min)

The property-management team likes one idea: an assistant that replies to vague repair requests and **asks the tenant follow-up questions**. It would cost £80,000 to build.

Before anyone writes code, list what has to be true for it to work:

1. Tenants will reply to an automated question.
2. Their answers will be good enough to judge urgency.
3. The model can ask sensible questions.
4. Managers will trust the resulting ranking.
5. It will cost pennies per request.
6. Nobody will be put in danger, for example by someone answering a chatbot while gas is leaking.

The engineers, naturally, want to start with number 3. It's interesting, and it's theirs. But how worried are you, really? Models are good at asking questions. You have plenty of evidence.

Look at number 1. If tenants don't reply, *everything* fails, however brilliant the questions are. And what evidence do you have? None. You've simply been assuming it.

**That's the ice to tap.** And you don't need an AI to do it.

For two weeks, one colleague handles 30 vague requests. When one arrives, they send a follow-up question from an address called "Repairs Assistant" and see what comes back. (The message says that a member of staff may read the reply, so nobody is misled.)

- Cost: about **£1,500** of somebody's time
- Duration: two weeks, and a bit longer to set up and write up
- Decision rule, **written beforehand**: *"If at least 18 of 30 tenants send useful details within four hours, we go on to the next test. If fewer than 12 do, we drop the idea. In between, we change the message and try once more."*

What if only 6 of 30 reply? You've just saved £78,500, and it feels like failure for about an hour.

## The formal picture (15–20 min)

### Five kinds of assumption

Torres sorts assumptions into five types. Use them as a checklist, because teams list the kinds they're comfortable with and forget the rest:

| Type | The question | In the example |
| --- | --- | --- |
| **Desirability** | Do people want it, and will they do their part? | Tenants reply |
| **Viability** | Does it work for our business? | Pennies per request |
| **Feasibility** | Can we build it? | Sensible questions |
| **Usability** | Can people manage to use it? | Managers read the ranking correctly |
| **Ethical** | Could it cause harm? | The gas leak |

### Choosing which to test

Put each on two axes: how badly the idea fails if it's wrong, and how much evidence you already have.

```mermaid
quadrantChart
    title Which assumption first?
    x-axis "Strong evidence" --> "No evidence"
    y-axis "Minor if wrong" --> "Fatal if wrong"
    quadrant-1 "Test now"
    quadrant-2 "Watch"
    quadrant-3 "Ignore"
    quadrant-4 "Later"
    "Tenants reply": [0.88, 0.92]
    "No one is endangered": [0.62, 0.95]
    "Answers are useful": [0.75, 0.8]
    "Managers trust it": [0.6, 0.62]
    "Good questions": [0.2, 0.75]
    "Cost per request": [0.3, 0.4]
```

This is Day 12's tornado drawn for beliefs you can't yet put numbers on. "Fatal if wrong" is the swing, and "no evidence" is the width of the range.

Ethical and safety assumptions follow a different rule. They aren't traded off against cost. "No one is endangered" needs a design answer (emergencies are detected first and sent to a person) *before* any test involves real tenants, including the cheap one.

### Anatomy of a good test

| Part | Example |
| --- | --- |
| **Assumption** | Tenants will send useful details when asked |
| **Smallest test** | A person sends follow-ups to 30 real vague requests |
| **Measure** | Useful reply within 4 hours, as judged by a manager |
| **Threshold** | 18 or more: continue. Under 12: drop. Between: revise once |
| **Decision and owner** | Whether to fund the next test; the product lead decides |

The threshold is the part people skip, and it matters most. After the results are in, almost any number can be explained as encouraging. **Write it down first and send it to somebody.**

### A menu of cheap tests

| Test | What it can tell you | What it can't |
| --- | --- | --- |
| **Look at existing data** | How often something happens | How people would react to something new |
| **Person plays the AI** (concierge, or "Wizard of Oz") | Whether the result is wanted | Whether a machine can produce it, or what it costs |
| **Model on past cases** | Quality on real inputs | Whether anyone will use it |
| **Clickable mock-up** | Whether people understand it | Whether they'd come back |
| **Ask for a commitment** | Whether they're serious | Whether they'd be satisfied |

Each answers one question. A test that seems to answer all of them is called "the product", and it costs £80,000.

### What a test is worth

Suppose your honest view is a **60%** chance that the idea fails. Compare the options:

- **Build straight away:** a 60% chance of wasting £80,000, an expected waste of **£48,000**.
- **Test first:** £1,500, plus a delay.

A perfect test would be worth nearly £48,000. Real tests aren't perfect, since they can mislead in either direction, but there's a great deal of room between £1,500 and £48,000.

### How far can you trust 30 cases?

Imagine that the true reply rate is 60%, right on your threshold. You'd still get fewer than 18 out of 30 about **42%** of the time, by luck alone. If the true rate is 70%, you'd pass about 92% of the time. If it's 40%, you'd pass only about 2% of the time.

```python
from math import comb


def chance_of_passing(true_rate: float, needed: int = 18, n: int = 30) -> float:
    return sum(
        comb(n, k) * true_rate**k * (1 - true_rate) ** (n - k)
        for k in range(needed, n + 1)
    )


for rate in (0.4, 0.5, 0.6, 0.7):
    print(f"True rate {rate:.0%}: passes {chance_of_passing(rate):.0%} of the time")
```

So a small test is excellent at telling 40% from 70%, and hopeless at telling 57% from 62%. That's fine. You're tapping the ice, not surveying the lake. It also explains the middle band in the decision rule: near the threshold, admit that you don't know.

## Where it breaks / what it is not (5 min)

**"A pilot is a test."** Only if somebody would act on a bad result. Most pilots have no threshold, no end date and no one with permission to stop them. They're launches with a modest name.

**"Test everything."** Tests cost time. If an assumption is well supported, or if being wrong is cheap to fix, just build. Testing can become a comfortable way of never committing.

**"The test passed, so the idea works."** One assumption survived. Tenants reply; now find out whether their answers help. Confidence is earned a step at a time.

**"People were nice about the prototype."** That's rung 0 from [Day 13](day-13-ask-about-last-tuesday.md). Measure what they *did*.

**"We can pretend it's AI and see what happens."** Be careful. In a Wizard of Oz test, people may tell a machine things they wouldn't tell a person. Say that staff may read messages, follow your privacy rules, and never fake something people will rely on for safety.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "Why aren't we building yet?" | "We're still in discovery." | "One thing could kill this: whether tenants reply. We'll know in two weeks, for £1,500. If they do, we start building on the 14th." |
| **CFO:** "So half your ideas fail?" | "That's innovation." | "More than half. That's why each gets £1,500 before it gets £80,000. Last quarter we dropped three for under £6,000 in all." |
| **Sales:** "A competitor will get there first." | "Quality matters more." | "Perhaps. Two weeks is our delay. If they've built it without checking whether tenants reply, I'd be glad for them to go first." |
| **Board:** "The pilot's going well. Why not scale?" | "Yes, let's accelerate." | "It passed on usefulness. We haven't yet tested cost at volume, or safety in emergencies. I want both before we go beyond 500 flats." |

**When *not* to test.** This is where judgement shows. Skip the test and build when:

1. **Building is nearly as cheap as testing.** With modern AI tools, a rough working version may take three days. Then the build *is* the test, provided you're truly willing to throw it away.
2. **You're already confident,** and delay is expensive. Exercise 4 puts numbers on this.
3. **The decision can easily be reversed.** Change the button. If it's worse, change it back.

Save the heavy process for choices that are expensive *and* hard to undo.

**The culture you set.** Teams test honestly only if a negative result is safe. If people who disprove ideas are quietly passed over, every test will soon be a success and you'll know nothing. So celebrate a well-run stop in public, with the amount saved. What you applaud matters more than what you write in the process document.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Explain why the team shouldn't start with the model's questions, even though that's the technical heart of the idea. Then name the five parts of a good test.

<details>
<summary>Hint</summary>

Fatal, and without evidence. Then: what goes in writing before you begin?
</details>

<details>
<summary>Worked solution</summary>

There's already good evidence that models can ask sensible questions, so testing it would teach you little. Whether tenants reply is fatal if wrong and has no evidence behind it, which makes it the riskiest assumption. A test needs an assumption, the smallest test, a measure, a threshold, and a decision with an owner. If you forgot the threshold, you've designed a demonstration.
</details>

**Exercise 2: Direct application.** Choose a solution from yesterday's map. List at least one assumption of each of the five types, mark the riskiest, and design a test costing less than two weeks and £2,000, with a written threshold. Send the threshold to a colleague before you start.

If you need an example: a chain of gyms wants an AI coach that messages members who haven't visited for three weeks.

<details>
<summary>Hint</summary>

For the gyms: what must members *do*, and what could you send tomorrow without building anything?
</details>

<details>
<summary>Worked solution</summary>

For the gyms:

- **Desirability:** lapsed members come back when messaged *(riskiest: fatal, and unproven)*
- **Viability:** a returning member is worth more than the messages cost
- **Feasibility:** the model writes suitable, personal messages
- **Usability:** members can reply or stop easily
- **Ethical:** nobody is shamed about their body or pushed to train when ill

**Test:** pick 200 lapsed members at random. Staff write personal messages to 100 and leave 100 alone. Measure visits within 14 days. **Threshold:** at least 10 more visitors in the messaged group than in the other. Fewer than 4 more: drop it.

The untouched 100 are the important part. Some lapsed members come back anyway, as Day 9 warned. If your own test has nothing to compare with, ask what would have happened without you.
</details>

**Exercise 3: Stretch.** The tenant test comes back with 15 useful replies out of 30. The threshold was 18. The product lead says, "Fifty percent is great for a first attempt! Let's build." The finance partner says, "It failed. Stop." You're in charge. What do you say?

<details>
<summary>Hint</summary>

What did you agree would happen between 12 and 18? And how much luck is there in 15 out of 30?
</details>

<details>
<summary>Worked solution</summary>

Both are breaking the agreement. You said that a result between 12 and 18 means **revise once and retest**, so do that.

There's good reason for it, too. If the true rate were 60%, a result of 15 or fewer would still turn up about 18% of the time. So 15 doesn't rule out a good idea, and it certainly doesn't confirm one.

Then use what you learned. Who didn't reply? If the silent ones got their question at 11pm, or in long paragraphs, change that. Read the 15 answers as well: were they useful enough to alter any decisions?

You might say: "We agreed the rule before we saw the number, and I'd like us to keep it. We'll change the message, run 30 more, and decide on the 28th. If we're under 18 again, we stop." Keeping to the rule when it's inconvenient is how a team learns that the rules are real.
</details>

**Exercise 4: Spaced callback (Days 10 and 1).** A director objects: "Six weeks of testing is six weeks of lost benefit." The product would cost £80,000 and, if it works, bring in £10,000 a month. The test costs £1,500. (a) With a 60% chance of failure, is testing worth the delay? (b) And with a 5% chance? (c) What does a person playing the AI fail to tell you about the meter?

<details>
<summary>Hint</summary>

Delay costs you something only if the product works. Treat the lost benefit as gone for good.
</details>

<details>
<summary>Worked solution</summary>

Six weeks is about 1.5 months, or £15,000 of benefit if the product works. Assume that the test gives the right answer.

(a) **Cost of testing:** £1,500 + 40% × £15,000 = **£7,500**. **Benefit:** 60% × £80,000 = **£48,000** of waste avoided. Test.

(b) **Cost:** £1,500 + 95% × £15,000 = **£15,750**. **Benefit:** 5% × £80,000 = **£4,000**. Don't test. The director is right, *if* you're really 95% sure. Ask what that confidence rests on.

(c) The person hides the running cost. You learn that tenants reply, but not how many model calls each conversation takes, or what heavy use would cost. While the test runs, count the messages per request, then multiply by an estimated cost per message. Every test should send back at least one number for the financial model.
</details>

**Transfer — apply it (all levels):**

> Think of something your team is building now. Write: *"This fails completely if ______ isn't true. Our evidence for it is ______. By ______ we could find out for about £______, and we'd stop if ______."* If you can't imagine a result that would make you stop, it isn't a test yet.

## Connect it back

You can now go from a customer's story to a map, to a risky belief, to a cheap answer. Each step leaves you with better evidence, and none of it is yet in the form that leadership can use. An interview, a count of 200 requests and a test of 30 tenants don't fund a project. Tomorrow you'll learn the skill this course is built around: turning evidence like that into money, without fooling anybody, yourself included.

**The question you can now answer:** what's the difference between a pilot and a test?

## Suggested readings for today

**Required if you have 15 extra minutes:** Teresa Torres, *Continuous Discovery Habits* (2021), Chapter 10, "Testing Assumptions, Not Ideas". *It shows how to break an idea into small tests, and why to compare several ideas at once and not fall for just one.*

**If you want the deep version:**

- The same book, Chapter 9, "Identifying Hidden Assumptions". *It gives you more ways to find the beliefs you didn't know you were relying on.*
- Hubbard, *How to Measure Anything* (3rd ed., 2014), Chapter 7. *Reread the part on expected loss. Today's £48,000 is the same idea.*

---

## Navigation

← **Previous:** [Day 14 — Mapping the Opportunity](./day-14-mapping-the-opportunity.md)  
→ **Next:** [Day 16 — From Quotes to Numbers](./day-16-from-quotes-to-numbers.md)
