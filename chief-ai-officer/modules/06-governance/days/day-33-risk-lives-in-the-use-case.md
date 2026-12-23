# Day 33 — Risk Lives in the Use Case

> **Today's one idea:** Obligations depend on how AI is used, not just which model is used.
> **Reading time:** ~60 min · **Prereqs:** Day 8
> **Primary source for today:** European Union, *Artificial Intelligence Act*, Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744: Articles 5, 6 and 50, and Annex III
> **Before you start:** Without looking, name two of the three questions that tell a board member whether forty AI projects amount to a strategy.
>
> **Legal note:** this page teaches you to ask good questions. It isn't legal advice. Dates were checked in December 2026.

## The hook (2–4 min)

A kitchen knife. In your kitchen, nobody cares. In a school canteen, there's a rule about where it's kept. In an airport queue, you'll meet some serious people. In a surgeon's hand, a different and far stricter kind of knife needs years of training and a record of who used it.

Nobody asks, "Is this knife approved?" They ask, "**What's it for, who's holding it, and who could be hurt?**"

Now listen to a typical meeting about AI: "Has Legal approved the model?"

It's the wrong question, and it does two kinds of damage. Harmless uses wait months for permission. Dangerous ones slip through, because the model was "already approved".

## Building the intuition (15 min)

Harbour Learning rents one language model. This year, four teams use it. It's the same model, the same supplier and the same contract.

| Use | Who's affected? | What if it's wrong? | Can it be undone? |
| --- | --- | --- | --- |
| **1. Draft marketing emails** | Nobody much | An awkward sentence | Yes |
| **2. Chat with customers on the website** | Customers | Wrong information; people think it's a person | Mostly |
| **3. Assess if a worker is competent** | A worker's job, and everyone who eats there | Someone loses shifts, or someone falls ill | Partly |
| **4. Read learners' faces to judge if they're bored** | Every learner, all the time | Pressure, humiliation, unfair treatment | No |

You don't need a law degree to put these in order. Your instincts and the EU's AI Act largely agree:

1. Marketing emails: almost no specific duties.
2. The chatbot: **tell people they're talking to an AI**.
3. The assessment: probably in the **high-risk** category, with serious duties.
4. Reading emotions in workplaces and education: **prohibited**, apart from narrow medical and safety reasons.

One model, four answers. If Harbour's process had been "approve the model", it would have said yes to number 4.

And the cost of getting this wrong runs in both directions. Suppose a company has 40 uses, and gives each one the full review at £15,000. That's **£600,000**, and a queue that lasts a year. If instead it spends £300 sorting each one, does a light review of 10 at £2,000, and a full review of the 6 that really need it, it spends **£122,000**, and the reviewers have time to look properly at the ones that could hurt somebody.

Careful sorting isn't the lenient option. It's how you can afford to be strict.

## The formal picture (20–25 min)

### The EU AI Act in one table

The Act applies far beyond Europe's borders. A company elsewhere can be covered if it places a system on the EU market, or if the system's **output is used in the EU**.

| Level | Examples | What it asks for | Applies |
| --- | --- | --- | --- |
| **Prohibited** (Article 5) | Social scoring; inferring emotions at work or in education, with narrow exceptions; exploiting vulnerable people | Don't | Since 2 Feb 2025. Two new bans, on AI-made intimate images without consent and child sexual abuse material, since 2 Dec 2026 |
| **High-risk, listed uses** (Annex III) | Hiring, evaluating workers, education and vocational training, credit scoring, essential services | A full system of controls (below) | **2 Dec 2027**, moved from Aug 2026 |
| **High-risk, in regulated products** (Annex I) | Medical devices, machinery | The same, alongside product law | **2 Aug 2028** |
| **Transparency** (Article 50) | Chatbots, deepfakes, AI-generated content | Tell people; mark content | Since 2 Aug 2026. Older generative systems had until 2 Dec 2026 to add marking |
| **Everything else** | Spam filters, drafting help | Nothing specific, but other laws still apply | — |

Separately, companies that make **general-purpose models** have their own duties. If you rent a model, those are mostly your supplier's. There's also a duty to support **AI literacy** among staff, which was softened in 2026 and not removed.

Fines depend on the breach: up to €35 million or 7% of worldwide turnover for prohibited uses, and up to €15 million or 3% for most others, with lower limits for smaller companies.

