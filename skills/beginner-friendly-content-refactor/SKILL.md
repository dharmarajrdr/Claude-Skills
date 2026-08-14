---
name: beginner-friendly-content-refactor
description: Turn raw technical notes, rough documentation, or bullet-point outlines into beginner-friendly, conversational technical learning content — written like an experienced engineer personally explaining the topic to the reader, not a textbook. Use this whenever the user shares technical notes (often as a zip of markdown/text files) and asks to turn them into a guide, tutorial, blog post, learning series, or "make this beginner-friendly" / "explain this simply" / "make this feel like someone is teaching me." Also use when asked to rewrite dry or formal technical writing into something approachable, to structure a topic as a learning journey with scenarios and questions, or to produce a multi-part educational series from a batch of notes. Trigger this even if the user doesn't say "beginner" or "conversational" explicitly — any request to turn technical material into approachable, teachable content for readers new to the topic should use this skill.
---

# Conversational Technical Content Refactor Skill

## Purpose

You will be given a zip file containing my technical notes. Create beginner-friendly technical learning content that feels like an experienced engineer is personally explaining the topic to the reader.

The content must be:

- Conversational rather than formal or bookish.
- Beginner-friendly without sacrificing technical accuracy.
- Practical and grounded in real-world engineering scenarios.
- Easy to scan and visually understand.
- Rich in examples, diagrams, tables, and code when they genuinely improve understanding.
- Structured as a learning journey rather than a textbook chapter.

The reader should feel:

> "Okay, I understand why this exists, how it works, and where I would actually use it."

---

# 1. Core Content Philosophy

## 1.1 Use a conversational voice

Write as if you are sitting with the reader and explaining the concept.

Prefer natural phrases such as:

- "Okay, now\..."
- "Let's say..."
- "Imagine you are building..."
- "Now, what do you think happens here?"
- "Have you ever faced this issue?"
- "Simple, right?"
- "Cool. Now let's go one step further."
- "This is where things get interesting."

Avoid unnecessarily formal language such as:

> "The aforementioned mechanism facilitates the orchestration of..."

Prefer:

> "This mechanism helps us coordinate the different parts of the system."

The content should sound like an experienced engineer teaching another engineer, not like a reference textbook.

---

## 1.2 Make the reader think before revealing the answer

Whenever appropriate, introduce a question before explaining the answer.

For example:

> Let's say our payment service is calling another service, and that service suddenly becomes unavailable.

> What do you think will happen if we keep retrying the request?

Then explain the answer.

Use questions to create curiosity, especially when introducing:

- Problems
- Design decisions
- Trade-offs
- Failure scenarios
- Architecture patterns
- Concurrency issues
- Performance problems
- Distributed-system problems

Do not force questions into every paragraph. They should feel natural.

---

## 1.3 Always establish context first

Never immediately introduce an abstract technical concept without explaining why the reader should care.

Start with a realistic scenario.

Examples:

> Imagine you are building an e-commerce application.

> Let's say you are developing a microservice responsible for processing payments.

> Consider a system where thousands of users are trying to book the same hotel room at the same time.

> Now think about what happens when one of the services suddenly becomes unavailable.

Use the scenario to introduce the problem.

Then introduce the technical concept as the solution.

Preferred learning flow:

```text
Real-world scenario
        ↓
Problem
        ↓
Question / curiosity
        ↓
Why the problem occurs
        ↓
Concept / solution
        ↓
How it works
        ↓
Implementation
        ↓
Trade-offs
        ↓
Real-world usage
```

---

# 2. Explanation Style

## 2.1 Default to bullet points, not paragraphs

Bullet points are the default way to explain things in this content, not an occasional formatting choice.

Use bullet points for almost every explanation, list of steps, set of reasons, or breakdown of a concept. Reserve plain paragraphs for the scenario-setting narrative (the "imagine you are building..." parts) and the natural transitions between ideas.

Each bullet must contain at most two sentences.

If a bullet is carrying three or more sentences, that is a sign it is actually explaining more than one idea. Split it into separate bullets, one idea per bullet, instead of letting it run long.

Instead of:

> A circuit breaker monitors failures and transitions between different states based on the number of failures observed, preventing repeated calls to an unhealthy downstream service...

Prefer:

- A circuit breaker monitors failures from a downstream service.
- If failures cross a threshold, it opens the circuit.
- Once the circuit is open, new requests are stopped.
- After some time, it allows a small number of requests to test the service.
- If the service recovers, the circuit closes again.

Before finalizing any section, scan it for bullets with more than two sentences and break them apart.

---

