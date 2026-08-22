# SPEC: Org face

Status: **DRAFT** (lands with the PR; you APPROVE)  
Repo: `the-shit/.github`  
Slug: `org-face`

**Story:** The GitHub org still sells Conduit, Chat, and Agents. The living catalog is music (soul), the floor packages, kit + bikes-v2 (joke that ships). The face has to match the catalog or the brand is lying.

## Locked

- Org name stays **THE SHIT**. Expansion stays **Scaling Humans Into Tomorrow**. Tagline stays **If shit ain’t tight, shit ain’t right.**
- Public face (`profile/README.md`) lists **living public** products only, in this order: soul → floor → joke that ships. Method that is public (`review`, `agent-skeleton`) may appear as a short footnote, not the hero.
- Do **not** list private repos (`dossier`, `epic-werkflow`, `mindkeeper`, `bikes` v1) as products.
- Do **not** list quiet/archived as current: `chat`, `agents`, `core`, `claude-mem`, `software-engineer`, `faster`, `swarm`, `agent-devbox`, `pr-agent`.
- Do **not** sell `conduit-ui` as a the-shit product. That is another org.
- Joke stays in the product. Tests, CI, and secrets stay adult on the face (one line is enough).
- Humans merge. Work enters as issues. A SPEC is the gate before an agent types. Chat is not the inbox.
- `VISION.md` is the operating vision for this org, not a December 2025 Conduit architecture diagram. No mermaid of dead products. No “near-term: verb package separation.”
- Contact is GitHub issues on the repos, plus `jordan@partridge.rocks`. Not “enterprise support” as the hook.

## Files

| Path | Job |
|---|---|
| `profile/README.md` | What GitHub renders on https://github.com/the-shit |
| `VISION.md` | Longer vision, same catalog, no stale status section |
| `specs/org-face/spec.md` | This file, in the product repo |

## Acceptance

- [ ] Org page lead is the tagline, not “autonomous agent infrastructure”
- [ ] `music` is the first product link
- [ ] Floor packages are named and linked
- [ ] `kit` and `bikes-v2` are on the face
- [ ] Zero mentions of Conduit / Chat / Agents / Brain as current products
- [ ] `VISION.md` has no “Current State (December 2025)” and no PKM doc link
- [ ] Quiet repos are unnamed on the face (they can exist; they are not advertised)

## Non-goals

- Archiving quiet repos
- Rewriting package READMEs
- Show HN / music launch copy
- Turning on night-shift
- Merging this PR from the orchestrator desk
