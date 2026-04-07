# dr_mysore_agent

`dr_mysore_agent` is a local-first, research-oriented agent CLI inspired by `claw-code`, but designed to be narrower, safer, and easier to reason about.

The goal is not to build an always-on autonomous swarm. The goal is to provide a disciplined assistant for codebase work:

- summarize repositories and diffs
- inspect files and search code
- draft patches with explicit approval
- run bounded commands in a controlled workspace
- keep a durable audit trail of decisions and tool use

The companion docs describe the intended study model, architecture, and hardening posture.

## Design Principles

- `workspace-first`: every action is scoped to an explicit repository root
- `least-privilege`: default permission mode is read-only
- `explicit approval`: writes, shell execution, and remote network calls require clear elevation
- `auditable`: every tool call and model response is recorded
- `narrow scope`: no hidden background autonomy, no silent self-propagating agents
- `portable`: simple local CLI, easy to run in a terminal or from a script

## Documentation

- [Study Guide](docs/STUDY.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Hardening](docs/HARDENING.md)

## Intended Use

This app is for:

- analyzing codebases
- preparing engineering notes
- drafting safe edits
- comparing implementations and documenting tradeoffs

It is not intended to:

- run unattended destructive jobs
- install arbitrary plugins from untrusted sources
- default to unrestricted shell access
- act as a fully autonomous background orchestrator

## Repository Status

This repository currently defines the documentation and intended system design for `dr_mysore_agent`.