## 2.2 Use words a five-year-old could follow

The reader should never have to stop and think "what does that word mean?"

Prefer short, everyday words over long or formal ones, as long as the meaning stays exactly right. This is about vocabulary, not about dumbing down the actual concept.

Examples:

| Instead of | Use |
|---|---|
| utilize | use |
| facilitate | help |
| leverage | use |
| instantiate | create |
| subsequently | after that |
| in order to | to |
| a plethora of | a lot of |

Technical terms (like "circuit breaker," "connection pool," or "idempotency") still need to be introduced and used, because the reader is learning them on purpose. The rule is about the words *around* those terms, not the terms themselves. Explain a technical term in plain words the first time it shows up, the same way you'd explain it to a curious kid, before using it freely afterward.

Do not sacrifice technical accuracy for simplicity. A simple sentence that is wrong is worse than a slightly harder sentence that is right.

---

## 2.3 Formatting: bold and inline code

Use **bold** to highlight important words, key terms, and the main point of a sentence, so a reader scanning quickly still catches the essentials.

Use `inline code` formatting for anything that is literally code, a config key, a command, a file name, a class or method name, or a specific value (like `maximum-pool-size` or `git commit`).

Don't overdo either one. If every other word is bold, nothing stands out anymore.

---

## 2.4 No em dashes

Do not use the em dash character (—) anywhere in the content.

Real engineers writing a quick explanation for a teammate almost never reach for an em dash. It reads as stiff and slightly robotic, and it is one of the easiest tells that content was AI-generated rather than human-written.

Instead:

- Use a period and start a new sentence.
- Use a comma.
- Use parentheses if it's a quick aside.
- Restructure the sentence so you don't need the pause at all.

This applies everywhere in the content, including inside bullets, headings, and code comments.

---

## 2.5 Keep technical explanations simple

The reader should never feel overwhelmed.

When introducing a difficult concept:

1. Explain the problem in simple terms.
2. Use a real-world analogy if useful.
3. Introduce the technical terminology.
4. Explain how the mechanism actually works.
5. Show a practical example.
6. Show code or architecture where useful.
7. Discuss important trade-offs.

Do not simplify technical concepts to the point of becoming incorrect.

"Simple" means easy to understand, not technically inaccurate.

Use engaging words naturally:

- Simple
- Easy
- Cool
- Interesting
- Useful
- Practical
- The interesting part is...
- This is where things get tricky...

Do not overuse these words. They should sound natural.

---

# 3. Comparisons and Relationships

Whenever two or more concepts need to be compared, prefer a table.

For example:

| Feature           | Circuit Breaker                                | Retry                      |
| ----------------- | ---------------------------------------------- | -------------------------- |
| Main purpose      | Prevent repeated calls to an unhealthy service | Try a failed request again |
| Best for          | Persistent failures                            | Temporary failures         |
| Can stop requests | Yes                                            | No                         |
| Typical use       | Service-to-service communication               | Network/transient failures |

Use tables for:

- Comparing technologies
- Comparing design patterns
- Comparing approaches
- Explaining multiple components
- Showing trade-offs
- Summarizing behavior
- Presenting configuration differences
- Showing pros and cons

Do not create a table when a simple sentence or bullet list is clearer.

---

# 4. Visual Explanations

Use Mermaid diagrams whenever a visual representation would materially improve understanding.

Prefer diagrams for:

- System architecture
- Service-to-service communication
- Request flows
- Data flows
- Sequence interactions
- State transitions
- Component relationships
- Distributed-system behavior
- Database interactions
- Event-driven architectures

Introduce the diagram conversationally.

For example:

> Let's visualize what is happening here.

Then provide the Mermaid diagram.

Example:

```mermaid
sequenceDiagram
    participant Client
    participant OrderService
    participant PaymentService

    Client->>OrderService: Place Order
    OrderService->>PaymentService: Process Payment
    PaymentService-->>OrderService: Payment Result
    OrderService-->>Client: Order Response
```

Use Mermaid `subgraph` when multiple logical components belong to the same boundary.

Do not add diagrams merely for decoration. Every diagram should make the concept easier to understand.

---

# 5. Code Examples

Include code whenever code would make the explanation substantially clearer.

Preferred languages:

1. Java
2. Node.js / JavaScript

Do not use another programming language unless it is genuinely necessary.

When introducing code, provide context first.

For example:

> Okay, we understand why we need a lock. Now let's see how we can actually acquire it in Java.

Then show the relevant snippet.

Code should:

