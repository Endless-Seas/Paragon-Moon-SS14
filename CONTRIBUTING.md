# Contribution Guidelines

These guidelines safeguard the codebase, keep work moving and make the maintainers' job easier. Following them is
how your work gets into the game quickly and keeps the server to our standard of quality.

## Contributor guidelines

1. Any PR may be rejected or put on ice until we want it in the server.
2. PRs must meet these standards:
   - **Document every change in the PR body.**
   - **Include test evidence.** Small changes, such as a stat going from 1 to 2, are exempt. If the change can't be
     seen in game, show at least that it builds and that the relevant tests pass.
   - The "Why It's Good For The Game" section says how the PR helps the server as a whole. "This was stupid and I
     don't agree with it" is not a reason.
   - Add a changelog for anything players or admins will notice.
3. Don't comment out code. If you're removing it, remove it completely.
4. No slurs in code or comments.
5. Be civil while discussing PRs. We're all working towards the same goal.
6. Seek out and engage with player feedback on your PRs, especially when a change affects most players.

## Maintainer guidelines

1. Maintainers may not merge their own PRs, except reverts and fixes for game-breaking bugs. This doesn't apply to
   the Head Maintainer or Host.
2. Maintainer decisions on game direction are final. If a PR isn't up to standard and its author won't change it, it
   will be closed.
3. A PR is judged as it stands, as if no follow-up will ever come, unless it falls outside the server's vision.
   Maintainers assume the author won't maintain the code once it's merged.
4. A map-changing PR needs approval from both the Head Maintainer and the Host. Critical bug fixes are exempt.

## Where code goes

Paragon Moon's codebase began as Wolfgate, on top of Monolith, Frontier and other forks. We don't merge from any of
them, so upstream files can be edited directly; there is no marker convention to follow. Old `WOLFGATE` markers in
the code are history and can stay.

New features still go in modules. A module is one feature with a PascalCase name (`Traders`, `ShipPa`, `Tether`), and
that name is its folder in every area:

| What | Where |
|---|---|
| C# | `Content.Client/_WG/<Module>`, `Content.Server/_WG/<Module>`, `Content.Shared/_WG/<Module>` |
| Tests | `Content.IntegrationTests/Tests/_WG/<Module>`, `Content.Tests/_WG/<Module>` |
| Prototypes | `Resources/Prototypes/_WG/<Module>` |
| Locale | `Resources/Locale/en-US/_WG/<Module>` |
| Sprites, audio, fonts | `Resources/Textures/_WG/<Module>`, `Resources/Audio/_WG/<Module>`, `Resources/Fonts/_WG/<Module>` |
| Ship grids | `Resources/SharedMaps/_WG/<Module>` |
| Other maps | `Resources/Maps/_WG/<Module>` |
| Guidebook | `Resources/ServerInfo/_WG/<Module>` |
| Scripts | `Tools/_WG/<Module>` |
| Design docs | `Docs/_WG/<Module>` |

- New feature, new module. No loose files directly in a `_WG` folder.
- Namespaces follow the folder (`Content.Server._WG.Traders`).
- Content ported from another fork can keep that fork's folder (`_HL`, `_Floof`, ...).

### Module READMEs

Each module has a `README.md` in `Content.Server/_WG/<Module>/` (or Shared, Client, or `Docs/_WG/<Module>/` if it has
no server code). Write a few lines by hand: what it does, how players or admins use it, and its main entry points.

```md
# TractorBeam

Ship-mounted tractor beams. A gunner aims the emitter from the gunnery console and holds fire to pull loose
objects or small grids towards the ship. Needs power and overheats if held too long.

Entry points: `TractorBeamSystem` handles the pull, `WGTractorBeamEmitter` is the emitter you map onto ships.
```

A script fills in the file list below your overview. Run it after adding, moving or removing module files, and
commit the result:

```bash
python Tools/_WG/Ci/modules.py --write
```

Never edit the generated part by hand. CI runs `--check` and fails when it's stale or a module has no README.

## Check it doesn't already exist

Before building something, grep for it. Upstream SS14 or one of the fork layers in the code (`_NF`, `_Mono`, `_DV`,
`_CE`, `_Goobstation`, `_WG`, ...) might already have it. If you're porting from another fork, check that the systems
it depends on exist here too.

