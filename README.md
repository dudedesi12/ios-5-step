# ios-5-step bundle

The `ios-5-step` skill plus the upstream skills it draws on, kept in one place.

## Main rule: the 5-step order

1. **Question** every requirement.
2. **Delete** any part or process you can.
3. **Simplify** what survived.
4. **Accelerate** the loop.
5. **Automate**, last.

Never polish, speed up or automate something that should not exist.

## Upstreams

| Repo | Used for |
|---|---|
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | agent-reach skill |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | skills CLI, find-skills |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | EGM review (egm, egm-zoom-out) |
| [garrytan/gstack](https://github.com/garrytan/gstack) | gstack iOS QA and review skills |

## Sync

`.github/workflows/sync-upstreams.yml` runs weekly and on manual dispatch.
For each upstream whose head moved since the sha in `upstream/shas.json`, it
copies every folder that holds a `SKILL.md` into `upstream/<repo>/` and opens a
pull request. It never merges; review and merge by hand.
