# Build a per-app routed Mihomo subscription (v2)

## When to use this skill

- Use this skill when the user wants a self-built Clash or Mihomo subscription that routes traffic per app and per account, with a fixed exit for identity traffic, a landing chain behind a front hop, and automatic rebuilds on GitHub Actions.

- Use it for a new repo or for extending the existing v2 line. Do not use it for the production v16 line, which is a different merge script on main.

- The result is a set of generated profiles for macOS, Linux, Android and iOS, plus a Shadowrocket config, rebuilt on a schedule.

## Architecture in one pass

- Read the as-built doc first when it exists in the repo at docs/architecture-v2.md. It is the authority on what the code does.

- Sources are an airport Clash subscription plus an EXTRA_PROXIES_JSON list of self-hosted nodes. A single landing sits behind a PRE front-hop group through dialer-proxy.

- The builder emits 21 select groups, a fixed rule order, a fake-ip DNS block and three Mihomo YAMLs plus a Shadowrocket config and a report.json. The exact spec lives in references/groups-rules-dns.md.

- Two GitHub workflows rebuild it. The branch workflow runs on push to test/routing-v2 and on dispatch. The main branch build-v2 job runs on the same six hour schedule and publishes back to the branch.

## Set up the repo

- Create the layout from references/groups-rules-dns.md. Keep code, policy and lock files in the repo and keep every secret in GitHub Secrets.

- Never write a PAT, a subscription URL, a landing username or a landing password into code, a skill, a doc or chat. The user creates secrets himself in his browser and pastes the values there.

- Use branch test/routing-v2 for development. Never enable GitHub Pages on the private repo. Never push generated output anywhere except the branch profiles directory.

- Upload files to their real paths with `browser.browse`. Never stage uploads in a _tmp directory. Use one commit per file, a direct commit and no pull request.

## Write the policy

- Put domains, order, keywords and process rules in config/policies.yaml. Keep the shape from references/groups-rules-dns.md.

- Keep the order list fixed and emit exact DOMAIN rules before suffix rules for the same target. A target may carry both.

- Pin the exchange region explicitly and never let it inherit the US AI pool. Check the exchange own docs for close-only regions before pinning. Taiwan is close-only for Polymarket on frontend and API while Hong Kong is unrestricted.

- Lock external rule sources in config/rules.lock.json with repository, revision and blob hashes. Never expand a third party payload at build time.

## Write the builder

- Implement read_sources with a loader that downloads the airport subscription and appends EXTRA_PROXIES_JSON entries. Rename self-hosted nodes to flag Own name and keep airport names verbatim.

- Filter out info pseudo nodes and localhost servers. Fail the build on an upstream dialer-proxy, a duplicate node name or a missing server, type or port.

- Infer regions from node names for US, HK, TW, JP and SG only. Do not re-sort nodes. The only sort is the PRE front-hop tiers.

- Build the 21 groups with the member formulas in references/groups-rules-dns.md. Append the landing as a selectable member where the reference says so and keep each default unchanged.

- Emit rules in the order in references/groups-rules-dns.md and end with exactly one MATCH. Validate every reference, reject every dependency cycle including dialer-proxy chains, and fail closed on an empty required pool.

- Apply group icons in one post pass over the finished config so every reference stays consistent, then validate the renamed result.

- Keep the top level fields and the DNS block exactly as specified in references/groups-rules-dns.md.

## Write the Shadowrocket exporter

- Convert each node type with the mapping in the reference implementation and fail the build on an unsupported type or transport. Only tcp and ws transports are supported.

- Map each landing node to a CHAIN relay line and rewrite group members to the CHAIN name. Skip PROCESS-NAME rules and report them in the degradation block.

- Require a native Shadowrocket source for every RULE-SET or fail the build. Do not export listeners. Write the header line that says chain, DNS and UDP need iOS device verification.

- Return a degradation report with skipped rules, unexported listeners, account isolation limits, chain syntax status, DNS differences and external rule differences.

## Write the subscription downloader

- Download with curl and a desktop client user agent first. Cap the body at 20 MB and time out fast.

- When direct download fails, retry through up to three airport nodes taken from the previously published profile, each time through a throwaway local Mihomo process. Return only fresh bytes.

- Never log the subscription URL or curl stderr. Pass the URL to curl through stdin config.

## Wire up automation

- Add a branch workflow that runs tests, builds and publishes profiles back to the same branch with a skip ci message. Trigger it on push excluding profiles and on dispatch.

- Add a build-v2 job to the main workflow on the same schedule and have it publish to the branch. Use a concurrency group with cancel-in-progress false.

- Run a manual workflow run after every code or policy change and verify the run before telling the user it is done.

## Verify before you ship

- Run the local regression suite with `python -m unittest discover -s tests` and require all tests to pass. Add a test for every new group, rule or default you introduce.

- Check the generated report.json for node, group and rule counts and compare them with the previous build. Open the generated output and confirm the landing node, the PRE group and the MATCH rule are present.

- Verify in a client that each business group selects its intended exit and that only connections with a remote IP count on the connections page. Rows with a dash are DNS records, not connections.

- Treat a panel success message, a billed charge or a successful install as unproven until the generated file and the client both show the result.

## Gotchas

- A group cycle makes every Mihomo client reject the config. The cycle check is a fixed acceptance item for every change.

- A REALITY server that requires X25519MLKEM768 rejects handshakes without it, so a VLESS node needs support-x25519mlkem768 true in reality-opts. A missing flag looks like a node timeout.

- GitHub Actions runner IPs are refused by some airport subscription endpoints, so direct download fails there while airport node IPs pass. That is why the downloader has the cached node fallback.

- A missing suffix such as googleapis.cn falls through to the direct rule set and breaks Play installs. Add the suffix and rebuild.

- QUIC traffic goes direct because the SOCKS5 landing cannot carry UDP. A leak test that shows a different DNS and exit is usually this UDP bypass, not a DNS leak. Check the connections page for UDP direct rows before changing DNS.

- The merged GOOGLE group shares one selection between Hong Kong and US accounts. Do not describe it as split.

- Keep manual group selections out of the builder until the user confirms a trial. Defaults in code change only after the user says so.

- When a browser task hits two factor authentication, stop and let the user complete it himself. Never ask for the code in chat and never type it.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for repo reads and the web upload flow used by `browser.browse`.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub](https://github.com/) for repo files, branches, secrets, workflow runs and the web upload flow. Carry the exact file path, branch, commit message and verification checks into the browser task and verify the commit SHA and the file content at branch HEAD.

## Alternatives for better results

- When the user only needs a subscription without per-app routing, the production v16 merge script on main is simpler and already live. Offer it before building a new v2 line.

- When a business needs a different exit region, add a region pool and a group instead of bending an existing pinned group. Pinned groups never gain a member from another region.
