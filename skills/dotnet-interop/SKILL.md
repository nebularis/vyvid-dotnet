---
name: dotnet-interop
description: Use when a C# project calls F# or the reverse, when a signature crosses that boundary, when a C# project fails at run time for want of FSharp.Core, or when a nullness warning appears at the boundary.
---
<!-- SPDX-License-Identifier: MIT -->

# Calling between F# and C#

Find the rows that apply with `vyd find <the boundary problem> --kind standard --tech fsharp`, and read each with `vyd read STANDARD-n`.

- **Name FSharp.Core in every F# project under central package management.** With `ManagePackageVersionsCentrally` the F# SDK drops its implicit reference, and a C# project that references an F# project fails at run time with a `FileNotFoundException` for FSharp.Core. Give each F# project a `PackageReference` with no version, and put the version in `Directory.Packages.props` (STANDARD-2).
- **Let no null cross.** Turn nullness checking on in both languages with warnings as errors, and let no public F# signature admit null. Absence crosses as an option, with extension methods C# reads it by, defined once. A refusal crosses as a union with a `Match` method that takes one function for each case (STANDARD-7).
- **Know what a reflection check sees.** `NullabilityInfoContext` reports an F# option as nullable, since `None` is null at run time, so exempt the option type and check its payload. `Equals(obj)` and `CompareTo(obj)` on records and unions are nullable by the base library and are exempt (STANDARD-8).
