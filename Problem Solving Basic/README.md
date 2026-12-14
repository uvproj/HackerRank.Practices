# Problem Solving Basic

> All C# source for the repository: one file per HackerRank practice problem, the `Program.cs` entry point, and a reference image.

## Agent Navigation

For repository-wide rules and task routing, start with
[`.github/AGENTS.md`](../.github/AGENTS.md).

For changes in this area:

- Read this README before modifying files here.
- Follow the local boundaries and conventions below.
- Run the validation commands listed in this document.

## Table of Contents

- [Purpose](#purpose)
- [Contents](#contents)
- [Overview](#overview)
- [Usage](#usage)
- [Examples](#examples)
- [Dependencies](#dependencies)
- [Architecture](#architecture)
- [Development Guidelines](#development-guidelines)
- [Common Patterns](#common-patterns)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)
- [Quick Reference](#quick-reference)

## Purpose

This folder holds every `*.cs` file compiled into `HackerRankPractices.csproj` (the project has no explicit `Compile` entries, so SDK default globbing picks up all of them). It contains:

- One source file per practice problem, each in its own namespace.
- `Program.cs`, the only entry point, which selects the active problem.
- `SortingAlgorithms.cs` and `Class1.cs`, standalone practice code that is not called from `Program.cs`.
- A reference image for the Maximize Submatrix sum problem.

The project files (`HackerRankPractices.csproj`, `HackerRankPractices.sln`) live one level up, in the repository root.

## Contents

### File Structure

```mermaid
flowchart LR
    root["📁 Problem Solving Basic/"]:::root
    root --> main["⚙️ Program.cs<br>Entry point, picks active problem"]:::core
    root --> hr["📄 PlusMinus, MiniMaxSum, FlippingBits,<br>DiagonalDifference, CountingValleys,<br>FlippingMatrix, DivisibleSumPairs, CamelCase<br>HackerRank problem solutions"]:::file
    root --> misc["📄 SortingAlgorithms.cs, Class1.cs<br>Standalone practice code"]:::file
    root --> img["🖼️ Mazimize Submatrix sum.jpg<br>Reference image"]:::file
    root --> readme["📘 README.md<br>This file"]:::doc

    classDef root   fill:#e8f4f8,stroke:#5a9ab0,color:#000000
    classDef file   fill:#fff8e8,stroke:#b8a050,color:#000000
    classDef core   fill:#e8f8e8,stroke:#5a9a5a,color:#000000
    classDef doc    fill:#f8e8f8,stroke:#a060a0,color:#000000
```

### Key Files

| File | Namespace | Entry method | Wired into `Program.cs` |
|------|-----------|--------------|--------------------------|
| `Program.cs` | `HackerRankPractices` | `Solution.Main(String[] args)` | n/a (entry point) |
| `PlusMinus.cs` | `HackerRankPractices.PlusMinus` | `Solution.Run(string[] args)` | Commented out |
| `MiniMaxSum.cs` | `HackerRankPractices.MiniMaxSum` | `Solution.Run(string[] args)` | Commented out |
| `FlippingBits.cs` | `HackerRankPractices.FlippingBits` | `Solution.Run(string[] args)` | Commented out |
| `DiagonalDifference.cs` | `HackerRankPractices.DiagonalDifference` | `Solution.Run(string[] args)` | Commented out |
| `CountingValleys.cs` | `HackerRankPractices.CountingValleys` | `Solution.Run(string[] args)` | Commented out |
| `FlippingMatrix.cs` | `HackerRankPractices.SubMatrixSum` | `Solution.Run(string[] args)` | **Active** |
| `DivisibleSumPairs.cs` | `HackerRankPractices.DivisibleSumPairs` | `Solution.Run()` | No |
| `CamelCase.cs` | `HackerRankPractices.CamelCase` | `Solution.Run()` | No |
| `SortingAlgorithms.cs` | `HackerRankPractices` | `SortingAlgorithms.Run()` (instance method; bubble sort demo) | No |
| `Class1.cs` | `HackerRankPractices.EmployeeManagement` | `Solution.Run()` (reads employee records, prints per-company statistics) | No |
| `Mazimize Submatrix sum.jpg` | n/a | n/a | n/a |

> The image's real filename on disk contains a spelling error (`Mazimize`). It is called "Maximize Submatrix sum" in prose, and the file has not been renamed. Keep the on-disk name when linking to it.

## Overview

### What's Inside

- **Problem files** - HackerRank-style solutions, each with a `Solution` class and often a `Result` helper class.
- **Entry point** - `Program.cs` calls one `<Problem>.Solution.Run(args)` at a time.
- **Practice code** - `SortingAlgorithms.cs` and `Class1.cs` are not tied to the entry point.

### Organization Pattern

- Flat layout: no subfolders, so there are no sub-areas with their own README.
- Naming: file name is the PascalCase problem name; namespace is `HackerRankPractices.<Problem>`.
- Dependencies flow one way: `Program.cs` references the problem namespaces; each problem file is self-contained.

## Usage

### When to Add Files Here

- Adding a new HackerRank problem solution (`.cs`).
- Adding reference material for an existing problem (such as the `.jpg`).

### When NOT to Add Files Here

- Project, solution, or build configuration: these belong in the repository root.
- Repository-level documentation: see the root [`README.md`](../README.md).

### Naming Conventions

- **Problem files**: `ProblemName.cs` (for example `PlusMinus.cs`) with namespace `HackerRankPractices.ProblemName`.
- **Entry method**: `public static void Run(string[] args)` on a `Solution` class.
- **Helpers**: a `Result` class beside `Solution`, as in the HackerRank template.
- Note that `DivisibleSumPairs.cs` and `CamelCase.cs` use a parameterless `Run()`.
- **Style**: 4-space indentation, braces on their own lines (follow the surrounding file when it differs).

## Examples

Select the active problem in `Program.cs`:

```csharp
public static void Main(String[] args)
{
    //PlusMinus.Solution.Run(args);
    SubMatrixSum.Solution.Run(args);
}
```

Run it from the repository root (the active problem reads standard input and writes to the file named by `OUTPUT_PATH`):

```bash
printf '1\n2\n112 42 83 119\n56 125 56 49\n15 78 101 43\n62 98 114 108\n' \
  | OUTPUT_PATH=/tmp/out.txt dotnet run --project HackerRankPractices.csproj
```

If only a newer .NET runtime is installed, prefix the command with `DOTNET_ROLL_FORWARD=Major`.

> **Note**: The `dotnet run` commands are documented in the root README and were not re-run while writing this file. `dotnet build` was run and succeeded.

## Dependencies

- Target framework `netcoreapp3.1` (out of support); no NuGet package dependencies.
- Uses only BCL namespaces such as `System`, `System.IO`, `System.Collections.Generic` and `System.Linq`.

## Architecture

```mermaid
flowchart TD
    Main["Program.cs<br>Solution.Main"] -->|one call active| Run["&lt;Problem&gt;.Solution.Run(args)"]
    Run --> Out[/"File at OUTPUT_PATH"/]
    In[/"Standard input"/] --> Run
    Other["SortingAlgorithms.cs, Class1.cs,<br>DivisibleSumPairs.cs, CamelCase.cs"] -.->|not called| Main
```

## Development Guidelines

1. Create `ProblemName.cs` with namespace `HackerRankPractices.ProblemName` and a `Solution.Run(string[] args)` method.
2. In `Program.cs`, add `ProblemName.Solution.Run(args);` and comment out the other calls.
3. Build from the repository root: `dotnet build HackerRankPractices.sln`.

Do not rename existing files or namespaces as a side effect of other changes. `FlippingMatrix.cs` deliberately differs from its namespace (`SubMatrixSum`); renaming either is a separate change.

## Common Patterns

- HackerRank template: a `Result` class with the algorithm and a `Solution` class with the input and output handling (present in `PlusMinus.cs`, `MiniMaxSum.cs`, `FlippingBits.cs`, `DiagonalDifference.cs`, `CountingValleys.cs` and `FlippingMatrix.cs`).
- Output via `new StreamWriter(Environment.GetEnvironmentVariable("OUTPUT_PATH"), true)` in `FlippingBits.cs`, `DiagonalDifference.cs`, `CountingValleys.cs` and `FlippingMatrix.cs`.
- `DivisibleSumPairs.cs` has its `OUTPUT_PATH` writer commented out.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `ArgumentNullException` at run time | `OUTPUT_PATH` is not set | Set `OUTPUT_PATH` to a writable file path |
| Run fails because the 3.1 runtime is missing | Only a newer runtime is installed | Use `DOTNET_ROLL_FORWARD=Major` |
| Build warning `NETSDK1138` | `netcoreapp3.1` is out of support | Expected; does not fail the build |
| New problem does not run | Its call in `Program.cs` is missing or commented out | Add the call and comment out the others |

## Related Documentation

- [Root README](../README.md): build, run, and project overview.
- [Repository agent guide](../.github/AGENTS.md): task routing for AI agents.
- [CONTRIBUTING](../CONTRIBUTING.md): contribution guidelines.

## Quick Reference

```bash
dotnet build HackerRankPractices.sln                  # validate changes (run from repository root)
dotnet run --project HackerRankPractices.csproj       # run the active problem
```

No test project exists, so a successful build is the available validation.
