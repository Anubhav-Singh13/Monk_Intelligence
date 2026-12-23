# Day 25 — Diagnosis Before Ambition

> **Today's one idea:** Good strategy links a diagnosis, guiding policy and coherent actions.
> **Reading time:** ~65 min · **Prereqs:** Day 4, Day 19
> **Primary source for today:** Rumelt, *Good Strategy/Bad Strategy* (2011), Chapter 5, "The Kernel of Good Strategy"
> **Before you start:** Without looking, explain why asking for £5,000 and a signature made the pilot programme more profitable.

## The hook (2–4 min)

A man limps into a clinic. "Doctor, my goal is to run a marathon."

"Wonderful!" says the first doctor. "Your target is 42 kilometres. Your values are courage and persistence. Here's a poster."

The second doctor looks at his foot. "You have a stress fracture. That's why the running isn't working. We'll take the weight off it for six weeks. So: no running, swim instead, and build up your calf muscles. You could race in the spring."

The first has given him an ambition. The second has given him a **strategy**: what's wrong, an approach that follows from it, and actions that fit together. Notice that the second doctor said much less about marathons.

Now recall the last AI strategy you read. Was there a foot in it anywhere, or only the poster?

## Building the intuition (15 min)

Meet the company we'll follow for the rest of this module. **Harbour Learning** (invented) sells online compliance training, such as food safety and safe lifting, to other businesses. Revenue is £10 million, and it's been flat for two years.

Its board approves an AI strategy:

> *"Harbour will become the AI-first leader in workplace learning. We will use AI to double our course library, personalise every learner's journey, automate content creation, launch an AI tutor, and grow revenue by 40% in three years."*

It sounds energetic. Apply Day 4's opposite test and most of it dissolves. But something worse is wrong: **it never says why revenue is flat.** So nobody can tell whether doubling the library would help.

A new Head of AI Product spends five weeks looking at the foot. She finds:

1. Competitors now produce a decent food-safety course in a day, using AI. Course prices fell 30% in two years.
2. In 14 interviews, not one customer mentioned wanting *more* courses.
3. What they did talk about was **audits**. "The inspector asked how I *know* they can do it. I had a list of people who'd clicked 'Next' forty times."
4. Among customers who use Harbour's training records in audits, **94%** renew. Among the rest, **71%** do.

Now a picture forms. Try to finish the sentence yourself: "Revenue is flat because…"

> *…we sell content, which AI is making almost free, while customers actually need **proof that people are competent**, which nobody provides well.*

Everything changes with that sentence. Doubling the library with AI would mean making more of the thing that's losing its value, faster. The strategy the board approved would speed up the decline.

And a different path appears, almost by itself: stop competing on content, and become the company that can *prove* someone is competent.

## The formal picture (20–25 min)

Rumelt calls the core of a strategy its **kernel**. It has three parts:

| Part | The question | Harbour |
| --- | --- | --- |
| **Diagnosis** | What's really going on here? | AI makes content cheap, while proof of competence is scarce and tied to renewal |
| **Guiding policy** | What approach will we take, and what does it rule out? | Compete on proof, not on content |
| **Coherent actions** | What will we do, and how do the steps help each other? | See below |

### Diagnosis: simplify, honestly

A diagnosis picks out, from a thousand facts, the one or two that explain the rest. It's a judgement, and it can be wrong. Test it four ways:

1. **Does it explain the awkward facts?** Including the ones that don't suit you?
2. **Does it suggest what to do?** "The market is challenging" suggests nothing.
3. **Would someone disagree?** If not, it's a commonplace.
4. **What would prove it wrong?**

Harbour's has a weak spot, and Day 9 tells you where. The 94% against 71% might mean that audit records *cause* renewal. Or perhaps well-organised customers both keep records and renew. The Head of AI Product says so openly, and plans a test: offer audit support to a random half of customers due for renewal next quarter.

### Two questions that make it an *AI* strategy

New technology changes prices. So ask:

> **What is AI making cheap, for everybody, us included?** Don't build your future on that.
>
> **What becomes scarce or more valuable as a result?** Move towards that.

| Industry | Getting cheap | Getting scarce |
| --- | --- | --- |
| Training | Content | Proof of competence |
| Law | First drafts | Judgement, and someone to stand behind it |
| Software | Code | Knowing what to build; being trusted with data |
| Media | Articles | Original reporting; a trusted name |

When one thing gets cheap, whatever is used *alongside* it often gains value. Many AI strategies pour money into the left-hand column because that's where the exciting demos are.

### Guiding policy: a direction with walls

"Compete on proof, not on content" passes the opposite test, since a rival could sensibly choose to be the cheapest content library. It settles arguments that haven't happened yet. "Should we translate the library into nine languages?" Not unless it helps with proof.

### Coherent actions: do they help each other?

| Action | How it supports the others |
| --- | --- |
| **1. Freeze the course library.** Move £600,000 of the £900,000 content budget | Pays for 2 and 4 |
| **2. Build an AI role-play assessment** that shows whether someone can *do* it | Produces the proof that 3 and 4 sell |
| **3. Charge per certified worker,** and not per course | Ties income to proof; protects it as course prices fall |
| **4. Work with two auditors** so that they accept the results | Makes the proof worth something; hard to copy |

```mermaid
flowchart TD
    D["DIAGNOSIS<br/>Content is getting cheap,<br/>proof is scarce"] --> G["GUIDING POLICY<br/>Compete on proof,<br/>not on content"]
    G --> A1["1. Freeze library<br/>frees 600k"]
    G --> A2["2. Role-play<br/>assessment"]
    G --> A3["3. Price per<br/>certified worker"]
    G --> A4["4. Auditor<br/>partnerships"]
    A1 -->|"funds"| A2
    A1 -->|"funds"| A4
    A2 -->|"evidence for"| A4
    A4 -->|"gives value to"| A3
    A2 -->|"gives a unit for"| A3
    classDef d fill:#fef3c7,stroke:#92400e,color:#78350f
    classDef g fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef a fill:#dcfce7,stroke:#166534,color:#14532d
    class D d
    class G g
    class A1,A2,A3,A4 a
```

Now do what the board's original list couldn't survive: **remove one action and see what suffers.** Without the auditors, the proof has no value. Without the assessment, there's nothing to show the auditors. Without the freeze, there's no money. They're one plan. In the original, you could delete any item and nobody would notice.

Only *one* of the four actions is an AI project. That's normal. An AI strategy is a **business strategy that takes AI seriously**. If all your actions are models, you've probably written a project list.

### Where the 40% went

Ambitions aren't banned. "Grow by 40%" can be a *result* that you check against. But set it after the diagnosis: 40% from what, and why would that happen? Harbour's new version: "If certified-worker pricing holds with 30% of customers by next December, we'll have replaced the revenue we're losing on content. If it doesn't, the diagnosis is wrong."

## Where it breaks / what it is not (5 min)

**"Our strategy is to be AI-first."** That's a technology preference. First at what, for whom, and why would you win?

**"We need a vision before a diagnosis."** A vision is fine for deciding which problems you care about. It can't tell you what stands in the way.

**"A SWOT analysis is a diagnosis."** A list of strengths and weaknesses is raw material. The diagnosis is the sentence that says which *one* matters most and why.

**"With AI moving so fast, strategy is pointless."** Tactics age quickly; good diagnoses don't. "Content is getting cheap" will be truer next year, whichever model leads. If your strategy names a model version, it's a plan.

**"Good strategies are complicated."** The analysis may be. The strategy should fit on a page, and an engineer should be able to use it on a Tuesday to turn down a request.