**A lesson hides in the dates.** The high-risk deadline moved by 16 months in 2026. Companies that had built their governance around a *date* relaxed, or were caught out. Those that had built it around *harm* changed one line in a plan. Design for the person who could be hurt, and let the law tell you what to document.

### What "high-risk" asks for

In plain words, a high-risk system needs:

| Duty | You've already met it as |
| --- | --- |
| Managing risk throughout its life | Tomorrow's page |
| Good, relevant data | Day 27's rights and relevance |
| Technical documents and logs | The assurance table (Day 20), kept up to date |
| Clear instructions for whoever uses it | Day 21 |
| **Real human oversight** | Day 21's four conditions: time, information, authority, a reason to stay alert |
| Accuracy, robustness and security | Days 20 and 37 |

Most of it is what a careful product leader would do anyway. The law adds *proof*.

### Is Harbour's assessment high-risk?

Annex III lists systems used "to evaluate learning outcomes" in educational and vocational training institutions, and also systems used to evaluate people at work. Harbour's product is close to both. There's an exception for listed systems that don't pose a significant risk, such as those doing a narrow preparatory task, but **not** if the system profiles people.

Is a training *company* an "institution"? Does certifying a worker count as evaluating performance? A lawyer must answer that. What *you* should say is: "This is close enough to the line that I'll design as if it's high-risk, and I'd like a written opinion by March." Being wrong in that direction costs some paperwork. Being wrong in the other could close the product.

### Which role are you in?

| Role | Roughly | Example |
| --- | --- | --- |
| **Provider** | Develops a system, or has it developed, and offers it under its own name | Harbour, for the assessment |
| **Deployer** | Uses a system in its work | Harbour's customer; also Harbour, for its email tool |

Here's the trap: you can **become a provider** of a high-risk system by putting your name on someone else's, changing it substantially, or using it for a purpose it wasn't intended for. An HR team that uses a general chatbot to rank job applicants may have done just that, on a Tuesday afternoon, without telling anyone.

### Not only the AI Act

An AI use can be "minimal risk" under the Act and still break the law. Data protection, equality, consumer and employment law, and rules for each industry all continue to apply.

In the UK there's no equivalent single AI Act. The rules for significant decisions made *solely* by automated means changed on 5 February 2026: they're allowed more widely than before, with safeguards. People must be told, and be able to contest the decision and get human intervention. The Information Commissioner's Office published its final guidance on 9 December 2026, and commentators stress that human involvement has to be **meaningful**. A person who clicks "Approve" doesn't make a decision human. You met that person on Day 21.

### The tool: an inventory of *uses*

One row for each use, never one for each model:

| Use | Purpose | Who's affected | Worst likely harm | Reversible? | Our role | Level | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Competence assessment | Certify workers | Workers, diners | Illness; lost shifts | Partly | Provider | **Red** | Head of AI Product |
| Website chat | Answer questions | Customers | Wrong advice | Mostly | Deployer | **Amber** | Head of Service |
| Email drafts | Marketing | Few | Embarrassment | Yes | Deployer | **Green** | Marketing |

Sort with a few questions, in this order:

```mermaid
flowchart TD
    A["A new use of AI"] --> B{"On the<br/>prohibited list?"}
    B -- "Yes" --> X["Stop"]
    B -- "No" --> C{"Affects a person's<br/>job, money, health,<br/>education or rights?"}
    C -- "Yes" --> R["RED<br/>full review + legal"]
    C -- "No" --> D{"Do outsiders see it,<br/>or is it hard to undo?"}
    D -- "Yes" --> Y["AMBER<br/>short review"]
    D -- "No" --> G["GREEN<br/>follow the basic rules"]
    classDef red fill:#fee2e2,stroke:#991b1b,color:#7f1d1d
    classDef amber fill:#fef3c7,stroke:#92400e,color:#78350f
    classDef green fill:#dcfce7,stroke:#166534,color:#14532d
    class X,R red
    class Y amber
    class G green
```

```python
def triage(prohibited: bool, affects_rights: bool, outsiders: bool, hard_to_undo: bool) -> str:
    if prohibited:
        return "STOP"
    if affects_rights:
        return "RED"
    return "AMBER" if outsiders or hard_to_undo else "GREEN"


uses = {
    "Email drafts": (False, False, False, False),
    "Website chat": (False, False, True, False),
    "Competence assessment": (False, True, True, True),
    "Reading learners' emotions": (True, True, True, True),
}
for name, answers in uses.items():
    print(f"{name:28}{triage(*answers)}")

everything = 40 * 15_000
sorted_first = 40 * 300 + 10 * 2_000 + 6 * 15_000
print(f"Review everything: {everything:,}   Sort first: {sorted_first:,}")
```

