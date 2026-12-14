# Agent Guide: Problem Solving Basic

Folder-level guidance for AI agents working in `Problem Solving Basic/`. It adds to, and does not replace, the repository-wide guide.

- Repository-wide routing and constraints: [`../.github/AGENTS.md`](../.github/AGENTS.md)
- Folder reference (file table, patterns, troubleshooting): [`README.md`](README.md)
- Contribution process: [`../CONTRIBUTING.md`](../CONTRIBUTING.md)

## Scope

All C# source for the repository lives here, compiled by `../HackerRankPractices.csproj`. The project has no explicit `Compile` entries, so SDK default globbing compiles every `*.cs` file. A syntax error in any file breaks the whole build.

Project and solution files belong in the repository root, not here.

## Add a New Solution

1. Create `ProblemName.cs` (PascalCase problem name) in this folder.
2. Declare namespace `HackerRankPractices.ProblemName`; keep the file name and namespace consistent.
3. Put the HackerRank-provided helper logic in a `Result` class and the input/output handling in a `Solution` class with `public static void Run(string[] args)`.
4. In `Program.cs`, add `ProblemName.Solution.Run(args);` and comment out the other calls. Only one call is active at a time.
5. Build from the repository root (see below).
6. Add a row for the new file to the Key Files table in [`README.md`](README.md).

## Modify an Existing Solution

- Read the target file and `Program.cs` first.
- Keep the HackerRank-provided boilerplate comments, such as `Enter your code here. Read input from STDIN. Print output to STDOUT.`
- Keep the existing `Run` signature. `DivisibleSumPairs.cs` and `CamelCase.cs` use a parameterless `Run()`; do not change this as a side effect.
- `FlippingMatrix.cs` declares namespace `HackerRankPractices.SubMatrixSum`. This is the active problem in `Program.cs`. Renaming the file or the namespace is a separate change.
- `SortingAlgorithms.cs` and `Class1.cs` are not called from `Program.cs`. `Class1.cs` has inconsistent indentation; do not use it as a style reference.

## Build and Run

Run these from the repository root, not from this folder:

```bash
dotnet build HackerRankPractices.sln
dotnet run --project HackerRankPractices.csproj
```

- Most solutions read standard input and write to the file named by the `OUTPUT_PATH` environment variable. Without it they throw `ArgumentNullException`.
- The project targets `netcoreapp3.1`. Building with a newer SDK prints warning `NETSDK1138`, which is expected. Running with only a newer runtime needs `DOTNET_ROLL_FORWARD=Major`.
- No test project exists. A build with `0 Error(s)` is the available validation; do not add new warnings.

## Conventions

- 4-space indentation, braces on their own lines; follow the surrounding file if it differs.
- Namespaces, classes, and methods use PascalCase; locals and parameters use camelCase.
- Existing source files are UTF-8 with a byte order mark; keep that encoding when editing them.
- Keep diffs focused; do not reformat unrelated files.

## Files to Leave Alone

- `Mazimize Submatrix sum.jpg`: the on-disk name contains a spelling error. Do not rename it. Use "Maximize Submatrix sum" in prose and the real filename in links.
- Do not expand acronyms or project shorthand found in the code unless the repository documents their meaning.