## At the executive table (10–15 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "Where's the ambition? Our rivals say they're AI-first." | "We can make the language bolder." | "It's ambitious enough to stop making the thing that built this company. Our rivals are using AI to produce more of what's losing value. I'd like to be the company that customers' auditors trust." |
| **CFO:** "You want to cut the content budget by two-thirds?" | "It's a strategic reallocation." | "Prices for content have fallen 30%, and nobody we spoke to wants more of it. I'm moving £600,000 to the part of the product linked to renewals. If the test in Q1 shows no link, I'll come back to you before spending the second half." |
| **Head of content:** "You're saying my team is worthless." | "No, no, you're very important." | "I'm saying the market is paying less for courses. Your people know what good practice looks like, and the assessment can't be built without that. I want them designing it. It's a different job, and I know that's hard." |
| **Board:** "How sure are you?" | "Very confident." | "Sure that content is losing value: we can see it in the prices. Fairly sure that proof is what customers need. Not yet sure that they'll pay per certified worker. That's the first thing we'll test." |

**Three harder trade-offs**

1. **The diagnosis that offends.** A true diagnosis often says that something people are proud of is no longer an advantage. That's why strategies come out vague: everyone can sign vagueness. Test yours on the person it hurts most, privately and first. They'll either find the flaw, or start to accept it.
2. **When to act before you're sure.** By the time the evidence is complete, the opportunity has usually gone. Use Day 12: which parts of the diagnosis would change the decision if they were wrong? Test those. Start the actions that make sense either way. Freezing a library that nobody asked to grow is one.
3. **The strategy you have, against the one on paper.** Look at last quarter's calendar and budget. If 80% went on content, content *is* the strategy, whatever the slides say. A new strategy is real when money and people move. Until then it's literature.

**Taking the role.** This is the page where the course's goal comes into view. You can't set direction by asking for permission to set direction. You do it by offering a diagnosis so clear that people begin to use your sentence. When the CEO says "We're in the proof business" in a meeting and has forgotten where it came from, you've done it.

## Try it yourself (20 min)

**Exercise 1: Retrieval.** Close the page. Name the three parts of the kernel. Give Harbour's version of each. Then state the two questions that make it an AI strategy.

<details>
<summary>Hint</summary>

The foot, the approach, the steps. Then: cheap and scarce.
</details>

<details>
<summary>Worked solution</summary>

**Diagnosis:** AI is making content cheap, while proof of competence is scarce and linked with renewal. **Guiding policy:** compete on proof, not on content. **Coherent actions:** freeze the library, build the assessment, price per certified worker, work with auditors; each one supports the others. The two questions: what is AI making cheap for everybody, and what becomes scarce or more valuable as a result? If you began with "grow by 40%", you gave the ambition. That's the marathon, not the foot.
</details>

**Exercise 2: Direct application.** Write a strategy for your own company, or your product area, in under 150 words: diagnosis, guiding policy, three or four actions. Then test it: (a) delete each action, and see whether the others suffer; (b) name one thing you're doing today that it rules out; (c) name the fact that would prove the diagnosis wrong.

<details>
<summary>Hint</summary>

Start with a stubborn fact that everybody knows and nobody discusses. Then write "because" after it, three times.
</details>

<details>
<summary>Worked solution</summary>

Compare it with this example for an invented regional parcel firm:

> **Diagnosis:** We're losing business customers although our prices match. They aren't leaving over speed. Their staff spend hours answering "Where's my parcel?", because our tracking is vague. AI route planning, which we'd planned to invest in, is becoming standard in everyone's software.
> **Policy:** Win by removing our customers' delivery queries, not by being fastest.
> **Actions:** (1) Buy route planning, don't build it. (2) Move that team to accurate arrival times. (3) Answer recipients' questions directly, under the customer's own name. (4) Give each customer a monthly count of the queries we prevented.

Tests: (a) without 2, action 3 gives wrong answers, and without 4 nobody sees the value. (b) It rules out the in-house routing project. (c) If customers who receive few queries leave just as often, the diagnosis is wrong.

If your diagnosis contains the word "leverage", start again.
</details>

