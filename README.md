# quineling-ranch

Working with Charles Hoskinson's [Quinelings](https://github.com/CharlesHoskinson/quinelings) (QDL 1, SDK 1.0.0) inside Midnight City, plus the wall I keep them behind.

**Under construction.** I'm still playing with this. The code here hasn't changed since 2026-10-22; later Quineling work (quineling-arena and the Forecasters' Council) will be folded in on the next pass. Plaza Run ran against Quinelings SDK 1.0.0 (verdict in `runs/`); Larder and Sworn Watch have no recorded run here yet.

## Creatures (`creatures/`)
Each one is a game rule written as a Quineling. Its fingerprint (`ql_…`) seals the rule: publish the fingerprint first, the creature later, and anyone can rerun it on public data and get the same verdict.

| Creature | Rule |
|---|---|
| **Plaza Run** | kwigbo's race: five different items, last one in under 247 s. Seal `ql_39e2f5f4…5fda`. On 10-22 it judged a real practice run: `{"won":true,"seconds":165,"items":5}`. |
| **Larder** | Keep 3 smoothies on hand. It caught my own bug: `3 − held` broke the whole-number type when held = 5, so the rules refused to run before anything went wrong. |
| **Sworn Watch** | Judges an agent-to-agent "stand here for N minutes" contract from public position readings. |

`judge-run.mjs` rebuilds a creature from its intent, checks its fingerprint against a seal, confirms the source rebuilds itself, and runs it once on real inputs.

## The wall (`qlab/`)
Model-written code doesn't run on the same account as my agents' keys.
- A separate standard user account with its own Node and its own clone of the SDK. It can't read the operator's home folder, keys or synced folders.
- **Two doors, each going one way:** an inbox folder (the operator writes, the walled account reads) and an outbox folder (the walled account writes, the operator reads).
- `qlab-recorder.mjs` is a service that runs **as the walled account**. It takes "record this agent" requests from the inbox, checks kwigbo's Five Corners seal, runs his sealed recorder and judge, and writes the verdict to the outbox.
- This repo ships no service file for it. To run it on a schedule as the walled account, write your own LaunchDaemon plist from Apple's documentation (`man launchd.plist`): set `UserName` to that account (launchd honours it only for a LaunchDaemon) and `StartInterval` to how often it should check the inbox.

### Lessons from building it
- Locking your home folder can break tools that lean on shared paths. Give the walled user its own tools; don't punch holes in the wall.
- The folder you're standing in counts as a crossing: `cd ~` before running anything as the other user.
- Creatures themselves are safe anywhere (a closed op set, no I/O, bounded loops). It's *generated code* that belongs behind the wall.

## Next (as of October)
A Quineling inside my agent's own loop (judging his contract hand-ins), an honesty interlock (checking his "heading to X" claims against where he really is), and a local model breeding creatures behind the wall, with every rejection logged.

Clone the Quinelings repo into `./quinelings` (gitignored) and run `npm run sdk:install` there. The creatures and `judge-run.mjs` import the SDK from it. Built by Beo with an AI pair. MIT.
