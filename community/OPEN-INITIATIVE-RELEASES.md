# NDvisible Compounds · Open Initiatives
**BUILD · EXCHANGE · GROW**

Our public community work is organized into distinct initiatives. Explore the existing public foundations and contribute through the linked community. Releases remain separate from private commercial engineering.

| Initiative | Purpose | Current public entry |
|---|---|---|
| Simplex | Evidence-led, visual-first software engineering foundation | [Community](https://ndvisible-simplex-protocol.vercel.app/) · [Join](https://github.com/RichVillain/RichVillain/issues/4) |
| 3I Atlas | Anti-slop initiative: evaluate claims, sources and outcomes | [Open initiative](https://ndvisible-3i-atlas.vercel.app/) · [Discussion](https://github.com/RichVillain/RichVillain/issues/6) |
| Five Senses | A review practice for how software feels and what actually works | [Open initiative](https://ndvisible-five-senses.vercel.app/) · [Discussion](https://github.com/RichVillain/RichVillain/issues/5) |
| BarterSource | Open collaboration and contribution exchange | [Identity and founding initiative](BRAND-BADGES.md#bartersource) |
| DOOM | Free developer workflow experience | Community release candidate; runnable public release not yet verified · [Volunteer as a founding tester or contributor](https://github.com/RichVillain/RichVillain/issues/7) |
| Simplex Pro | Private major edition of Simplex | Proprietary; not a public source release |

## External community participation

Account-level participation checked December 25, 2026. These independent NDvisible status badges describe scope, not outside-issued credentials.

| Open community | Open community |
| --- | --- |
| <a href="https://openjsf.org/collaboration">OpenJS Foundation</a><br><img src="../assets/community/slack-joined.svg" alt="Slack community joined" width="144" height="40"><br><sub>NDvisible Compounds</sub> | <a href="https://owasp.org/slack/invite">OWASP</a><br><img src="../assets/community/slack-joined.svg" alt="Slack community joined" width="144" height="40"><br><sub>Level0 public software</sub> |
| <a href="https://openssf.org/getinvolved/">OpenSSF</a><br><img src="../assets/community/slack-joined.svg" alt="Slack community joined" width="144" height="40"><br><sub>Level0 public software</sub> | <a href="https://www.internetsociety.org/become-a-member/">Internet Society</a><br><img src="../assets/community/individual-member.svg" alt="Individual member" width="144" height="40"><br><sub>Individual account</sub> |
| <a href="https://developers.redhat.com/about">Red Hat Developer</a><br><img src="../assets/community/developer-program.svg" alt="Developer program" width="144" height="40"><br><sub>Individual account</sub> | <a href="https://www.sigstore.dev/community/">Sigstore</a><br><img src="../assets/community/slack-joined.svg" alt="Slack community joined" width="144" height="40"><br><sub>Level0 public software</sub> |

Community workspace access is not formal corporate membership, sponsorship, certification, project acceptance, or endorsement. The Level0 entries concern public software participation only, not Level0 research or Level0 Design. Individual memberships and developer-program access do not transfer to companies or projects.

### Badge usage

The three original status pictograms contain no third-party logos or stylized marks. Organization names are plain reference links. Participation status was checked against account records; those records contain private details and are not published. Official links explain the programs, not our individual account status. Refer to each organization's current usage guidance before displaying its own marks: [OpenJS Foundation](https://trademark-policy.openjsf.org/) · [OWASP](https://owasp.org/policy/owasp-word-mark-usage-guidelines) · [OpenSSF](https://openssf.org/about/brand-guidelines/) · [Internet Society](https://www.internetsociety.org/sharing-our-content/) · [Red Hat](https://www.redhat.com/en/about/trademark-guidelines-and-policies).

## Token economy · research benchmark, December 24, 2026

A controlled test on a 21-file Simplex Pro document snapshot compared repeated full-context input against scoped exact-source retrieval.

| Measurement | Full | Scoped | Reduction |
|---|---:|---:|---:|
| Four-task input context, conservative scope | 35,252 | 10,874 | 69.15% |
| Six-task context + fixed evidence replay, task-specific scope and reference index | 53,906 | 6,391 | 88.14% |

Both use an exact OpenAI-compatible tokenizer. The six-task check retained all 27 selected source-evidence checkpoints. These are deterministic token counts, not production model usage, generated-answer quality, latency or financial savings. A one-file task became more expensive with an unnecessary index, so the strategy must choose context depth appropriately. Next step: matched runtime tasks with independent outcome checks and full usage accounting.

## Simplex Pro · combined planning and visual communication

![Simplex Pro combined benchmark: 63.68% total text-token reduction with skill reuse, 52.15% with skill reload, 38.83% response reduction, and 33.3% in a separate communication-only test](simplex-pro-token-benchmark.svg)

Four matched authored planning fixtures, with identical user answers and full integrated instruction overhead, compared full-context input against scoped retrieval, integrated planning and compact labels. All 52 plan-anchor checks passed; 24 questions and 16 plan items remained. The combined result is **36,887 → 13,397 text tokens (63.68%)** with skills loaded once, or **38,381 → 18,365 (52.15%)** with skills reloaded every task. Response tokens fell from 716 to 438 (38.83%). A separate eight-record label comparison retained 39 field values and source pointers: 585 → 390 tokens (33.3%); bracketed badge notation used 428. Results are fixed-payload tokenizer counts, not autonomous retrieval, human comprehension, production usage or financial savings. No private source, skill text or proprietary implementation is disclosed.

## Simplex Pro · communication benchmark

![Verbose prose 585 tokens, compact labels 390 tokens, badge notation 428 tokens; 33.3% text-token reduction in eight fixed records with 39 field values retained](simplex-pro-communication-benchmark.svg)

## Simplex Pro · complex workflow benchmark

![Complex fixed-payload workflow benchmark: 49.42% fewer tokens with retained state, 51.24% fewer with history replay; small-task controls show overhead can increase tokens](simplex-pro-complex-benchmark.svg)

Across 18 matched stages including retries, revised scope, restricted evidence and two one-file controls, the stateful comparison used 38,802 → 19,626 tokens (49.42% fewer); history replay used 153,669 → 74,930 (51.24% fewer). Already-scoped input increased from 15,168 to 19,626 (29.39% more), and the two one-file controls increased from 282 to 2,600. The tradeoff supports adaptive routing rather than loading full instructions indiscriminately. Fixed authored payloads with semantic-marker checks, not live inference or production cost.

## Routing qualification

The local routing selector matched all **1,308 of 1,308** expected decisions in a controlled input matrix, including 12 malformed inputs. In this deliberately broad matrix, 1,284 selected full processing, 16 scoped retrieval, and 8 direct retrieval. These counts are qualification coverage, not real-world workload proportions; this does not demonstrate deployed model execution or universal correctness.

## Simplex Pro · delta reference and lightweight intake

![Delta reference benchmark: 11,314 repeated text tokens versus 3,178 including acknowledgments, 71.91% fewer; one pinned-source intake 1,329 versus 188](simplex-pro-delta-benchmark.svg)

A six-turn fixture with 20 synthetic reference records retained exact reconstruction and included acknowledgment tokens (11,314 → 3,178, 71.91% fewer). A separate actual local loader read one exact pinned source and no extra index or full instructions: 188 versus 1,329 tokens with full instruction overhead; plain direct was 171. Controlled counts, not live model spend or a universal savings guarantee.

## Distribution · scoped source candidates
[Public-scope publication review](open-source/README.md) contains the selected Simplex Open Source, 3I Atlas and Five Senses static source and documentation candidates. Their path-specific notices identify the exact Apache-2.0 or CC BY 4.0 grants; those grants do not apply to the whole repository or any proprietary edition. This is not a completed GitHub release, commercial product qualification, external adoption, or certification. BarterSource and DOOM remain separate distribution boundaries. Brand identity, logos and private research are excluded.

[Developer portfolio](https://kimanidudley.netlify.app/) · [NDvisible storefronts](https://ndvisible-storefront-onboarding.vercel.app/) · [Brand marks](BRAND-BADGES.md)