**Exercise 3: Stretch.** Six months in, Harbour's test shows that audit support raises renewals only from 71% to 75%, and not to 94%. The CEO asks, "So was the strategy wrong?" What do you conclude, and what do you change?

<details>
<summary>Hint</summary>

Which sentence of the diagnosis did the test touch? Which ones did it leave alone?
</details>

<details>
<summary>Worked solution</summary>

Most of the 23-point gap was about *who* those customers were, and not what audit support did. It's the volunteer effect from Day 9. The true effect looks like about 4 points.

Take the diagnosis apart:

- "Content is getting cheap": **untouched**, and still visible in the prices.
- "Customers need proof for audits": still supported by the interviews.
- "Proof drives renewal": **much weaker than we thought.**

So don't return to making content. But the benefit of *renewals* can't carry the case alone. Check whether 4 points pays: on £10 million of revenue, if 70% of customers don't use audit support today, that's roughly £280,000 a year. That's useful, and it isn't transforming.

What to change: test the other claim, that customers will *pay* for certification, before spending the second half of the £600,000. And look at the 94% group: well-organised customers may be the segment to sell to, even if you can't create more of them.

To the CEO: "The direction holds, and one of its supports is weaker than I told you. Here's what I'm testing next, and what would make me change course." You said on day one what would prove you wrong. That's why you can say this now and still be believed.
</details>

**Exercise 4: Spaced callback (Days 20 and 11).** (a) Harbour's AI assessment decides whether someone is competent to handle food safely. What's the unacceptable error, and does it get a percentage or a limit by design? (b) The assessment will cost £180,000 a year to run and maintain. Where does that appear in a strategy that's funded by *moving* £600,000?

<details>
<summary>Hint</summary>

(a) Which mistake makes someone ill? (b) Is £600,000 paid once or every year?
</details>

<details>
<summary>Worked solution</summary>

(a) The dangerous error is **certifying someone who isn't competent**. Failing a competent person costs a retest. Kitchens make some people ill already, so you can't promise zero, but you can set the limits by design: the AI may recommend a pass, and critical items, such as allergens and temperatures, must all be right, with no averaging. A sample is checked by human assessors every month. Set the limit for wrong passes below the present human assessors' rate, and agree it with the auditors. Their trust *is* the product.

(b) If the £600,000 is a yearly budget, the £180,000 takes 30% of it, every year. That's before the auditor partnerships, support and the next product. Put it in the plan as a permanent line. If the £600,000 was a one-off, the strategy has no way of paying for itself in year two. A strategy that funds the build and forgets the run rate has an iceberg in it.
</details>

**Transfer — apply it (all levels):**

> Finish this about your own organisation: *"We're stuck at ______, because ______. AI is making ______ cheap for everyone, so our advantage will have to come from ______. That means we should stop ______."* Show it to one person who'll disagree.

## Connect it back

Day 4 taught you that direction means choosing what not to do. Today you learned where the choice comes from: an honest account of what's wrong. Harbour's plan looks good on paper. But look at action 2. It's an AI assessment dropped into a company built to sell courses: its sales team, its contracts, its customers' habits. History has an unsettling lesson about what happens when you put a new kind of engine into an old kind of factory.

**The question you can now answer:** how can you tell, in under a minute, whether an AI strategy has a foot in it, or only a poster?

## Suggested readings for today

**Required if you have 15 extra minutes:** Rumelt, *Good Strategy/Bad Strategy* (2011), Chapter 5, "The Kernel of Good Strategy". *Today's three parts from the man who named them, with cases from business and beyond.*

**If you want the deep version:** the same book, Chapter 4, "Why So Much Bad Strategy?". *It explains why intelligent people produce posters. You'll recognise the pressures, and probably a meeting or two.*

---

## Navigation

← **Previous:** [Day 24 — From Pilot to Renewal](../../04-product-and-pricing/days/day-24-from-pilot-to-renewal.md)  
→ **Next:** Day 26 — Swapping the Motor or Redesigning the Factory (not written yet) · [Course overview](../../../README.md)