Porting also means checking the license. Code under MIT, MPL-2.0, AGPL, GPL-3.0 or GPL-2.0-or-later, or the Starlight
License, is fine. Code under GPL-2.0-only, a non-commercial license or no license at all isn't, so ask first. Name the
original author, the source PR and the license in the module README, keep each asset's `license` and `copyright` in
its `meta.json`, and add a `Co-authored-by:` line for the original author. Never strip an existing SPDX header or
copyright line.

## Code style

- No license headers in `_WG` files. They're AGPL-3.0 unless their module README says otherwise.
- Short comments. A one-line `/// <summary>` on types and public members, and a `//` only where it isn't obvious.
- `[Dependency] private X _x = default!;` with no `readonly`.
- No hard-coded player text. Everything goes through Fluent in `Resources/Locale/en-US/_WG`.
- Prototype IDs start with `WG` (`WGTractorBeamEmitter`), unless you're overriding an existing ID or porting.
- Renaming an entity ID needs a `Resources/migration.yml` entry.
- Balance numbers live in the prototypes. Don't add a server variable or multiplier to tune them.
- `Content.Server/_WG/SafetyDepositBox` is a good example to copy from.

### Player-facing text

How a string is capitalized depends on what it is.

- Title Case for anything you click or read as a name: buttons, menu entries, tabs, window titles, section headers,
  option names and dropdown values. "Show FPS Counter", "Save & Apply", "Report a Bug / Suggest".
- In Title Case, these short words stay lower case unless they come first or last: a, an, the, and, or, nor, but, of,
  to, in, on, at, as, by, for, from, into, onto, per, via, with. "Point at Location", "Turn in Place (Hold)".
- Sentences for everything else: tooltips, help lines, warnings, prompts ("Press a key..."), placeholders and popups.
- A clause that explains a label stays a sentence, in brackets or after a colon: "Prefer Integer Scaling (might cause
  black bars/clipping)". A short tag in brackets takes Title Case: "Swap Hands (Next)".
- Counts and readouts stay lower case after the number: "3 selected", "12 pages".
- Acronyms keep their case: FPS, OOC, LOOC, HUD, PDA, AHelp.
- No full stop at the end of a button, label or dropdown value.
- Numbers as digits, plain labels, and say what a thing does then stop. No flourishes or closing quips.

### Icons

For a generic icon (a close button, a gear, a lock, an arrow), use the shared Font Awesome Free set before drawing or
importing a sprite. See `Content.Client/_WG/FontAwesome/README.md`.

- In C#, `WGFontAwesome.Label("gear")` gives a label showing any Font Awesome Free icon.
- Where you need a texture or `SpriteSpecifier`, use the rendered PNGs: `WGFontAwesome.Sprite("gear")` in C#,
  `/Textures/_WG/FontAwesome/Solid/gear.svg.192dpi.png` in YAML. To render a new one, add its name to `TEXTURES` in
  `Tools/_WG/FontAwesome/font_awesome.py` and run the steps at the top of that file.
- Don't add another copy of Font Awesome.

## Things that will bite you

- Don't edit `RobustToolbox` from a content branch. Engine changes get discussed first.
- Client and Shared code is sandboxed and the compiler won't warn you. No `BinaryWriter`, no
  `System.Diagnostics.Process`, no `List<T> x = [...]`, no `string += char`.
- Only one system can subscribe to a given component + event. A duplicate compiles fine and then crashes the server on
  startup, so grep first.
- In a `DefaultWindow`, don't name controls `CloseButton`, `ContentsContainer`, `TitleLabel` or `WindowHeader`.
- Ship grids go in `Resources/SharedMaps`, since the client doesn't get `Resources/Maps`.
- Keep each file's existing line endings.

## Test before you PR

- Build it.
- Prototype changes: start a server and check the log for `[ERRO]`, then run
  `dotnet run --project Content.YAMLLinter -c Release`.
- Logic: add a test under `Content.IntegrationTests/Tests/_WG`. Never use `Destructive = true` in `PoolSettings`; CI
  runs out of memory.
- Client or Shared changes: start a real client and check its log for `Sandbox violation`.
- Don't say it works if you didn't run it.

## PRs

- Work on a branch and open a PR against `Endless-Seas/Paragon-Moon-SS14`.
- Fill in the PR template, with a `:cl:` changelog if players will notice the change.
- Trust the PR's CI checks over local runs. Some lints and map tests give false results on Windows.
