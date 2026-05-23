# AGENTS.md

## Project Context
This is application built with net10.0.

## Stack
- net10.0

<!--#if (CodeRepositoryEngine != "No repository") -->
## Repository
Repository type: __CodeRepositoryEngine__

<!--#if (CodeRepositoryProjectName != "") -->
Project name: __CodeRepositoryProjectName__
<!--#endif -->
Repository name: __CodeRepositoryName__

## Branch Workflow

When the user asks for code or documentation changes that should be implemented on a branch, follow the workflow in `docs/workflows/agent-work-item-workflow.md`. If the user provides an work item ID, include the specific steps from that workflow.

## Git And Editing

- Keep changes scoped to the requested task.
- Do not rewrite unrelated files.
- Do not revert user changes unless explicitly asked.
- Prefer small, readable edits over broad refactors.
- Preserve existing style unless there is a clear reason to change it.
<!--#endif -->

## Engineering Guidelines

- Keep changes scoped to the feature being worked on.
- Write code with SOLID principles in mind. Especially:
	- methods should be short,
	- methods should not have more than 5 parameters, unless user wants that,
	- methods should have only one responsibility
	- classes should have only one responsibility
	- follow the open/closed principle
	- where available, use dependency injection
	- do not repeat the code. If you must use a part of code that is somewhere else, try to extract a method and use that.
- Prefer simple, idiomatic ASP.NET Core code over speculative abstractions, unless abstractions are required to keep the code clean and testable.
- Preserve `Nullable` and `ImplicitUsings` conventions unless there is a deliberate reason to change them.
- When adding generated-project docs or agent instructions, write them for the developer who will consume the generated API project, not for the maintainer of this repository.

