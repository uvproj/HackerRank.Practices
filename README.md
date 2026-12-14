# HackerRank.Practices

A personal collection of HackerRank practice solutions written in C#. Each problem lives in its own source file with its own namespace, and a small entry point selects which solution runs.

## Table of Contents

- [Overview](#overview)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Architecture](#architecture)
- [Development](#development)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Known Issues](#known-issues)

## Overview

| Item | Value |
|---|---|
| Language | C# |
| Target framework | `netcoreapp3.1` |
| Build system | `dotnet` (SDK-style `HackerRankPractices.csproj`, solution `HackerRankPractices.sln`) |
| Package manager | NuGet (no package dependencies) |
| Output type | Console application (`Exe`) |
| Tests | None detected |

## Getting Started

### Prerequisites

- **C# language version:** not set explicitly; the compiler default for the `netcoreapp3.1` target framework applies.
- **.NET SDK:** the project targets `netcoreapp3.1`, so the .NET Core 3.1 runtime is required to run it. Install the .NET SDK from the [.NET download page](https://dotnet.microsoft.com/download/dotnet). Note that .NET Core 3.1 is out of support, and newer SDKs print an `NETSDK1138` warning when building it.

### Clone and build

```bash
git clone <repository-url>
cd HackerRank.Practices
dotnet build HackerRankPractices.sln
```

The build was verified with the .NET SDK 10.0 and completes with only the `NETSDK1138` out-of-support warning.

## Usage

### Run

```bash
dotnet run --project HackerRankPractices.csproj
```

Most solutions follow the HackerRank template: they read input from standard input and write results to the file named by the `OUTPUT_PATH` environment variable. Set `OUTPUT_PATH` before running them:

```bash
printf '1\n2\n112 42 83 119\n56 125 56 49\n15 78 101 43\n62 98 114 108\n' \
  | OUTPUT_PATH=/tmp/out.txt dotnet run --project HackerRankPractices.csproj
cat /tmp/out.txt
```

This sample feeds the currently active problem (`SubMatrixSum`) and prints `383`.

If only a newer runtime (for example .NET 10) is installed, running fails because the 3.1 runtime is missing. Allow the app to roll forward to the newer runtime:

```bash
DOTNET_ROLL_FORWARD=Major dotnet run --project HackerRankPractices.csproj
```

### Select a problem

`Problem Solving Basic/Program.cs` calls one solution at a time. Comment or uncomment the call you want:

```csharp
public static void Main(String[] args)
{
    //PlusMinus.Solution.Run(args);
    //MiniMaxSum.Solution.Run(args);
    //FlippingBits.Solution.Run(args);
    //DiagonalDifference.Solution.Run(args);
    //CountingValleys.Solution.Run(args);
    SubMatrixSum.Solution.Run(args);
}
```

## Configuration

The project has no configuration files or settings. The only runtime settings are environment variables:

| Variable | Purpose | Required |
|---|---|---|
| `OUTPUT_PATH` | File that HackerRank-template solutions write their result to | Yes, for solutions that write output |
| `DOTNET_ROLL_FORWARD` | Set to `Major` to run the `netcoreapp3.1` app on a newer installed runtime | Only if the 3.1 runtime is not installed |

The target framework is set in `HackerRankPractices.csproj`.

## Project Structure

```text
HackerRank.Practices/
├── HackerRankPractices.csproj      # Console app, netcoreapp3.1
├── HackerRankPractices.sln         # Solution file
└── Problem Solving Basic/          # All C# source files
    ├── Program.cs                  # Entry point (selects the active problem)
    ├── PlusMinus.cs
    ├── MiniMaxSum.cs
    ├── FlippingBits.cs
    ├── DiagonalDifference.cs
    ├── CountingValleys.cs
    ├── DivisibleSumPairs.cs
    ├── CamelCase.cs
    ├── FlippingMatrix.cs           # Namespace: HackerRankPractices.SubMatrixSum
    ├── SortingAlgorithms.cs        # Sorting practice code
    ├── Class1.cs                   # Namespace: HackerRankPractices.EmployeeManagement
    └── Mazimize Submatrix sum.jpg  # Reference image for the submatrix sum problem
```

> The reference image's actual filename on disk is `Mazimize Submatrix sum.jpg`, which contains a spelling error. It is referred to as "Maximize Submatrix sum" in prose, and the file has not been renamed.

## Architecture

`HackerRankPractices.csproj` has no explicit `Compile` entries, so the SDK default globbing compiles every `*.cs` file under the project directory into one executable. `Program.cs` is the only entry point, and it delegates to one `Solution.Run(args)` per problem namespace.

```mermaid
flowchart TD
    Main["Program.cs<br/>HackerRankPractices.Solution.Main"] -->|calls one at a time| Run["&lt;Problem&gt;.Solution.Run(args)"]
    Run --> PM[PlusMinus]
    Run --> MM[MiniMaxSum]
    Run --> FB[FlippingBits]
    Run --> DD[DiagonalDifference]
    Run --> CV[CountingValleys]
    Run --> SMS["SubMatrixSum<br/>(FlippingMatrix.cs)"]
    Input[/"Standard input"/] --> Run
    Run --> Output[/"File at OUTPUT_PATH"/]
```

`DivisibleSumPairs.cs` and `CamelCase.cs` define their own `Solution` classes but are not currently called from `Program.cs`. `SortingAlgorithms.cs` and `Class1.cs` are standalone practice code that is not wired into the entry point.

## Development

For task-specific repository navigation, see [`.github/AGENTS.md`](.github/AGENTS.md).

Conventions observed in the existing code:

- One file per problem, with the namespace `HackerRankPractices.<Problem>`.
- Each problem exposes a `Solution` class with a static `Run(string[] args)` method (or the HackerRank-provided `Main` body moved into `Run`).
- Helper logic goes in a `Result` class alongside `Solution`, matching the HackerRank template.
- Files use 4-space indentation and braces on their own lines.

To add a new problem:

1. Create `Problem Solving Basic/<ProblemName>.cs` with namespace `HackerRankPractices.<ProblemName>` and a `Solution.Run(string[] args)` method.
2. Add a call to `<ProblemName>.Solution.Run(args);` in `Problem Solving Basic/Program.cs` and comment out the others.
3. Verify with `dotnet build HackerRankPractices.sln`.

## Testing

No test project or test framework is configured. Validate changes by building the solution and running the selected problem with sample input:

```bash
dotnet build HackerRankPractices.sln
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `NETSDK1138` warning during build | `netcoreapp3.1` is out of support | Safe to ignore, or retarget the project to a supported framework |
| Run fails because the .NET Core 3.1 runtime is missing | Only a newer runtime is installed | Run with `DOTNET_ROLL_FORWARD=Major`, see [Run](#run) |
| `ArgumentNullException` when a solution finishes | `OUTPUT_PATH` is not set | Set `OUTPUT_PATH` to a writable file path before running |
| Unexpected problem runs, or nothing runs | `Program.cs` calls a different `Solution.Run` than intended | Comment out all calls except the one you want, see [Select a problem](#select-a-problem) |

## Known Issues

- `netcoreapp3.1` is out of support; consider retargeting to a supported framework.
- `FlippingMatrix.cs` declares the namespace `HackerRankPractices.SubMatrixSum`, so the file name and namespace do not match.
- Solutions that write to `OUTPUT_PATH` throw an `ArgumentNullException` if the variable is not set.
