# Study Guide

This document explains what `dr_mysore_agent` is trying to learn from `claw-code`, and what it is deliberately not copying.

## Why Study `claw-code`

`claw-code` is useful as a reference because it demonstrates several important ideas in one place:

- a terminal-native agent UX
- a unified tool dispatch layer
- session persistence and resume
- permission-gated command execution
- plugin and MCP extension points
- a clean separation between model client and runtime loop

For a builder, the value is not the branding. The value is the system shape.

## What To Borrow

- The idea of a single conversation runtime that owns session state and tool dispatch.
- The idea of a normalized tool registry with schemas and permission requirements.
- The idea of layered configuration with workspace and user scope.
- The idea of resumable sessions with explicit transcript storage.
- The idea of strong documentation around operational modes.

## What To Reject

- Defaulting to unrestricted shell access.
- Treating plugins as a casual extension mechanism.
- Building hidden background autonomy into the core product.
- Making remote triggers or networked actions appear harmless.
- Letting documentation drift away from the implementation.

## Core Questions For The New App

1. What is the smallest useful agent interface for code review and repository analysis?
2. Which actions should be local-only?
3. Which actions should require explicit approval every time?
4. Which actions should be impossible without a deliberate opt-in?
5. How do we make every execution step inspectable after the fact?

## Recommended Study Order

1. Read [Architecture](ARCHITECTURE.md) to understand the target system.
2. Read [Hardening](HARDENING.md) to understand the safety constraints.
3. Compare the design back to `claw-code` and note where the new app is narrower.
4. Validate that every planned capability has a clear trust boundary.

## Practical Outcome

If the study is done well, the output should be a simpler agent shell that can:

- inspect a repository
- explain what it found
- propose a patch
- wait for approval before changing anything

That is enough for most engineering workflows. It is also much easier to secure than a fully autonomous agent platform.
