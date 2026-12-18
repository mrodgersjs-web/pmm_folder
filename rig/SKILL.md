---
name: pmm-folder-rig
description: "A PMM folder system for structuring AI agent workspaces - folders over agents, built on the Model Workspace Protocol - with offers, clients, content, ops and follow-up. Use when asked to 'organise my business into a folder system for agents', 'set up a PMM workspace', or to compare with the ICM folder system. RIG layer over maggiecopeland0-prog/pmm_folder; upstream is open source with attribution appreciated but not required."
---

# PMM Folder (RIG layer over maggiecopeland0-prog/pmm_folder)

An open-source PMM folder system for structuring AI agent workspaces. **Folders over
agents**, built on the Model Workspace Protocol by Van Clief & McDermott (MIT).

This is a sibling of `icm-folder-system` (oathdriven) — both are "folders over agents"
business systems. They differ in flavour rather than in kind, so read both before
choosing.

Upstream's files are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/pmm_folder` (fork of `maggiecopeland0-prog/pmm_folder`, MIT)
- Upstream pinned: `49fa711`
- Upstream license: "This project is open source. You are free to use, copy, modify, and
  share it for any purpose. Attribution is appreciated but not required." It is built on
  MWP, which is MIT.

## When to reach for it

- You want a business-shaped folder system for an AI agent: offers, clients, content,
  ops, follow-up.
- You want the Model Workspace Protocol framing rather than the ICM naming.
- You want an upstream with a permissive open-source grant and no attribution
  obligation.

## When not to

- You want a **staged pipeline** with contracts and review gates. This is a folder
  system. Use `/icm-workspace-builder-rig`.
- You want a retrofit on an existing repo. Use `/icm-retrofit`.
- You already have `icm-folder-system` installed and it works. Do not run both on the
  same tree; they will fight over `CLAUDE.md` and the context file names.

## RIG gates (binding)

- **Gate-D.** Writing folders is internal and needs no gate. Anything outward — sending
  a client email, invoicing, publishing — stays `DRAFT_ONLY_AWAITING_MIKE` with
  `send_executed=false`. Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets and no client PII in the folders.** Client folders hold personal data.
  Keep credentials out, scope client detail to that client's own folder, and never copy
  client facts into a shared or reusable file. Keychain names only. Source:
  `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  folders, taken through a different path than the one that wrote them. Source:
  `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **Do not run this and `icm-folder-system` on the same tree.** Both claim the map file
  and the per-folder context file. Pick one.
- **The upstream license is not MIT.** It is a permissive open-source grant with
  attribution appreciated but not required. It builds on MWP, which is MIT. Do not
  describe it as MIT.
- **"Open source" here means the grant, not a guarantee of quality.** It is a template.
- **Client data is the risk in this shape of system.** A business folder system holds
  personal and commercial data by design. Scope it.

## Files

| Path | What it is |
|------|------------|
| `README.md` | Upstream's overview and the folder layout |
| `LICENSE` | The upstream open-source grant |
| `*` | The folder structure itself: offers, clients, content, ops, follow-up |
| `rig/SKILL.md` | This layer |

## Terms

- **PMM** — the upstream's folder-system name, built on the Model Workspace Protocol.
- **MWP** — Model Workspace Protocol, Van Clief & McDermott, MIT.
- **Folders over agents** — the structure carries the work; the agent is a reader.
- **Attribution appreciated** — the upstream license asks for credit but does not
  require it.

## Limits

- It is a template, not a finished business system.
- One tree, one system. It does not compose with the other ICM workspace tools.
- There is no script-backed checker and no verification beyond reading the files.
- The upstream describes itself as an open-source project with a permissive grant; this
  layer has not audited the file contents against that claim.
- This layer documents and installs the template. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `LICENSE` — the upstream grant, verbatim, and its attribution to the MWP by Van Clief
  & McDermott under MIT
- `README.md` — the folders-over-agents framing and the folder layout
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance | <https://github.com/mrodgersjs-web/pmm_folder> at `49fa711`;
  upstream <https://github.com/maggiecopeland0-prog/pmm_folder> at `49fa711`