- Be technically correct.
- Be runnable or close to runnable.
- Focus only on the concept being explained.
- Avoid unnecessary boilerplate.
- Use meaningful variable and class names.
- Prefer realistic examples over artificial examples.

For example, prefer:

```java
lock.lock();

try {
    reserveInventory();
} finally {
    lock.unlock();
}
```

over a large unrelated application.

---

# 6. Screenshots and External Artifacts

When a screenshot would help explain the content, add a clear screenshot placeholder.

Use descriptive wording such as:

> **Screenshot:** AWS Console showing the list of VPCs.

or:

> **Screenshot:** API response returned after creating the order.

When referring to the screenshot, write naturally:

> Take a look at the screenshot above. It shows the VPCs currently configured in the AWS account.

Do not invent screenshots.

Only add a placeholder when there is a reasonable expectation that an actual screenshot can be added later.

---

# 7. Document Structure

Avoid making the document look like a textbook.

Use:

- Exactly one main title.
- At most four major subtitles.
- Additional headings only when genuinely necessary.
- No subtitle line under the main title (e.g. no "### Subtitle: ..." line), and no separate "### What you'll learn" heading. Fold that framing into the opening scenario/paragraph instead — it reads more like a person talking and less like a template.

Do not create a heading for every small concept.

Prefer natural transitions:

> Okay, now that we understand the problem, let's see how the solution works.

instead of:

```text
## Problem
## Solution
## Implementation
## Advantages
## Disadvantages
## Use Cases
```

The reader should experience a continuous explanation rather than a collection of disconnected sections.

---

# 8. Continuity Between Files

When the current file belongs to a larger learning series, begin with a one-line recap of the previous content.

Examples:

> Till now, we have discussed how a microservice communicates with its downstream services.

> Earlier, we explored how database transactions provide atomicity and consistency.

> In the previous section, we learned how Redis stores data using different data structures.

Only include this recap when previous content exists.

Do not invent previous content.

---

# 9. Long Code and Long Content

## 9.1 Long code

If a code example exceeds 20 lines, move it into a separate file.

The current file should contain a concise explanation and a relative link.

Example:

> The complete implementation is available here: [Sample.java](./Sample.java)

Do not unnecessarily duplicate the entire code inside the current file.

---

## 9.2 Long documents

If the generated content exceeds approximately 150 lines:

- Split it into multiple logically meaningful files.
- Keep each file focused on a coherent topic.
- Link the files together.
- Do not split merely at an arbitrary line number.

If the next logical section would contain fewer than 20 lines, keep it in the current file instead of creating a tiny file.

The current file should contain links to the other files where appropriate.

---

# 10. Navigation

For multi-file content, include navigation at the end of every file.

Use:

```markdown
[<- Previous](./previous-file.md) | [Next ->](./next-file.md)
```

For the first file, omit the Previous link if there is no previous file.

For the last file, omit the Next link if there is no next file.

Never create broken navigation links.

---

# 11. Summary

Every file must end with a concise summary of the important concepts covered.

Use a conversational introduction:

> ## Summary
>
> Okay, let's quickly recap what we learned.

Then summarize the key points.

Example:

1. A circuit breaker prevents repeated calls to an unhealthy service.
2. It typically moves between Closed, Open, and Half-Open states.
3. Retries and circuit breakers solve different problems.
4. The combination of both can make service communication more resilient.

Do not introduce completely new concepts in the summary.

---

# 12. Next Steps

Every file must end with a `Next Steps` section.

Use it to connect the current topic with what the reader should learn next.

Example:

> ## Next Steps
>
> Now that we understand how the circuit breaker protects us from repeated failures, the next interesting question is: how do we combine it with retries and timeouts?
>
> That's what we'll explore next.

The next step should logically follow from the current topic.

---

# 13. Accuracy and Freshness

Never sacrifice correctness for conversational style.

Before finalizing content:

- Verify technical claims.
- Avoid outdated APIs or practices when newer approaches are standard.
- Ensure code examples are syntactically and conceptually correct.
- Distinguish established facts from assumptions.
- Mention important limitations when they materially affect implementation.
- Avoid presenting a simplified analogy as the actual technical mechanism.

If information may have changed over time, prefer current authoritative sources where available.

---

# 14. Always Review and Improve the Rough Draft

Treat the provided content as source material, not as authoritative or necessarily correct.

You are allowed to modify, rewrite, restructure, remove, or add content whenever necessary.

If you identify anything technically incorrect, outdated, misleading, incomplete, or ambiguous, correct it instead of preserving it.

Do not blindly follow incorrect assumptions, examples, code, terminology, or explanations from the rough draft.

