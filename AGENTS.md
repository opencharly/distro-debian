# AGENTS.md — distro-debian

The **Debian image family** — charly's `box/debian`. A self-contained
`charly.yml` that pulls main's shared candy layers via `@github` refs — no
namespace import (`import: []`); the distro/builder/init build vocabulary is
embedded in the `charly` binary (`charly/charly.yml`).

Canonical files:

- `charly.yml` — the root manifest: the `discover:` tree and the inline
  `check-debian-debootstrap-vm` bed.
- `candy/debian-skills/charly.yml` — the `debian-skills` bundle candy PLUS the
  four `skill:` routing nodes whose only other owner was an image (`debian`,
  `debian-builder`, `debian-debootstrap`,
  `debian-debootstrap-builder`), each carrying
  `name`/`family`/`owner`/`triggers` — with `owner: debian-skills`. A skill's
  `owner:` must be a CANDY: an image is a `candy:` node carrying
  `base:`/`from:`, so it has no source directory, its skill's prose can never be
  read and the node never reaches the `ai.opencharly.skill` label
  (opencharly/sdk#434). The candy is composed into every image that carries one
  of those skills.
- `.agents/skills/<name>/SKILL.md` — the four skill BODIES, one directory per
  node's `name:`, at THIS REPO'S ROOT — the one base both readers resolve after
  opencharly/sdk#445 (`deploykit.candyRepoRoot`). The files are the source of
  record for the prose.
- `box/<name>/charly.yml` — one manifest per image / builder / VM box.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (C0)

- `/charly-distros:debian` — the Debian 13 base image (uid-1000 create mode).
- `/charly-distros:debian-builder` — the multi-stage builder image.
- `/charly-distros:debian-debootstrap`,
  `/charly-distros:debian-debootstrap-builder` — the bootstrap path.
- `/charly-vm:debian-debootstrap-vm` — the bootstrap VM + its check bed.
- `/charly-image:image` + `/charly-image:layer` — composition and candy
  authoring (`charly.yml` schema, `plan:` step verbs, service declarations).
- `/charly-check:check` — the disposable check beds and `plan:` authoring.

## Build / validate / test

- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has **no
  per-repo candy gate** and ships only `.github/workflows/tag-on-merge.yml`.
- The functional evidence is the disposable `check-debian-debootstrap-vm` bed
  and the `plan:` `check:` steps on every box. A docs-only change runs no runtime
  bed — the documentation-only change class runs the non-runtime standards only.

## The core check box

`check-debian-core` is this repository's one core check box. Every distro repository has
exactly one, under the same name pattern (`check-arch-core`, `check-cachyos-core`,
`check-debian-core`, `check-fedora-core`, `check-ubuntu-core`), and all five run the same
checks: none of them writes a check of its own — each composes the shared `distro-core` candy
(opencharly/layer-charly-check, `candy/distro-core`), and the checks are that candy's.

Run it with:

    charly check run check-debian-core

It is the required C11 gate for every runtime change to this repository — a box, a candy, a VM,
a builder, a package or a `default:` value. A change that touches only prose runs the
documentation-only change class instead (`/charly-check:check`, "the R10 gate by change class").

The box's VM is built from Debian's VM recipe, so a run first proves that the recipe builds
and boots. On that fresh disposable VM it then proves:

1. charly is installed as Debian's own package and `/usr/bin/charly` runs;
2. the installed charly is the build under test (`charly version` equals the build's own);
3. the charly package repository stays configured (the build replaced only the package);
4. the welded command plugins work with no project (`charly doctor` prints its summary);
5. a package from Debian's own repository installs and runs;
6. the deployment answers on its derived publication, never on a fixed port;
7. after the fresh `charly update` rebuild, checks 1–6 pass again.

Every other check box in this repository proves something specific to Debian. Those boxes are
extras: run the one whose surface a change touches, in addition to `check-debian-core`, never
instead of it.

## Modify this repo

- Edit a skill's body at the repo root, `.agents/skills/<name>/`, and its routing
  node in `candy/debian-skills/charly.yml` together — never the generated
  `SKILL.md` in the marketplace corpus; a corpus regeneration
  (`charly marketplace generate`) projects both.
- This repo carries exactly ONE candy of its own — `debian-skills`, the
  skill-prose bundle that exists because a `skill:` owner must be a candy
  (opencharly/sdk#434). Any other new layer belongs in its own `layer-*` repo and
  is referenced here by a pinned `@github` ref.
- New behaviour claims belong in a `plan:` as an observable `check:` step, and
  in the owning skill.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge
  on PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
