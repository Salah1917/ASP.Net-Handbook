# 13. Agile

Companies don't just care about your technical skills — they care about your ability to **understand the project, work with a team, and deliver features in an organized way**. It's not only about writing code; it's about reading requirements, collaborating inside a team, and moving a feature from idea to launch. That's exactly what a software project management methodology — **Agile** or Waterfall — does. This topic gives you the Agile mindset, the Scrum and Kanban frameworks, and the vocabulary you'll hear in every team and every interview.

---

## Waterfall vs Agile

For decades, software was built with **Waterfall** — one long sequential phase after another:

```
Requirements → Design → Implementation → Testing → Deployment
     ▲_______________________________________________|
            (feedback only arrives at the end)
```

The problem: by the time the code reaches users, the requirements are months old and the market has moved. If you got anything wrong at step one, you discover it at the very end.

**Agile** flips this: build in **small increments**, deliver working software **frequently**, and **adapt** based on feedback from real users at every step:

```
   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
   │ Sprint 1 │ → │ Sprint 2 │ → │ Sprint 3 │ → │ Sprint 4 │ → ...
   └─────────┘   └─────────┘   └─────────┘   └─────────┘
   plan → build → test → ship   (repeat, with feedback)
```

| | Waterfall | Agile |
|--|-----------|-------|
| Requirements | Fixed up front | Refined continuously |
| Delivery | One big release at the end | Small releases every sprint |
| Feedback | At the end | Every sprint |
| Change | Expensive (late) | Welcome (built in) |
| Best for | Well-defined, regulated projects | Fast-moving, uncertain products |

---

## The Agile Manifesto — Four Values

Agile's foundation is the **Agile Manifesto** (2001):

> **Individuals and interactions** over processes and tools
> **Working software** over comprehensive documentation
> **Customer collaboration** over contract negotiation
> **Responding to change** over following a plan

Note the wording: the items on the right aren't worthless — Agile just values the left side **more**. A team that talks directly, ships working software, talks to its real users, and embraces change will outperform a team that hides behind process and paperwork.

---

## The Two Big Frameworks: Scrum and Kanban

Agile is a *mindset*; **Scrum** and **Kanban** are concrete *frameworks* for practicing it. Most teams use one of the two.

### Scrum — time-boxed sprints

Scrum organizes work into fixed-length iterations called **sprints** (usually 1–4 weeks). Every sprint delivers a potentially shippable increment.

**The Scrum roles:**

| Role | Responsibility |
|------|----------------|
| **Product Owner** | Owns the backlog, decides what to build and in what order |
| **Scrum Master** | Coaches the team on Scrum, removes blockers, protects the process |
| **Development Team** | Builds the product — developers, testers, designers (self-organizing) |

**The Scrum events (ceremonies):**

| Event | When | Purpose |
|-------|------|---------|
| **Sprint Planning** | Start of sprint | Pick backlog items for the sprint; define the sprint goal |
| **Daily Standup** | Every day (~15 min) | What did I do? What will I do? Any blockers? |
| **Sprint Review** | End of sprint | Demo the finished work to stakeholders; collect feedback |
| **Sprint Retrospective** | After the review | Inspect the *process*: what went well, what to improve |

**The Scrum artifacts:**

- **Product Backlog** — the ordered list of everything the product could be (a living list).
- **Sprint Backlog** — the items the team committed to in the current sprint.
- **Increment** — the working software delivered at the sprint's end.

### Kanban — continuous flow

Kanban has **no sprints**. Work flows **continuously** through a board — typically `To Do → In Progress → Review → Done` — with a strict limit on how many items may be *in progress* at once (the **WIP limit**):

```
To Do    |  In Progress (max 3)  |  Review  |  Done
Task A   |  Task D               |  Task F   |  Task H
Task B   |  Task E               |           |  Task I
Task C   |                       |           |
```

The WIP limit is the heart of Kanban: it forces the team to **finish** work before starting new work, which exposes bottlenecks and keeps flow smooth.

---

## Scrum vs Kanban — When to Use Which

| | Scrum | Kanban |
|--|-------|--------|
| Cadence | Fixed sprints | Continuous flow |
| Planning | Sprint planning ceremony | No ceremonies required |
| Change | Between sprints | Any time |
| Best for | Complex features needing a goal/demo rhythm | Ongoing support, maintenance, unpredictable request flow |

