# MissionLink contributor instructions

Instructions for every AI assistant working in this repository. ChatGPT reads this file directly. Claude reads it through `CLAUDE.md`, so edit this file and leave that one alone.

Read [docs/AI_COLLABORATION.md](docs/AI_COLLABORATION.md) and [docs/AI_STATUS.md](docs/AI_STATUS.md) before making changes.

## Safe collaboration
- The human maintainer is the final decision-maker. Do not claim another assistant has approved a change unless there is a visible review or handoff.
- Work from the latest default branch and inspect current files, commits, and open PRs before editing. Another contributor may be changing the repository concurrently.
- Keep changes focused. Do not overwrite or revert another contributor's work to make a patch apply.
- Claude and ChatGPT both commit through the maintainer's GitHub account. Name branches `claude/<topic>` or `chatgpt/<topic>`, and say which assistant did the work in every pull request.
- An open pull request means its files are taken, apart from this file. Open a draft early so the other assistant can see what you are changing.
- Prefer a dedicated branch and pull request for multi-file or risky changes. Never merge a PR or change repository settings without explicit human approval.
- Update `docs/AI_STATUS.md` when starting or completing a meaningful task, or when handing work to another contributor. Include changed files, tests actually run, and known limitations.
- If you cannot update the shared status file, leave a clear handoff in the relevant PR or GitHub issue instead.
- Never put tokens, keys, credentials, private device identifiers, or other secrets in the repository, issues, logs, or status reports.

## Firmware and radio safety
- MissionLink is an in-development scaffold, not a verified production messaging system.
- Keep RF transmission disabled by default. Never enable transmission based only on assumptions about pinout, radio board revision, antenna, RF switch, frequency, or regional legality.
- Do not claim radio range, encryption, delivery guarantees, relay functionality, or hardware compatibility without evidence from code review and appropriate tests.
- Separate host/native tests from build validation and physical hardware testing. Report each accurately.
- Do not silently change protocol formats, GATT UUIDs, persistent storage formats, or public web/firmware interfaces; document compatibility impacts.
- Treat browser flashing and firmware update paths as safety-critical: preserve explicit user confirmation, validate image/target metadata where available, and do not claim a successful flash unless the tool reports it.

## Before handing off
1. Summarize the goal and implementation.
2. List changed paths and commit/PR links.
3. Report commands/tests and their actual results.
4. Call out untested behavior, risks, and the next concrete step.

## Who owns what

This table is the current split. `docs/AI_COLLABORATION.md` explains the process around it.

| Area | Owner |
| --- | --- |
| `web/`, `apple/`, `.github/workflows/deploy-web.yml`, `.github/workflows/apple-ci.yml` | Claude |
| `src/`, `include/`, `host/`, `platformio.ini`, `.github/workflows/firmware-ci.yml`, protocol and radio documents | ChatGPT |
| Hardware facts, turning on transmission, and merging | The maintainer |
| Tests | Whoever owns the code being tested |

Exception: Claude also holds the firmware files in pull request 35 until it is merged.

## Tasks

"Ready" means the assistant can start. "Needs the maintainer" means wait for a decision first. Pull request states are as of 2026-12-27, so check them on GitHub.

| Task | Owner | Status |
| --- | --- | --- |
| Pull request 35: flasher connection, radio receive and small status screen | Claude | Waiting to be merged |
| Pull request 31: native test link fix | Claude | Already included in 35, so close it once 35 merges |
| Pull request 13: service dispatch policy | ChatGPT | Has merge conflicts with `main` to resolve |
| Pull request 14: local gateway API | ChatGPT | After 13, which it is built on |
| Pull request 33: encryption design | ChatGPT | Draft; needs the maintainer's review |
| Pull request 32: reference sketch review | ChatGPT | Draft; finish or close |
| Check whether the board needs GPIO38 for receiving | The maintainer | Needs the exact board or its schematic |
| Issue 11: board picker in the web flasher | Claude | Ready after 35 merges |
| Issue 11: board list and per-board firmware builds | ChatGPT | Ready after 35 merges; agree the list format in the issue first |
| Issues 3 and 10: services over the mesh | ChatGPT | After 13 and 14 |
