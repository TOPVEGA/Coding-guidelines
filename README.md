> **VEGA — Official Edition**  
> Copyright © 2026 VEGA. All rights reserved.  
> Maintained by [VEGA](https://github.com/TOPVEGA).

# VEGA Coding Guidelines

A practical instruction set for coding agents, designed to produce careful, simple, focused, and verifiable software changes.

English | [简体中文](./README.zh.md)

## What this project improves

Coding agents can make avoidable mistakes when they silently guess requirements, introduce unnecessary complexity, modify unrelated code, or stop before checking whether the requested outcome works. VEGA's guidelines address these risks through four operating principles.

| Principle | Purpose |
|---|---|
| **Think Before Coding** | Make assumptions visible and clarify ambiguity. |
| **Simplicity First** | Prefer the smallest complete solution. |
| **Surgical Changes** | Limit edits to what the task requires. |
| **Goal-Driven Execution** | Define success criteria and verify the result. |

## The four principles

### 1. Think Before Coding
**Do not guess silently. Surface uncertainty and tradeoffs.**
- State assumptions explicitly; ask when a missing detail changes the solution.
- Present materially different interpretations instead of choosing silently.
- Explain simpler alternatives and push back on unnecessary complexity.
- Stop and clarify when requirements conflict or remain unclear.

### 2. Simplicity First
**Use the minimum implementation that fully solves the problem.**
- Do not add features that were not requested.
- Avoid abstractions for one-off use.
- Do not add speculative flexibility or configuration.
- Handle realistic failure cases without designing for impossible scenarios.
- Simplify code when a shorter design is equally clear and reliable.

### 3. Surgical Changes
**Change only what the task requires.**
- Do not refactor unrelated code, comments, or formatting.
- Match the existing project style.
- Report unrelated issues rather than silently expanding scope.
- Clean up only unused code made obsolete by your own changes.
- Ensure every changed line supports the requested outcome.

### 4. Goal-Driven Execution
**Define observable success criteria and verify them.**

| Request | Verifiable approach |
|---|---|
| Add validation | Write or update tests for invalid inputs, then make them pass. |
| Fix a bug | Reproduce it with a test, then verify the fix. |
| Refactor a component | Run relevant tests before and after the change. |

For multi-step work, provide a short plan and a verification check for each step. Continue until the checks pass or clearly report what remains blocked.

## Install and use

### Claude Code
Copy [`CLAUDE.md`](./CLAUDE.md) into the root of your project, or merge its guidance with your existing instructions.

### Cursor
This repository includes a Cursor rule at [`.cursor/rules/vega-guidelines.mdc`](./.cursor/rules/vega-guidelines.mdc). Open the repository in Cursor and confirm the rule is enabled.

### Other coding agents
Use the instruction file supported by your tool and copy the contents of [`CLAUDE.md`](./CLAUDE.md) into it.

## How to recognize success

- Diffs contain fewer unrelated edits.
- Implementations avoid speculative abstractions.
- Clarifying questions happen before risky assumptions become code.
- Changes include relevant tests or other concrete verification.

## Customization

Merge these guidelines with project-specific requirements. Keep the root instruction file, Cursor rule, and reusable skill aligned when updating the four principles.


### 👨‍💻 Credits

- **Project Brand:** VEGA & Logic
- **Developer  in source:** [@TopVeGa](https://t.me/TopVeGa)


<!-- ═══════════════════════════════════════════════════════════════════════ --><!--                       Copyright | Footer                              --><!-- ═══════════════════════════════════════════════════════════════════════ --><div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:3B82F6,100:0F172A&height=4&width=40%&section=header" />
  <br><br>  <p style="color: #9CA3AF; font-size: 14px;">
    <b style="color: #3B82F6;">Brand:</b> VEGA &amp; Logic &nbsp;|&nbsp;
    <b style="color: #3B82F6;">Copyright:</b> © 2015 - 2025
  </p>
  <p style="color: #6B7280; font-size: 12px;">
  </p>
</div><br><!-- Smooth Gradient Footer Background --><img src="https://capsule-render.vercel.app/api?type=waving&color=0:3B82F6,50:1E3A8A,100:0F172A&height=120&section=footer" width="100%" /></div>