Both beat no process. Scrum gives structure and a cadence for feedback; Kanban gives flexibility and faster flow. You'll also meet **hybrids** ("Scrumban") in the wild.

---

## Requirements: The User Story

Agile requirements are written as **user stories** — short, from the user's perspective, focused on *value*:

> **As a** customer, **I want** to view my order history, **so that** I can reorder past items easily.

Structure: **As a [role], I want [feature], so that [benefit].**

A good story is **INVEST**:
- **I**ndependent — can be scheduled alone.
- **N**egotiable — details are discussed, not dictated.
- **V**aluable — delivers user value.
- **E**stimable — the team can size it.
- **S**mall — finishes within a sprint.
- **T**estable — clear done state.

Stories get **acceptance criteria** — concrete conditions that define "done":

```
GIVEN a logged-in customer
WHEN they open the order history page
THEN they see their last 30 days of orders, newest first
```

Big vague stories are called **epics**; teams usually **split** epics into stories before planning.

---

## Estimation: Story Points

Agile teams rarely estimate in hours (humans are bad at it). They use **story points** — a relative measure of size/effort. A "small" story might be 1 point; a "large" one 8. The team's **velocity** (points delivered per sprint) then drives planning: *"we averaged 20 points per sprint, so this sprint we pull items totaling ~20 points."*

Points are intentionally fuzzy — what matters is **consistency** across the team, not the absolute number.

---

## The Development Team's Reality

Here's what the life of a developer on a Scrum team actually looks like:

1. **Sprint planning** — stories for the sprint are chosen and broken into tasks.
2. **Daily standup** — "I finished the login API, I'm starting the refresh-token flow, no blockers."
3. **Working** — you pull tasks, write code, push commits, and open pull requests.
4. **Sprint review** — you demo the login + refresh-token feature working end to end.
5. **Sprint retrospective** — "our tests were flaky; let's fix them before adding more stories."

Being a good teammate is a **skill** — communicating blockers early, asking for help, reviewing others' code kindly, and taking ownership of your feature from idea to production.

---

## Practice Checkpoint

1. **Explain the difference** — write, in your own words, how Agile delivery differs from Waterfall and why feedback matters.
2. **Memorize the four values** — and be ready to explain what each one *means in practice*.
3. **Set up Scrum** — for a hobby project, define a Product Owner, Scrum Master, and team; create a Product Backlog of 10 user stories.
4. **Write user stories** — turn 3 features you'd build into **As a… I want… so that…** stories with acceptance criteria.
5. **Run a standup** — with a friend or on video, practice 3 bullet point standups for your current week.
6. **Create a Kanban board** — move 10 tasks through `To Do → In Progress → Review → Done` with a WIP limit of 3.
7. **Estimate** — size your 10 stories with story points and reason about the order of the backlog.
8. **Role-play a retrospective** — what went well / what to improve for your last week of study.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Index Academy | A good starting course | Free | [YouTube](https://www.youtube.com/playlist?list=PLDQ11FgmbqQNwYkr1tQNwR7QOYz_uDZFo) |
| Haitham alnaeb | A very good lecture | Free | [YouTube](https://www.youtube.com/watch?v=xb7AD9u1sNU) |
| Mohamed Hamza | Strong series on project management | Free | [YouTube](https://www.youtube.com/playlist?list=PL1ASEVXhIFCSEkjDmD66V0aCzr6LYJIcS) |
| مرن بودكاست | Samed Deckes podcast — very useful | Free | [YouTube](https://www.youtube.com/watch?v=97VkGO9qG4s) |
| Agile بالعربي | Light and enjoyable course | Free | [YouTube](https://www.youtube.com/playlist?list=PLcdCk5ljWQ-p3t9E_vPcGzZMGLoAeRUO5) |
| Dr.AmrOkasha | Deep and comprehensive course | Free | [YouTube](https://www.youtube.com/playlist?list=PL9Wuw9rXYbzA2qrRg26qtFAg792p23pv7) |

---

## What Comes Next

Understanding Agile means you can now navigate a professional team — and with the technical foundation from Topics 00–12 on top of that, you're a **Junior Backend .NET Developer**. The next step is the reusable solutions professional developers reach for when code gets complex: **Design Patterns** — the classic solutions to recurring design problems, and when to use (and not use) each.

[→ 14. Design Patterns](../14-design-patterns.md)