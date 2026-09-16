# 12. Important Topics in .NET — Prompt Engineering & AI Coding

We're in the AI era, and there's no going back. **AI coding assistants** can draft code, explain errors, and refactor large codebases — but they amplify whatever you already have. An engineer with **strong fundamentals plus AI** produces fast, correct, maintainable solutions; an engineer with weak fundamentals plus AI produces confident-looking bugs. This topic is about using AI *well* while keeping the strong foundations this handbook builds.

The roadmap's core message: **stay for the person who understands and knows how to use AI on top of a strong base.**

---

## Why Fundamentals Still Matter Most

An AI assistant is a tool, not a replacement for understanding:

- **You must spot its mistakes** — AI can write plausible-but-wrong async code, misuse DI lifetimes, or generate insecure SQL.
- **You must evaluate its output** — is this the right pattern? Does it follow SOLID? Will it handle edge cases?
- **You must drive it** — a vague prompt returns vague, generic code. Your domain knowledge shapes the request.

The best AI workflow is: *you design, AI drafts, you review and own it.* Never ship code you don't understand — that's how "vibe-coded" applications collapse.

---

## Prompt Engineering Fundamentals

A good coding prompt is concrete and constrained. Compare:

> ❌ "Write a login endpoint."

vs.

> ✅ "In an ASP.NET Core 8 Web API using ASP.NET Core Identity, write a `Login` action in `AuthController` that takes an email/password DTO, validates credentials with `UserManager`/`SignInManager`, returns a JWT built by an injected `TokenService`, and returns `401 Unauthorized` on failure. Use async/await and follow the existing controller style."

The winning prompt includes:

- **Context** — framework, version, project structure.
- **The contract** — exact inputs, expected outputs, error handling.
- **Constraints** — async, follow existing style, use this library.
- **Definition of done** — tests, naming, file placement.

Then **iterate**: run it, read it, and refine the prompt with what you learned.

---

## MCP — Model Context Protocol

**MCP (Model Context Protocol)** is an open standard that lets AI assistants connect to your tools, data, and context in a structured way. In plain terms: MCP gives AI models secure access to things like your codebase index, a database, a browser, or internal docs — so it can *understand* and *act*, not just answer from memory.

- An MCP **server** exposes resources/tools (e.g. "read this file", "run this test").
- The AI **client** uses those tools under strict, user-approved permissions.

The result: AI that can see your actual code and run verification — far more useful for real development than a chat model guessing at your structure.

---

## The AI Coding Assistants

The roadmap lists the leading tools. You don't need all of them — pick the ecosystem that fits your workflow:

| Tool | Best at | Notes |
|------|---------|-------|
| **Claude Code** | Highly agentic, terminal-based coding | The flagship coding agent referenced in the roadmap |
| **Cursor** | AI-native editor | Codebase-aware editing; popular all-rounder |
| **Windsurf** | Agentic development in an editor | Strong agentic flows |
| **Replit** | Browser-based cloud coding | Great for quick prototypes / Vibe Coding |
| **Lovable** | Frontend generation | Excellent for UI-heavy work |

Each changes how you "prompt" a little, but the *principles are the same*: give context, state constraints, review everything it produces.

---

## A Safe, Effective AI Workflow

1. **You design the approach** — outline the architecture, the token flow, the layering.
2. **Use AI to draft** — from your concrete prompt, in your own codebase.
3. **Read every line the AI writes** — do not paste blindly.
4. **Verify** — run it, write/run tests, use the debugger (see the Testing and Debugging topics).
5. **Ask follow-ups** — "why did you choose scoped here?", "where are the failure cases?"
6. **Own the result** — you're accountable for what ships, not the assistant.

---

## Practice Checkpoint

1. Take one method from your Topic 11 project and ask an AI assistant to *review* it — then evaluate whether each suggestion is correct.
2. Prompt it to refactor a controller to use the Repository/UnitOfWork pattern (Topic 12) — and check for DI-lifetime mistakes.
3. Ask it to explain the ASP.NET Core request pipeline, then explain it back yourself.
4. In your own words, write a 3-sentence description of what MCP is and why it matters.
5. Review an AI-generated login/JWT snippet against the security rules in the JWT and Refresh Tokens files — find at least one likely issue it would introduce.
6. Set up one assistant in your editor and use it on a small feature, then a big refactor — compare.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Prompt Engineering | Essential for any developer today | Free | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/) |
| MCP | Widely used now — worth knowing | Free | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/mcp-build-rich-context-ai-apps-with-anthropic/) |
| Claude Code | The best AI coding tool when this roadmap was written | Free | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/claude-code-a-highly-agentic-coding-assistant/) |
| Replit Vibe Coding | Vibe Coding 101 with Replit | Free | [YouTube](https://www.youtube.com/watch?v=jOtYtqHSd1M) |
| Windsurf | Build apps with Windsurf's AI coding agents | Free | [DeepLearning.AI](https://www.deeplearning.ai/short-courses/build-apps-with-windsurfs-ai-coding-agents/) |
| Cursor | The most famous and best of them is Cursor | Free | [YouTube](https://www.youtube.com/watch?v=kcEi_4VCXHw) |
