# Hardening

This document defines the safety bar for `dr_mysore_agent`.

## Threat Model

Assume:

- the model will occasionally suggest unsafe actions
- users will run the app against repositories they care about
- tool outputs may contain malicious content from codebases or documents
- remote dependencies and plugins are untrusted by default

## Required Controls

### 1. Default To Read Only

The default mode must be `read-only`.

### 2. Explicit Workspace Root

Every session must bind to a single repository root.
Tools must reject paths outside that root.

### 3. Canonical Path Checks

File operations must resolve paths before execution.
Symlink escapes and `..` traversal must be blocked.

### 4. Separate Policy From Capability

The fact that a tool exists does not mean it is allowed.
Policy must be checked before execution, not after.

### 5. No Silent Shell

Shell execution should never happen implicitly.
It should require a visible approval step and show the exact command.

### 6. No Trust-On-Install Plugins

Plugins should be disabled in the first version.
If they are added later, they must require local trust, pinning, and manifest review.

### 7. Audit Everything

Log:

- tool name
- tool input
- policy decision
- output summary
- timestamps

### 8. Constrain Network Access

Network tools should be opt-in and ideally absent from the first release.
If introduced later, they should be clearly labeled as remote actions.

## Implementation Rules

- prefer allowlists over denylists
- cap output size for file reads and command output
- cap execution time for any shell tool
- make approvals one-shot unless the user explicitly opts into persistence
- keep all defaults conservative

## Release Checklist

Before publishing the repo:

- verify default mode is read-only
- verify workspace escape checks
- verify tool audit logs are emitted
- verify shell tools are disabled or approval-gated
- verify no plugin loader is active by default
- verify the docs match the code exactly

## Operational Advice

If a feature is hard to explain in one sentence, it is probably too powerful for v1.
If a feature requires a long trust paragraph, it should be disabled until the model is solid.