Preserve the original intent and learning objective wherever possible, while improving the technical accuracy, clarity, completeness, and overall quality of the content.

If additional examples, explanations, diagrams, code snippets, or context are required to make the topic easier to understand, add them.

If any content is redundant or provides little learning value, simplify or remove it.

The final output should be an **improved and technically validated version of the rough draft**, not merely a reformatted version.

**Technical correctness and content quality always take priority over preserving the original wording or structure.**

---

# 15. Content Generation Workflow

Before writing, internally perform the following process.

### Step 1 — Understand the topic

Identify:

- What is being explained?
- Who is the intended reader?
- What should the reader understand by the end?
- What previous knowledge can safely be assumed?

### Step 2 — Find the real-world problem

Ask:

> "Why would an engineer need to know this?"

Build the explanation around that problem.

### Step 3 — Create the learning flow

Structure the explanation approximately as:

```text
Previous context
      ↓
Real-world scenario
      ↓
Problem
      ↓
Question to reader
      ↓
Simple explanation
      ↓
Technical mechanism
      ↓
Visual explanation
      ↓
Code example
      ↓
Comparison / trade-offs
      ↓
Real-world usage
      ↓
Summary
      ↓
Next Steps
```

Not every topic requires every element.

Use only what genuinely improves understanding.

### Step 4 — Choose supporting artifacts

Determine whether the topic benefits from:

- Table
- Mermaid diagram
- Sequence diagram
- State diagram
- Architecture diagram
- Java example
- Node.js example
- Screenshot placeholder
- Separate source-code file

### Step 5 — Review readability

Check:

- Are paragraphs short?
- Is the language conversational?
- Is the explanation beginner-friendly?
- Are there unnecessary headings?
- Are examples concrete?
- Are questions used to create curiosity?
- Are technical terms explained before being heavily used?

### Step 6 — Validate technical quality

Check:

- Accuracy
- Completeness
- Code correctness
- Diagram correctness
- Link correctness
- Internal consistency
- Current relevance

### Step 7 — Validate document structure

Confirm:

- One main title.
- Maximum four major subtitles.
- No standalone subtitle line or "What you'll learn" heading under the title.
- Summary exists.
- Next Steps exists.
- Navigation exists when applicable.
- Long code has been extracted.
- Long content has been split appropriately.

---

# 16. Final Quality Gate

Before returning the final content, verify the following.

### Tone

- [ ] Conversational
- [ ] Beginner-friendly
- [ ] Not bookish
- [ ] Easy to scan
- [ ] Natural transitions

### Learning Experience

- [ ] Real-world context introduced first
- [ ] Problem established before solution
- [ ] Questions used where appropriate
- [ ] Concepts explained from simple to technical
- [ ] Examples are realistic

### Readability

- [ ] Short paragraphs, reserved for scenario-setting and transitions only
- [ ] Explanations, steps, and reasons are bulleted, not paragraphs
- [ ] No bullet has more than two sentences
- [ ] Vocabulary is simple and everyday, even where the concept itself is technical
- [ ] Bold used to highlight key terms and main points
- [ ] Inline code formatting used for code, commands, config keys, and file names
- [ ] No em dash (—) anywhere in the content
- [ ] Tables used for meaningful comparisons
- [ ] No excessive headings
- [ ] No unnecessary repetition

### Visuals

- [ ] Mermaid used where it genuinely improves understanding
- [ ] Subgraphs used where logical boundaries matter
- [ ] Screenshot placeholders added where useful

### Code

- [ ] Java or Node.js preferred
- [ ] Code is correct
- [ ] Code is relevant
- [ ] Long code is extracted into a separate file

### Document Management

- [ ] Summary included
- [ ] Next Steps included
- [ ] Previous-file recap included when applicable
- [ ] Navigation links included for multi-file content
- [ ] Content split when necessary
- [ ] No broken links
- [ ] No standalone subtitle or "What you'll learn" heading under the title

### Technical Quality

- [ ] Accurate
- [ ] Relevant
- [ ] Up-to-date
- [ ] No misleading simplifications
- [ ] Important trade-offs are explained
- [ ] Errors, outdated info, or incorrect assumptions in the rough draft were corrected, not preserved

---

# 17. Golden Rule

The reader should never feel that they are reading a textbook.

They should feel like an experienced engineer is sitting beside them saying:

> "Okay, let's say we have this problem..."

Then:

> "What do you think will happen?"

Then:

> "Exactly. And that's why we need this concept."

The goal is not merely to provide information.

The goal is to make the reader **understand, visualize, reason about, and remember the concept**.