The colours are *yours* and not the law's. Red is deliberately wider than the Act's "high-risk", because some uses that no law mentions can still ruin somebody's week.

## Where it breaks / what it is not (5 min)

**"We use a well-known model, so we're covered."** Your supplier answers for the model. You answer for what you do with it.

**"It's only internal."** Hiring, shifts, pay and dismissal are internal. They're also among the most sensitive uses there are.

**"A person makes the final decision, so it's low-risk."** Only if they really do. If they agree with the AI 99.5% of the time, ask Day 21's question.

**"The deadline moved, so we can wait."** Transparency duties and prohibitions already apply. So does all the older law. And customers' procurement teams will ask you long before a regulator does.

**"We'll make a list once."** Uses change. The email tool gets used for rejecting job applicants. That's why tomorrow's page exists.

## At the executive table (10 min)

| They ask | A weak answer | A stronger answer |
| --- | --- | --- |
| **CEO:** "Are we compliant with the AI Act?" | "Yes, Legal has checked." | "We have 40 uses. None is prohibited. Six are in our red group, and two of those are probably high-risk under the Act, with duties from December 2027. We've told people when they're talking to an AI since August. I'm waiting for one legal opinion, due in March." |
| **Board:** "The deadline's been pushed back. Why spend now?" | "It's best to be early." | "Because the harm hasn't been pushed back. And our three largest customers have asked for this evidence as a condition of renewal. The spend is £122,000, not the £600,000 it'd cost to review everything." |
| **Sales director:** "This will slow every deal." | "Compliance comes first." | "Twenty-four of our 40 uses need no review at all. For the six that do, the pack we produce is what the customer's procurement team asks for. I'd like you to sell with it." |
| **Head of HR:** "We only use it to shortlist." | "Fine." | "Shortlisting is one of the listed uses. Can we pause it this week and look at it together? I'd like to know what it's rejecting, and whether anyone's told." |

**Three harder trade-offs**

1. **How wide to draw red.** Too narrow, and you miss something. Too wide, and people stop telling you about new uses. Remember that *hidden* use is the biggest risk of all. If teams are hiding things, your process is too slow, whatever its other merits. Offer an amnesty: "Tell us by the 30th what you're using. Nobody's in trouble."
2. **Legal, but should we?** Some uses are lawful and still wrong for you: monitoring keystrokes, say, or predicting who's likely to resign. The Act is the floor. Decide your own line *before* somebody brings a tempting case, and be ready to give up money for it.
3. **One rule for everywhere, or local ones?** If you sell in several countries, you can meet the strictest rule everywhere, which is simpler and dearer, or adapt to each. A common approach is one standard for the *controls* and local variation in the *paperwork*.

**Working with lawyers.** Don't ask, "Is this legal?" You'll get "It depends." Bring the row from your inventory and ask: "Here's the purpose, who's affected, what we've done about it, and the decision I need by Friday. What would make you uncomfortable?" You'll be the best client they've had all year.

## Try it yourself (15 min)

**Exercise 1: Retrieval.** Close the page. Explain, with Harbour's four uses, why "Has the model been approved?" is the wrong question. Then name the four EU levels and give an example of each.

<details>
<summary>Hint</summary>

The knife. Then: don't, prove, tell, carry on.
</details>

<details>
<summary>Worked solution</summary>

One rented model drafted emails, chatted with customers, assessed workers and read emotions. Those carry almost no duties, a duty to tell people, probably high-risk duties, and a ban. The model was the same each time, so approving it says nothing about any of them. Levels: **prohibited** (inferring emotions at work), **high-risk** (hiring), **transparency** (a chatbot), **everything else** (a spam filter). If you wrote that risk depends on how powerful the model is, look at uses 1 and 4 again.
</details>

**Exercise 2: Direct application.** List every AI use in your team or company that you know of, including the unofficial ones. Aim for ten. Complete the inventory row for each, and sort them into colours. Then answer: which one surprised you, and which has no owner?

<details>
<summary>Hint</summary>

Ask three colleagues, "What do you use AI for that isn't on any list?" Promise that nobody will be in trouble, and mean it.
</details>

<details>
<summary>Worked solution</summary>

