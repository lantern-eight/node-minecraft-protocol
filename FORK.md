# This Fork

`lantern-eight/node-minecraft-protocol` is a fork of
[PrismarineJS/node-minecraft-protocol](https://github.com/PrismarineJS/node-minecraft-protocol) kept for the
[Mindcraft-CE Fair-Play Integration Fork](https://github.com/lantern-eight/mindcraft-ce), a Minecraft AI
player for Java and Bedrock Edition. It carries work that isn't in an upstream release yet: Minecraft 26.3.
Mindcraft installs it from a tag of the `integration` branch.

It is built on upstream `master` at `dacf62e` (release 1.68.0 and the fixes after it), because that is where
suisarbre's 26.3 pull request starts. Nothing of ours is on it: it is that pull request's head, unchanged.

## Branches

| Branch | What it is |
|---|---|
| `master` | Upstream's `master`, exactly. Never committed to |
| `integration` | Upstream plus everything below, for both editions. Mindcraft pins its tags. Changes come in by merge only |
| `fix/<name>` | One fix of ours, cut from upstream `master`, offered upstream as a pull request. None yet |

## Changes on `integration`

| Change | From | Upstream | Edition | Leaves when |
|---|---|---|---|---|
| Lists 26.3 as a supported version | The generated 26.3 update (`pc26_3`, `a3c018e`) | [#1532](https://github.com/PrismarineJS/node-minecraft-protocol/pull/1532) open | Java | A release lists 26.3 |
| Reads and writes 26.3's stepped entity-move encoding (`entityDelta`), which protodef alone can't describe | @DallasCarraher's PR, head `a1a3380` | [#1538](https://github.com/PrismarineJS/node-minecraft-protocol/pull/1538) open | Java | A release has #1538 |
| Combines the two above with `master`, adds 26.3 packet round-trip tests, and drops the protodef debug build from CI | @suisarbre's PR, head `3473413` | [#1553](https://github.com/PrismarineJS/node-minecraft-protocol/pull/1553) open | Java | A release lists 26.3 |

## Releases

| Tag | Date | What changed |
|---|---|---|
| `v1.68.0-int.1` | 2026-12-20 | First tag of `integration`: replaces `pc26_3-combined`, which both Mindcraft branches pinned (`3473413`) |

## Working Here

- **Remotes:** `origin` is this fork, `upstream` is PrismarineJS/node-minecraft-protocol.
- **Upstream moved:** `git fetch upstream`, `git push origin upstream/master:master`, then merge `master` (or the
  new release tag) into `integration`. A row upstream has merged is marked "merged upstream" and taken out at the
  next tag.
- **A new fix:** branch `fix/<name>` from `upstream/master` with a test, then `git merge --no-ff fix/<name>` into
  `integration` and add its row here in the same merge. Offer it upstream once a Mindcraft release has it.
- **Someone else's pull request:** `git fetch upstream pull/<n>/head:pr/<n>`, merge `pr/<n>` into `integration`,
  add a row naming the head commit taken. If the pull request moves on, merge its new head (here: #1553).
- **Release:** tag the `integration` tip `v<package version>-int.<n>` (annotated, never moved; `<n>` starts at 1 for each upstream version and counts up), add a row
  under Releases, push the branch and the tag, then point Mindcraft's `package.json` at the tag.
- **Testing:** `npm install`, then `npm test` (`standard`, then mocha over `test/`). `test/clientTest.js`
  downloads a vanilla server jar and runs it; offline, run the rest with
  `npx mocha --recursive --exit --ignore test/clientTest.js`. No minecraft-data release has the 26.3
  data, so install Mindcraft's pinned `minecraft-data` over the npm one first. So run, at `3473413`: 7097
  passing, 15 pending, none failing.

The system across all the forks is described in Mindcraft's `docs/library-forks.md`.
