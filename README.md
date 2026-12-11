# mihomo-subscription-builder

[中文版本](README_zh-CN.md) | English

A Muse skill that teaches an agent to build a self-hosted Mihomo subscription system: per-app routing, fixed exits for identity traffic, a landing chain behind a front hop, and automatic rebuilds on GitHub Actions.

## What is in here

- `SKILL.md` — the method. When to use it, the architecture, how to write the policy, the builder, the Shadowrocket exporter, the subscription downloader, the automation, the verification steps and the gotchas.
- `skill.yaml` — the skill descriptor (name, title, description, category).
- `references/groups-rules-dns.md` — the exact spec to reproduce the system: the 21 groups with members and defaults, the rule emission order, the domain lists, the top level fields, the DNS block, listeners, generated outputs and the verification checklist.

## Install

Copy this repo into your Muse custom skills folder as `mihomo_v2_routing`:

```bash
mkdir -p ~/workspace/custom-skills/mihomo_v2_routing
cp SKILL.md skill.yaml ~/workspace/custom-skills/mihomo_v2_routing/
cp -r references ~/workspace/custom-skills/mihomo_v2_routing/
```

Then ask Muse to search for it, for example "mihomo subscription", and follow the skill to build the system in your own repo.

## What it builds

- A Python builder that merges an airport Clash subscription with self-hosted nodes and a landing into a per-app routed config
- 21 select groups (per-app, per-region, per-account fixed exits)
- A fixed rule order ending in exactly one MATCH, with fail-closed validation
- A fake-ip DNS block with explicit resolver egress
- Mihomo YAMLs for macOS, Linux and Android, a Shadowrocket config for iOS, and a build report
- GitHub Actions rebuilds on a schedule, with a cached-node fallback for subscription downloads

## What you bring

Your own airport subscription, your own landing credentials and your own VPS nodes. This repo contains no secrets, no subscription URLs and no credentials. All of those live in GitHub Secrets in your own repo and are never written into code, docs or chat.

## License

MIT. See [LICENSE](LICENSE).