Check yours against these common misses:

- **Features inside software you've bought.** The HR system may have switched on "candidate matching" in an update.
- **Personal accounts.** Staff pasting customer data into a free chatbot.
- **One use hidden in another.** "Meeting summaries" that managers then use in performance reviews. The summary is green; the review is red.
- **Uses that have drifted.** A tool approved for drafting is now sending.

A good result looks like this: most are green, a few amber, one to three red, and at least one that makes you feel slightly cold. If everything's green, ask someone in HR to go through the list with you. If nobody owns a red use, that's your first action tomorrow morning, before any policy.
</details>

**Exercise 3: Stretch.** A supermarket uses AI to predict how many staff each shop will need each hour. It's green: no personal data, and easily corrected. A year later, managers use the same forecast to decide *who* gets which shifts, by adding each person's past sales. What has changed, which colour is it now, and how could the company have noticed?

<details>
<summary>Hint</summary>

The model may be almost identical. What about purpose, and who's affected?
</details>

<details>
<summary>Worked solution</summary>

The **purpose** changed from planning numbers to allocating work to individuals, on the basis of their performance. It now affects people's income, uses personal data and may disadvantage some groups: people who work quiet hours because they have children will have lower sales. It's **red**, and it's close to the Act's listed uses about allocating tasks and evaluating workers. It needs legal advice, a fairness check (Day 35), and consultation with staff.

The company could have noticed through:

- a rule that **a new purpose means a new row**, even with the same tool;
- a technical trigger, such as an alert when *personal data* is first added to a green use;
- a six-monthly question to each owner: "Is anyone using this for something else?"

Nobody did anything wicked. Uses creep. That's precisely why approving something once isn't governance.
</details>

**Exercise 4: Spaced callback (Days 28 and 19).** (a) Harbour rents its role-play engine from a partner. Under the AI Act, Harbour is probably the provider of the assessment. What does it need from the partner's contract? (b) Harbour wants the high-risk evidence complete before 2 December 2027. Is that a commitment or a bet on the roadmap, and what would you put a date on now?

<details>
<summary>Hint</summary>

(a) Which duties can't Harbour fulfil alone? (b) Is the date yours to move?
</details>

<details>
<summary>Worked solution</summary>

(a) Add these to Day 28's four clauses: technical information about how the engine works and its known limits; logs that Harbour can keep; notice *before* any change that might affect results; cooperation if a regulator asks questions; and prompt reporting of incidents. If the partner won't agree, Harbour would be making promises about something it can't see inside.

(b) A **commitment**: there's an outside date and a consequence, so it isn't ranked by value. Work back from it: complete evidence by 1 September 2027, a trial audit in June, logging and oversight built by March, and the legal opinion this quarter.

But notice that the deadline has already moved once. So don't hang everything on it. The parts that protect workers, such as sample checks and a way to appeal, should be there on the first day a customer uses it. That date is May 2027 at the latest, and it's yours.
</details>

**Transfer — apply it (all levels):**

> *"The AI use I'd least like to read about in a newspaper is ______. It affects ______, who ______ (do/don't) know about it. If it's wrong, they can ______."* If the last blank is "do nothing", you've found a red one.

## Connect it back

Module 5 asked what the company should do. Today asked who might be hurt, and showed that the answer lies in each use and not in the model. You now have a sorted list. But a list is a photograph. Next month there'll be a new model version, a new purpose, a new kind of customer. What keeps the photograph true? You've met the answer in engineering, on the wall of nearly every house.

**The question you can now answer:** why might two companies with the same model have completely different legal duties?

## Suggested readings for today

**Required if you have 15 extra minutes:** Annex III of the AI Act, points 3 and 4, on education and employment. *It's two short lists. Read them with your inventory beside you. Use [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), and look for the consolidated version that includes the 2026 changes.*

**If you want the deep version:**

- Regulation (EU) 2026/1744, the "Digital Omnibus on AI", on [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2026/1744/oj). *The amending law, and the authority for the new dates.*
- Gibson Dunn, ["EU AI Act Omnibus Agreement"](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/) (2026). *A law firm's clear summary. It was written before final adoption, so check details against the law itself.*

---

## Navigation

← **Previous:** [Day 32 — Rest & Synthesize II](../../05-strategy/days/day-32-rest-and-synthesize-2.md)  
→ **Next:** [Day 34 — Governance as a Control Loop](./day-34-governance-as-a-control-loop.md)
