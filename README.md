<!-- SPDX-License-Identifier: MIT -->

# Vyvid .NET Domain

Вивід: домен розробки застосунків на .NET

This domain holds what we found out about building and testing .NET applications in F# and C#, kept so that any project can use it. It has two parts.

- `standards.md` is the register, `STANDARD-1` to `STANDARD-14`. Each row is one claim, and its Evidence cell says what was run and on which SDK. No row is ratified yet.
- `skills/` holds an entry skill, `dotnet`, which names the recipe `how-to-in-dotnet`, and three skills that point at the rows by identifier. They are `dotnet-testing`, `dotnet-interop` and `dotnet-build`.

A row holds for the versions it names and the platform it was run on, until it is run again. Most were run with SDK 10.0.404 on 2026-12-04, on Linux and on Windows in continuous integration. A project that follows the domain adds its own rows in a register of the same type and names a row of this domain in its Specialises column.

A project names the domain in its `vyvid.toml`, then runs `vyd build`. Facet values this domain adds are in `facets.md`.

## Open

These were not verified, so they are open questions and not standards. Each becomes a row once it has been run.

- Whether a workflow fails on a package with a known advisory, through the SDK's audit with warnings as errors.
- How NSubstitute behaves against F# types.
- Whether Ionide's test explorer finds Expecto tests under Microsoft.Testing.Platform.

[MIT](LICENSE)
