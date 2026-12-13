---
name: dotnet-verify
description: Use before claiming a .NET change is done. Runs build, tests, analyzers and the repository's own gate, and says what each command actually proves.
---

# .NET verify

`dotnet build && dotnet test` is the floor, not the definition of done.

## Commands, in order

```powershell
dotnet restore                       # only after a package change
dotnet build -warnaserror            # warnings are failures in CI
dotnet test --nologo                 # unit tests
dotnet format --verify-no-changes    # style and analyzer fixes
dotnet list package --vulnerable     # advisories
```

Then the repository's own gate, which usually adds a Playwright tier:

```powershell
cd tests/qa; npm run verify
```

## What each proves

| Command | Proves | Does not prove |
|---|---|---|
| `dotnet build` | it compiles | behaviour |
| `dotnet test` | the assertions you wrote | that you wrote the right ones |
| `dotnet format --verify-no-changes` | style is stable | correctness |
| `dotnet list package --vulnerable` | known advisories | supply chain beyond the feed |
| `npm run verify` in `tests/qa` | contract and UI behaviour | performance or load |

## Procedure

1. Run the smallest test filter that covers the change
   (`dotnet test --filter FullyQualifiedName~<ClassName>`).
2. Run the full build and test suite before claiming done.
3. Run the repo's own gate and paste its output, not a summary.
4. If a warning becomes an error, fix it; do not add `<NoWarn>` to silence it.
5. When the change touches a migration, follow `ef-core-migration` first.

## Checklist

- [ ] Targeted tests green
- [ ] `dotnet build` clean, warnings as errors
- [ ] `dotnet test` green
- [ ] `dotnet format --verify-no-changes` clean
- [ ] Repo gate green, output pasted
- [ ] Docs updated in the same change

## Failure modes

- Reporting success from a filtered test run.
- Adding `<NoWarn>` or `[SuppressMessage]` to make the build green.
- Skipping the Playwright tier because "it is only a backend change".
