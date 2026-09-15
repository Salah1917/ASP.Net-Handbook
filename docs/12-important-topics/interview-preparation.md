# 12. Important Topics in .NET — Interview Preparation

An interview tests two things: **do you know the technology**, and **can you explain it**. The second is a skill of its own. This topic is about preparing for .NET backend interviews — what to study, how to answer, and the advice that gets you past the resume screen and into the offer.

The most important rule, from the roadmap: **don't memorize answers.** Read a question, answer it yourself in your own words, and understand the *why* — not just the *what*. If you only memorize, you'll crack under one follow-up question. If you understand, you can answer anything.

---

## What Interviewers Actually Test

The interviewer is not checking whether you recited a definition perfectly. They're checking:

- **Depth of understanding** — "why" questions reveal whether you truly get it.
- **Communication** — can you explain a concept clearly to a non-expert?
- **Problem solving** — what do you do when you don't know an answer?
- **Behavior** — how do you work in a team, handle conflict, and own failures?

---

## The Core .NET Topics to Review

The strongest interview preparation is a **review of what you already learned** in this handbook. The most-asked areas:

| Area | Key points to be able to explain |
|------|----------------------------------|
| **C#** | Value types vs reference types, `string` immutability, generics, delegates/events, async/await, nullability |
| **OOP** | The four pillars, interfaces vs abstract classes, inheritance vs composition |
| **SOLID** | Each of the five principles *with an example* |
| **EF Core** | `DbContext`, change tracking, eager vs lazy loading, the N+1 problem, migrations |
| **Dapper** | When to choose it over EF Core |
| **ASP.NET Core** | The request pipeline, middleware order, DI lifetimes |
| **DI lifetimes** | Transient vs Scoped vs Singleton — **almost guaranteed** question |
| **Web API** | DTOs, action results, validation, status codes |
| **SQL** | JOINs, indexes, transactions, `GROUP BY` |

> **Pro tip:** For DI lifetimes, always be ready with *why* — "Scoped creates one instance per HTTP request, which matches the `DbContext` lifetime; a singleton `DbContext` would be buggy because it's not thread-safe."

---

## How to Answer a Technical Question

1. **Restate the question** — confirm you understand what's being asked.
2. **Answer directly first** — the conclusion up front.
3. **Explain the why** — one or two sentences of reasoning.
4. **Give an example** — a tiny scenario or code sketch.
5. **Stop** — don't ramble. Let them ask the follow-up.

Don't be afraid to say **"I don't know"** — but follow it with *"here's how I'd figure it out"*. Interviewers respect honesty and a problem-solving mindset far more than a bluff.

---

## Whiteboard / Coding Questions

For live coding:

- **Talk while you think** — narrate your approach so the interviewer follows.
- **Start with brute force, then optimize** — correctness first, then efficiency.
- **Clarify constraints** — input size, edge cases, expected output.
- **Test your own code** — walk through a small example and edge cases.

Practice with the problem-solving resources from the C# topic (Topic 6) — real interview questions are often just problem-solving in disguise.

---

## Before the Interview

- **Polish your CV** — one page, action-oriented bullets ("built X which resulted in Y"), focused on the skills listed here.
- **Have a project ready** — be able to walk through a project from Topic 11 end-to-end (architecture, decisions, trade-offs).
- **Have questions for them** — about the team, the stack, the product. It shows genuine interest.
- **Know your own resume** — every line is fair game for a question.

---

## Practice Checkpoint

1. Write out, *in your own words*, answers to: "What is a singleton and when would you use it?", "Explain the N+1 problem", "Why use DTOs?".
2. For each, add a **why** sentence and a tiny example you can speak aloud.
3. Practice explaining "polymorphism" to someone non-technical.
4. Do 2–3 SQL problems focused on `JOIN` and `GROUP BY`.
5. Prepare a 2-minute walkthrough of your capstone project (Topic 11): layers, decisions, what you'd improve.
6. Write three questions to ask an interviewer about team and stack.
7. Record yourself answering one technical question and tighten it — aim for clear and under two minutes.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Interview Q1 | 200 C# interview questions — answer them yourself, don't memorize | Free | [LinkedIn](https://www.linkedin.com/posts/mah-s-elgendy_200-c-interview-questions-activity-7286044716838629378-3l-7/) |
| Interview Q2 | .NET interview questions | Free | [Google Drive](https://drive.google.com/file/d/1-1aj-ZBANaIsxBOi0KkS0N74CYeAhVUc/view) |
| Interview Advices | Advice that helps a lot in interviews | Free | [Telegram](https://t.me/Programming_Teacher/981/982) |
| CV Advices | Advice for polishing your CV | Free | [Telegram](https://t.me/Programming_Teacher/273/278) |
