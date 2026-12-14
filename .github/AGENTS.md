<!-- AI-READY:START progressive-disclosure -->
# Agent Guide

## Start Here

1. Read this file first — it is the entry point for all agent navigation.
2. Match your task to a route in the Task Router below.
3. Read only the referenced guidance for that route — do not browse the entire repository.
4. Inspect the relevant code before creating new patterns. No test project exists, so there are no adjacent tests.
5. Run the narrowest applicable validation (`dotnet build HackerRankPractices.sln`) before anything broader.

## Task Router

| Task | Read first | Inspect | Validate |
|---|---|---|---|
| Build, run, or test the project | [`README.md`](../README.md), [`Problem Solving Basic/AGENTS.md`](<../Problem Solving Basic/AGENTS.md>) | `HackerRankPractices.csproj`, `HackerRankPractices.sln`, `Problem Solving Basic/Program.cs` | `dotnet build HackerRankPractices.sln`; `dotnet run --project HackerRankPractices.csproj` |
| Add or change a practice solution, bug fix, or refactoring | [`README.md`](../README.md), [`Problem Solving Basic/README.md`](<../Problem Solving Basic/README.md>), [`Problem Solving Basic/AGENTS.md`](<../Problem Solving Basic/AGENTS.md>) | `Problem Solving Basic`, `Problem Solving Basic/Program.cs` | `dotnet build HackerRankPractices.sln` |
| Documentation change | [`README.md`](../README.md), [`CONTRIBUTING.md`](../CONTRIBUTING.md) | `README.md`, `Problem Solving Basic/README.md`, `.github/AGENTS.md`, `Problem Solving Basic/AGENTS.md` | Confirm every relative link resolves |
| Dependency or target framework change | [`README.md`](../README.md) | `HackerRankPractices.csproj`, `HackerRankPractices.sln` | `dotnet build HackerRankPractices.sln` |

## Repository Map

| Area | Purpose | Guidance |
|---|---|---|
| `.` (repository root) | Project and solution files, repository-level documentation | [`README.md`](../README.md), [`CONTRIBUTING.md`](../CONTRIBUTING.md) |
| `Problem Solving Basic/` | HackerRank practice solutions in C# (one file per problem), `Program.cs` entry point, and a reference image | [`Problem Solving Basic/README.md`](<../Problem Solving Basic/README.md>), [`Problem Solving Basic/AGENTS.md`](<../Problem Solving Basic/AGENTS.md>) |

## Global Constraints

- Follow the contribution process and coding conventions in [`CONTRIBUTING.md`](../CONTRIBUTING.md).
- Work from the repository root: build with `dotnet build HackerRankPractices.sln`. No test framework is configured, so a successful build is the available validation.
- Do not rename existing files or namespaces as a side effect of other changes. `FlippingMatrix.cs` declares namespace `HackerRankPractices.SubMatrixSum` on purpose; the reference image keeps its on-disk name `Mazimize Submatrix sum.jpg`. In prose, write "Maximize Submatrix sum".
- Do not commit `bin/` or `obj/`.
- Do not expand acronyms or project shorthand unless the repository documents their meaning.
- Do not duplicate content already in a folder README — cross-reference instead.

## Documentation Update Rules

- Update `Problem Solving Basic/README.md` and `Problem Solving Basic/AGENTS.md` when adding or removing a solution file there.
- Regenerate this file with the AI Ready workflow when the repository structure changes significantly.
- Preserve all content outside the `<!-- AI-READY:START/END progressive-disclosure -->` markers.
<!-- AI-READY:END progressive-disclosure -->
