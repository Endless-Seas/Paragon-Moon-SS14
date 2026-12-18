# Paragon Moon agent guidelines

Paragon Moon is a Space Station 14 server. Its codebase began as Wolfgate (built on Monolith, Frontier, Delta-V, CE
and other layers) and has no upstream: nothing is merged in from those forks, so upstream files are ordinary code and
can be edited directly. [CONTRIBUTING.md](CONTRIBUTING.md) is the human-facing version of these rules.

## Git

- Never commit, merge-commit, revert-commit or push. Leave changes in the working tree, then say what is ready and
  what was verified. The user makes every commit.
- `origin` is `Endless-Seas/Paragon-Moon-SS14`; PRs go there. `gh` isn't installed on the user's machine, so read PR
  checks through the public REST API (`api.github.com/repos/Endless-Seas/Paragon-Moon-SS14/...`).
- Files are LF in git but CRLF in a Windows working tree; keep each file's existing line endings. Don't write a doubled
  carriage return (`\r\r\n`); Fluent rejects the file and git treats it as binary.

## Modules

Paragon Moon code is split into modules. A module is one feature (`Traders`, `ShipPa`, `Tether`, ...), and its
PascalCase name is its folder name in every area:

| Area | Module folder |
|---|---|
| C# | `Content.Client/_WG/<Module>`, `Content.Server/_WG/<Module>`, `Content.Shared/_WG/<Module>` |
| Tests | `Content.IntegrationTests/Tests/_WG/<Module>`, `Content.Tests/_WG/<Module>` |
| Prototypes | `Resources/Prototypes/_WG/<Module>` |
| Localization | `Resources/Locale/en-US/_WG/<Module>` |
| Textures, audio, fonts | `Resources/Textures/_WG/<Module>`, `Resources/Audio/_WG/<Module>`, `Resources/Fonts/_WG/<Module>` |
| Ship grids (a vessel's `shuttlePath`) | `Resources/SharedMaps/_WG/<Module>` |
| Other maps (stations, POIs) | `Resources/Maps/_WG/<Module>` |
| Guidebook pages | `Resources/ServerInfo/_WG/<Module>` |
| Data clients download on demand, not shipped | `Resources/GameData/_WG/<Module>` |
| Scripts and generators | `Tools/_WG/<Module>` |
| Design docs | `Docs/_WG/<Module>` |

- Every file under a `_WG` folder sits inside a module folder; below it, any sub-structure is fine. A new feature
  gets a new module, not files at a `_WG` root.
- Namespaces follow the folder (`Content.Server._WG.Traders`).
- Content ported from another fork may keep that fork's folder and IDs (`_HL`, `_Common`, `_Floof`, ...).
- Database migrations stay in `Content.Server.Database/Migrations`.
- Symphony (the hub integration, `*/Symphony` and `*.Symphony.cs`) is the one module outside `_WG`; its paths are
  listed under `external` in `Tools/_WG/Ci/modules.yml`.

### Editing existing code

- Edit any file directly when that is the cleanest change. No `WOLFGATE` markers are needed and new ones shouldn't be
  added. Existing markers are history; leave them unless you are rewriting the code they mark.
- Delete code you are removing. Don't comment it out.
- Still prefer a module's own system or partial class when a feature would otherwise scatter across many files.

### Module READMEs

Each module has a `README.md` in `Content.Server/_WG/<Module>/`, or in `Content.Shared/_WG/<Module>/` or
`Content.Client/_WG/<Module>/` if it has no server code, or in `Docs/_WG/<Module>/` if it has no C# at all. Write its
overview by hand: what the module does, how players or admins use it and its main entry points, in a few lines.
Longer design notes can follow.

`python Tools/_WG/Ci/modules.py --write` generates the rest: the section between the `WOLFGATE-GENERATED` comments
in each module README (the module's files, plus files elsewhere named by old markers), and `Docs/_WG/NONMODULAR.md`.
Never edit generated sections by hand. Run `--write` after adding, moving or removing a `_WG` file. CI runs `--check`,
which fails when the generated docs are stale, a `_WG` file sits outside a module folder, or a module has no README
or still has the TODO overview.

## Before building

- Check whether the feature already exists in SS14 or any fork layer in the code (`_NF`, `_Mono`, `_DV`, `_CE`,
  `_Goobstation`, `_WG`, ...). Grep verbs, commands, components and loc strings. Report what exists and how it
  differs before building anything new.
- When porting from another fork, check that the systems and components it depends on exist here. HardLight in
  particular has renames and systems this codebase lacks.
- Porting needs a compatible licence: MIT, MPL-2.0, AGPL, GPL-3.0, GPL-2.0-or-later or the Starlight License. Ask
  before porting anything GPL-2.0-only, non-commercial or unlicensed. Credit the author, source PR and licence in the
  module README and each asset's `meta.json`.
- New NPC or AI behaviour goes on Numob (families, traits and slots; `Docs/_WG/Numob/README.md`), not on custom HTN
  branches or a bespoke AI system.

## Code style

- No license header in `_WG` files. (`MARKERS.md` is Frontier's convention and doesn't apply.)
- Comments are short and precise: a one-line `/// <summary>` on types, public members and non-trivial methods; a
  brief `//` only where the intent isn't obvious. No narrative or restating comments.
- Dependencies: `[Dependency] private X _x = default!;`, without `readonly`.
- Every player-facing string goes through Fluent in `Resources/Locale/en-US/_WG`. No hard-coded text. Capitalization
  rules are in [CONTRIBUTING.md](CONTRIBUTING.md#player-facing-text).
- Prototype IDs take a `WG` prefix (`WGTractorBeamEmitter`), unless they deliberately override an existing ID or were
  ported from another fork. Renaming an entity ID needs a `Resources/migration.yml` entry. Renaming an ID that is
  saved (profiles, consent rows, loadouts, cvars) needs an entry in
  `Content.Shared/_WG/Prototypes/WGLegacyPrototypeIds.cs`.
- Balance numbers are set in prototype YAML. Don't add a CVar or global multiplier to tune them.
- `Content.Server/_WG/SafetyDepositBox` and `Content.Client/_WG/SafetyDepositBox` are the reference for tone and
  density.

## Engine traps

- Don't edit `RobustToolbox` from a content branch. It is the Lupine submodule (`Docs/_WG/Engine`, branch named in
  `.gitmodules`); engine changes are discussed first and the gitlink moves on its own.
- After any merge or checkout that moves the `RobustToolbox` gitlink, run
  `git submodule update --init --recursive RobustToolbox`, or the stale checkout gets committed as a stale pointer.
  A leftover untracked `RobustToolbox/NetSerializer/` is harmless.
- Client and Shared code is checked against `RobustToolbox/Robust.Shared/ContentPack/Sandbox.yml` at client load,
  and the compiler won't catch a violation. Not allowed: `BinaryWriter`, `EndOfStreamException`,
  `ConditionalWeakTable`, `System.Diagnostics.Process`, a collection expression assigned to a `List<T>`, and
  `string += char`. Put these in Server, or use `new List<T> { ... }` and `StringBuilder`.
- Only one system may subscribe a given (component, event) pair. Before subscribing to a component's event, grep for
  an existing subscription; a duplicate compiles and then crashes the server at startup.
- `DefaultWindow` subclasses must not name controls `CloseButton`, `ContentsContainer`, `TitleLabel` or
  `WindowHeader`.
- Client builds leave out `Resources/Maps` (`ClientIgnoredResources` in `Robust.Packaging`), while a dev client reads
  all of `Resources`. A grid the client loads, such as a vessel grid for the ship previewer, goes in
  `Resources/SharedMaps` (`/SharedMaps/...`).

## Verifying

- Build the affected projects. Say so plainly if you didn't.
- The user launches with `Scripts/bat/runQuick*.bat` (`dotnet run --no-build`, Debug). Every configuration writes to
  the same `bin/`, so after any DebugOpt or Release build (tests, linter), finish with
  `dotnet build SpaceStation14.slnx -c Debug --no-incremental`, or mixed DLLs crash or slow the game.
- Prototype changes: start a headless server and grep its log for `[ERRO]`/`[FATL]`, then run
  `dotnet run --project Content.YAMLLinter -c Release`. The linter always crashes in DebugOpt on Windows.
- Logic: add an NUnit test under `Content.IntegrationTests/Tests/_WG` (or `Content.Tests/_WG` for pure logic with no
  server). Never use `PoolSettings { Destructive = true }`; each one permanently costs CI about 1.9 GB.
- Run tests with `Tools/_WG/Testing/test.ps1 -Test <Fixture>` (one name substring) or `-Where "test =~ '...'"` for
  several. Don't run the full suite locally; it doesn't fit in the machine's memory. Leave the full suite and the
  linter to the PR's CI. Docs in `Docs/_WG/Testing`.
- CI builds with `/p:WarningsAsErrors=nullable`, and `Content.IntegrationTests` has nullable disabled: a `string?` in
  a test is a local warning and a CI compile error.
- Client or Shared changes: start a real client and grep its log for `Sandbox violation`. Integration tests don't run
  the sandbox check.
- Report failures with their output. Don't call something working unless you ran it.
