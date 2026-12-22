# This Fork

`lantern-eight/node-minecraft-protocol` is a fork of
[PrismarineJS/node-minecraft-protocol](https://github.com/PrismarineJS/node-minecraft-protocol) kept for the
[Mindcraft-CE Fair-Play Integration Fork](https://github.com/lantern-eight/mindcraft-ce), a Minecraft AI
player for Java and Bedrock Edition. It carries work that isn't in an upstream release yet: Minecraft 26.3 and 26.4.
Mindcraft installs it from a tag of the `integration` branch.

It is built on upstream `master` at `dacf62e` (release 1.68.0 and the fixes after it), because that is where
suisarbre's 26.3 pull request starts. The 26.4 pull request starts there too and is merged over it.

## Branches

| Branch | What it is |
|---|---|
| `master` | Upstream's `master`, exactly. Never committed to |
| `integration` | Upstream plus everything below, for both editions. Mindcraft pins its tags. Changes come in by merge only |
| `fix/<name>` | One fix of ours, cut from upstream `master`, offered upstream as a pull request. A fix to someone's open pull request is cut from that pull request's head |

## Changes on `integration`

| Change | From | Upstream | Edition | Leaves when |
|---|---|---|---|---|
| Lists 26.3 as a supported version | The generated 26.3 update (`pc26_3`, `a3c018e`) | [#1532](https://github.com/PrismarineJS/node-minecraft-protocol/pull/1532) open | Java | A release lists 26.3 |
| Reads and writes 26.3's stepped entity-move encoding (`entityDelta`), which protodef alone can't describe | @DallasCarraher's PR, head `a1a3380` | [#1538](https://github.com/PrismarineJS/node-minecraft-protocol/pull/1538) open | Java | A release has #1538 |
| Combines the two above with `master`, adds 26.3 packet round-trip tests, and drops the protodef debug build from CI | @suisarbre's PR, head `3473413` | [#1553](https://github.com/PrismarineJS/node-minecraft-protocol/pull/1553) open | Java | A release lists 26.3 |
| Lists 26.4 as a supported version, and as the default one | The generated 26.4 update, `bac35d6` | [#1560](https://github.com/PrismarineJS/node-minecraft-protocol/pull/1560) open; it is the first commit of #1561 | Java | A release lists 26.4 |
| 26.4's login (an X25519 key exchange, and encryption and compression that start when the server's `apply_options` says so), its entity-move encoding (`entityDeltaV2`), holders, nullable var-ints, and tests against bytes a vanilla 26.4 server wrote. Its `entityDelta` reads 26.3's moves too, to the same shape, so it replaces #1538's copy here. Not taken: its `package.json` pin of `minecraft-data` to the author's own tarball (the data comes from lantern-eight/node-minecraft-data), and its exact pins of `protodef` and `prismarine-nbt` are `^` ranges here | @NextdoorPsycho's PR, head `75b39a1` | [#1561](https://github.com/PrismarineJS/node-minecraft-protocol/pull/1561) open | Java | A release has 26.4 |
| On 26.4, a client with no account that meets an online server answers the key exchange and lets the server refuse it, as on every older version. #1561 throws there instead, and with no error listener neither end closes (`3b75475`) | our fix, `fix/264-login-without-account`, cut from the head of #1561 because the 26.4 login only exists there | [VolmitSoftware/node-minecraft-protocol#1](https://github.com/VolmitSoftware/node-minecraft-protocol/pull/1) open, to the branch of #1561 | Java | #1561 has it, or a release has 26.4 without the throw |
| The 26.4 reference test that decodes every item default through the interpreted protocol has 20 s, not mocha's 2 s: it takes 1.7 s on a four-core desktop and failed whenever the machine was busy (`34d8d99`) | our fix, `fix/264-reference-test-timeout`, cut from the head of #1561 | [VolmitSoftware/node-minecraft-protocol#2](https://github.com/VolmitSoftware/node-minecraft-protocol/pull/2) open, to the branch of #1561 | Java | #1561 has it, or the test is gone |

## Releases

| Tag | Date | What changed |
|---|---|---|
| `v1.68.0-int.1` | 2026-12-20 | First tag of `integration`: replaces `pc26_3-combined`, which both Mindcraft branches pinned (`3473413`) |
| `v1.68.0-int.2` | 2026-12-21 | Minecraft 26.4: #1561 (which holds #1560), and our two fixes to it, `fix/264-login-without-account` and `fix/264-reference-test-timeout`. The default version is now 26.4; 26.3 and older connect as before |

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
