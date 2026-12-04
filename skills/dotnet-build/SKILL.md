---
name: dotnet-build
description: Use when adding or moving a package, when a restore fails in locked mode, when a build differs between Linux and Windows, when setting up continuous integration for a .NET repository, when choosing a solution file, or when installing the SDK in a container.
---
<!-- SPDX-License-Identifier: MIT -->

# Building a .NET repository

Find the rows that apply with `vyd find <the build problem> --kind standard --activity dependency-management`, and read each with `vyd read STANDARD-n`.

## Packages and restore

- **Lock files.** Set `RestorePackagesWithLockFile`, restore with `dotnet restore --locked-mode` everywhere, and move a version with `dotnet restore --force-evaluate`, the one command that rewrites the lock files (STANDARD-3).
- **A locked restore that fails on one platform with NU1403** is the SDK's own copy of FSharp.Core, whose content hash differs from the published package's. Set `DisableImplicitLibraryPacksFolder` to `true` in `Directory.Build.props` so every platform restores the published package (STANDARD-1).
- **F# under central package management** needs an unversioned `PackageReference` to FSharp.Core in each F# project, and the version in `Directory.Packages.props` (STANDARD-2).

## Solution and SDK

- **Use `.slnx`**, the SDK 10 solution format, which the CLI builds through and Ionide in VS Code opens (STANDARD-12).
- **Where no package carries the SDK**, install the pinned version with `dotnet-install.sh --jsonfile global.json`. It needs `dot.net` and `builds.dotnet.microsoft.com` (STANDARD-13).

## Continuous integration

- **Pin each action by commit**, since a version tag can be moved, and grant a workflow only the permissions it needs. Restore, build and test need `contents: read` alone (STANDARD-14).
