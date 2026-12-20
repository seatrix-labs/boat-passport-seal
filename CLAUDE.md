# Boat Passport seal

This public repository holds the daily public seal of the Boat Passport record and an
open-source verifier. Anyone (a buyer, surveyor, insurer or court) can use it to check
that a boat's history has not been changed, without trusting Boat Passport.

**This repository is public.** Everything in it, including this file, every commit and
every pull request, can be read by anyone.

Private working rules (task flow, approvals, tools) are loaded from the private repo
next to this one: @../boat-passport/docs/conventions/seal-repo-workflow.md

## How the seal works

Once a day (00:05 Athens time), and right after every ownership transfer:
1. Each boat contributes one leaf: SHA-256 of (boat pseudonym, chain head, entry count).
   The pseudonym is a keyed hash of the hull number, so no hull number is published.
2. The leaves form a Merkle tree. The seal file holds the date, the Merkle root, the
   number of boats, the fingerprint of the previous seal file, and an Ed25519
   signature with the platform's seal key.
3. The root is timestamped with OpenTimestamps; the `.ots` proof is committed once
   Bitcoin confirms it.
Full format: docs/format.md.

## Layout

    seals/YYYY/YYYY-MM-DD.json         daily seal file
    seals/YYYY/YYYY-MM-DD-tHHMM.json   extra seal after an ownership transfer
    seals/YYYY/*.ots                   OpenTimestamps proofs
    keys/seal-public-key.pem           public key that signs the seals
    verifier/                          Python verifier (`bp-verify`)
    tests/                             verifier tests; tests/samples/ holds sample data
    docs/format.md                     seal file and record export formats
    docs/verify.md                     how anyone verifies a record, step by step

## Commands

    make test       # verifier tests with coverage (95% minimum)
    make lint       # ruff and pyright strict
    uv run bp-verify --export record.json   # verify one boat's exported record

## What the verifier checks

1. The seal file's Ed25519 signature against keys/seal-public-key.pem.
2. The chain of seal files: each one names the fingerprint of the one before.
3. The OpenTimestamps proof of the Merkle root.
4. For an exported boat record: recompute every entry fingerprint and the chain, rebuild
   the leaf, and check the inclusion proof against the root of the stated seal.
It reports each check as passed or failed in plain words, and exits non-zero on any
failure.

## Seal files are untouchable

- Only the daily seal job writes to `seals/`. Never create, edit, move, rename or delete
  a seal file or proof, even to fix a typo.
- Never rewrite history in this repository: no force-push, no rebase of main, no
  amending pushed commits.
- If a seal file looks wrong, stop and tell Al. Never "fix" it.

## Public-safe

Nothing internal goes into any file, commit, branch name or PR here:
- no links to internal tools, no internal decision documents or their content
- no server names, URLs, configuration or infrastructure details
- no names of yards, owners, boats or people, and no real hull numbers
- no keys other than the public seal key, no tokens, no personal data
- sample data in tests/samples/ is made up and signed with a test key
- never mention AI, Claude, Anthropic or any assistant; no Co-Authored-By lines
Story IDs like BP-42 in commits are fine.

## Code style and testing

- Python, uv, ruff, pyright strict, type hints everywhere.
- As few dependencies as possible: one Ed25519 library and the OpenTimestamps client,
  both pinned in `uv.lock`. Any other package needs Al's yes.
- Test-first. At least 95% coverage. Tests run on the sample seal files and on tampered
  copies of them (changed entry, reordered entries, wrong signature, broken seal chain,
  missing proof), and every tamper must be caught.
- Clear output for non-programmers: each check passed or failed in plain words.
- Licence: Apache 2.0. Every source file starts with the SPDX licence line.

## Never

- Never touch `seals/` or `keys/`.
- Never force-push, rewrite history, merge a PR or push to main.
- Never add a dependency without asking Al first.
- Never put anything internal or personal in this repository.
