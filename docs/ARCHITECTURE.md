# Architecture

`dr_mysore_agent` is a local agent CLI for repository study and safe code assistance.

## System Overview

The application is intentionally small in scope. It should have five main layers:

1. CLI front end
2. conversation runtime
3. tool registry
4. policy and audit layer
5. storage and session layer

The model should never talk directly to the filesystem, shell, or network. It should only request tools. The runtime should decide whether a tool call is allowed.

## Suggested Module Layout

- `app/`
  - entrypoint and command parsing
- `runtime/`
  - conversation loop, tool dispatch, session handling
- `tools/`
  - file search, file read, patch drafting, diff rendering, optional shell
- `policy/`
  - permission mode, approval checks, workspace boundaries
- `audit/`
  - transcripts, tool logs, decision records
- `storage/`
  - session files, cached analysis, repo metadata
- `docs/`
  - design and operational guidance

## Primary Data Flow

1. User submits a request against a specific repository root.
2. The CLI constructs a session context with workspace path, policy, and model settings.
3. The model requests one or more tools.
4. The runtime validates each tool request against policy.
5. Approved tools run in the smallest possible scope.
6. Outputs are recorded in the audit trail.
7. The model synthesizes a response or patch proposal.

## Tool Model

The initial tool surface should stay narrow:

- `read_file`
- `list_files`
- `search_code`
- `read_diff`
- `draft_patch`
- `explain_change`
- `run_command` only behind explicit approval

Any network-capable tool should be opt-in and clearly labeled.

## Permission Model

Recommended modes:

- `read-only`
- `workspace-write`
- `dangerous`
- `prompt`

The default should be `read-only`.

Rules:

- reads may happen by default
- writes require explicit escalation
- shell execution requires explicit escalation
- remote requests require explicit escalation
- plugin loading should be disabled unless trusted

## Session Model

Each session should persist:

- user prompt
- repository root
- model choice
- permission mode
- tool calls and outputs
- approvals and denials
- final response

This makes the app inspectable and debuggable after the fact.

## Study-Oriented Workflows

The app should support three high-value workflows:

- repository overview
- diff review
- patch planning

Those workflows are enough to make the system useful without turning it into a general-purpose autonomous agent platform.

## Non-Goals

- no hidden background workers
- no unattended autopilot
- no arbitrary plugin marketplace
- no always-on remote triggers
- no default full-access shell

## Success Criteria

The architecture is good if:

- a user can understand the trust boundary in one minute
- every tool call is explainable
- sessions can be replayed
- dangerous actions are rare and explicit
- the codebase stays small enough to audit manually
