---
name: dotnet
description: Use when asking how to do something in a .NET project, in F# or C#, such as restoring packages, testing, calling between F# and C# or setting up a build, before any of the more specific dotnet skills applies.
---
<!-- SPDX-License-Identifier: MIT -->

# dotnet

Run `vyd recipe run how-to-in-dotnet "<question>"` in the folder of the work, and read the entries it returns. The register is `standards.md`, and each row says what was run and on which SDK.

Load the skill that matches the work.

- `dotnet-testing` for writing or changing tests, choosing between a property, a model and an example, and a `dotnet test` that finds no tests.
- `dotnet-interop` for a signature that crosses between F# and C#, and for a nullness warning at that boundary.
- `dotnet-build` for adding or moving a package, a locked restore that fails, a build that differs between Linux and Windows, continuous integration and installing the SDK.

A row holds for the versions it names. Where a project uses another SDK, run the row's commands again before relying on it.
