# Contributing to HackerRank.Practices

Thank you for your interest in contributing! This repository is a collection of C# solutions to HackerRank practice problems. This document explains how to propose changes.

> For task routing, begin with `.github/AGENTS.md`. For local subsystem rules,
> follow the README in the affected directory. This document governs contribution
> process, review expectations, and repository-wide development practices.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Testing Requirements](#testing-requirements)
- [Submitting Changes](#submitting-changes)
- [Reporting Issues](#reporting-issues)
- [Community](#community)

## Code of Conduct

This repository has no separate code of conduct document. Be respectful and constructive in issues, pull requests, and reviews.

## Getting Started

### Prerequisites

- .NET SDK capable of building a `netcoreapp3.1` project (the project file sets `<TargetFramework>netcoreapp3.1</TargetFramework>`)
- Git installed and configured
- A GitHub account (the `origin` remote is `https://github.com/uvproj/HackerRank.Practices`)

> **Note**: `netcoreapp3.1` is out of support, and building with a newer SDK prints warning `NETSDK1138`. The build still succeeds; the warning is expected.

### Fork and Clone

1. **Fork the repository** on GitHub.

2. **Clone your fork:**

```bash
git clone https://github.com/<your-account>/HackerRank.Practices.git
cd HackerRank.Practices
```

3. **Add the upstream remote:**

```bash
git remote add upstream https://github.com/uvproj/HackerRank.Practices
```

4. **Create a branch** for your work (the default branch is `master`):

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/short-description
```

### Set Up Development Environment

The solution is `HackerRankPractices.sln`, containing one project, `HackerRankPractices.csproj`. There are no NuGet package dependencies to install beyond the implicit restore performed by `dotnet build`.

Verify your setup:

```bash
dotnet build HackerRankPractices.sln
# Expected: "Build succeeded." with 0 Error(s)
```

Run the application:

> **Note**: This command has not been verified in the current environment. Only a .NET 10 runtime was available when this document was written, and the project targets `netcoreapp3.1`, so running requires a matching runtime.

```bash
dotnet run --project HackerRankPractices.csproj
```

## Development Workflow

### Repository Layout

- `HackerRankPractices.csproj` / `HackerRankPractices.sln` - project and solution files at the repository root
- `Problem Solving Basic/` - all C# source files, one file per problem, plus `Program.cs` (the entry point)

The project file has no explicit `Compile` entries, so every `*.cs` file under the repository root is compiled by default SDK globbing. A syntax error in any file breaks the whole build.

### Branch Naming Convention

- `feature/short-description` - new solutions or features
- `fix/short-description` - bug fixes in an existing solution
- `docs/what-changed` - documentation updates
- `refactor/what-changed` - code refactoring

### Keep Your Fork Updated

```bash
git fetch upstream
git checkout master
git merge upstream/master
git push origin master
```

### Adding or Changing a Solution

Existing solution files follow this pattern (see `Problem Solving Basic/PlusMinus.cs`, `MiniMaxSum.cs`, `FlippingBits.cs`, `DiagonalDifference.cs`, `CountingValleys.cs`):

1. Create one file per problem in `Problem Solving Basic/`, named after the problem in PascalCase (for example, `CountingValleys.cs`).
2. Declare the namespace `HackerRankPractices.<ProblemName>`.
3. Put the HackerRank-provided helper logic in a `Result` class and the input/output handling in a `Solution` class with a `public static void Run(string[] args)` method.
4. To run a problem, add or uncomment the matching call in `Problem Solving Basic/Program.cs`. Only one call is active at a time, for example:

```csharp
//CountingValleys.Solution.Run(args);
SubMatrixSum.Solution.Run(args);
```

Some files deviate from this pattern: `CamelCase.cs` and `DivisibleSumPairs.cs` expose `Run()` with no parameters, and `Class1.cs` (namespace `HackerRankPractices.EmployeeManagement`) and `SortingAlgorithms.cs` are not shaped like HackerRank submissions. When adding new code, prefer the `Run(string[] args)` pattern above.

Keep the namespace and file name consistent. `FlippingMatrix.cs` currently declares `HackerRankPractices.SubMatrixSum`; do not copy that mismatch.

### Making Changes

1. Work in your feature branch.
2. Make focused commits, one logical change each:

```bash
git add "Problem Solving Basic/CountingValleys.cs"
git commit -m "Add CountingValleys solution"
```

### Commit Message Guidelines

The existing history uses short, imperative, sentence-style subjects (for example, `Add project files.` and `Reorganized to remove ConsoleApp1 folder`). Follow that style:

- Use the imperative mood ("Add solution", not "Added solution")
- Keep the first line at or below 50 characters where practical
- Describe what changed and, if not obvious, why
- Reference issues or pull requests when applicable

## Coding Standards

### Style Guide

No formatter or analyzer configuration (such as `.editorconfig`) exists in the repository. Follow the conventions observable in the existing source files:

**General:**
- Use 4 spaces for indentation
- Opening braces on a new line (Allman style)
- `using` directives at the top of the file, before the `namespace` declaration
- Source files are saved as UTF-8 with a byte order mark (BOM); keep this encoding when editing existing files
- Prefer expression-bodied members for one-line helpers (for example, `IsUpper` in `CamelCase.cs`)
- Use string interpolation for formatted output (for example, in `Class1.cs`)

**Naming Conventions:**

- Namespaces, classes, and methods: PascalCase (`HackerRankPractices.CamelCase`, `SplitToken`)
- Local variables and parameters: camelCase (`splitTokens`, `tokenPart`)
- Properties: PascalCase (`FirstName`, `Company`)

**Comments:**

- Comments are sparse. Keep the HackerRank-provided boilerplate comments (for example, `Enter your code here. Read input from STDIN. Print output to STDOUT.`) where they were part of the original template.
- Explain non-obvious algorithm choices in a short comment rather than long prose.

> **Note**: Indentation in `Class1.cs` is inconsistent. Do not use it as a formatting reference.

### Linting and Formatting

No lint or format tooling is configured. Before committing, run the build:

```bash
dotnet build HackerRankPractices.sln
```

Optionally, if you have the `dotnet format` tool available, run it only on files you changed. Do not reformat unrelated files, to keep diffs reviewable.

## Testing Requirements

This repository has no test project, no test framework, and no continuous integration configuration. The validation step for every change is a successful build:

```bash
dotnet build HackerRankPractices.sln
```

In addition:

- Confirm the build reports `0 Error(s)`. Do not introduce new warnings.
- If you add or change a solution, run it against the HackerRank sample input when your environment can run the `netcoreapp3.1` target, and note the result in your pull request.
- Adding a test project is welcome but should be proposed in an issue first.

## Submitting Changes

### Before You Submit

- [ ] `dotnet build HackerRankPractices.sln` succeeds
- [ ] Only the intended files are changed (do not commit `bin/` or `obj/`; they are covered by `.gitignore`)
- [ ] Namespace, file name, and `Run` signature follow the pattern in [Adding or Changing a Solution](#adding-or-changing-a-solution)
- [ ] Documentation is updated if behavior or structure changed

### Pull Request Process

1. Push your branch to your fork:

```bash
git push origin feature/your-feature-name
```

2. Open a pull request against `master` on `uvproj/HackerRank.Practices`.
3. Describe the problem solved or change made, and how you validated it (build output, sample input results).
4. Respond to review feedback with additional commits, then keep the branch up to date with `master`.

### Review Expectations

- Reviewers check that the build passes, the change is focused, and the code follows the conventions above.
- Because no automated checks run, reviewers rely on the build result you report in the pull request.

## Reporting Issues

Open an issue at <https://github.com/uvproj/HackerRank.Practices/issues> and include:

- A clear title and description
- The file or problem affected
- Steps to reproduce, including the input used
- Expected and actual output
- Your .NET SDK and runtime versions

## Community

Questions and suggestions are welcome through GitHub issues on the repository. See the main [README.md](README.md) for project overview information.
