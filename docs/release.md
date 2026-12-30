# Utsuri release and distribution guide

- **Published release** includes the npm CLI `0.3.15` and the aggregate Plugin in [GitHub Release `v0.3.15`](https://github.com/hokupod/utsuri/releases/tag/v0.3.15).
- **Verified public Git Plugin** `0.3.15` from [PR #199](https://github.com/hokupod/utsuri/pull/199) pins `@utsu-ri/cli@0.3.15` on both hosts.
- **Publisher**: `hokupod`
- **npm maintainer**: `hokupod-npm`
- **License**: `AGPL-3.0-or-later`

## Maintenance versus publication

Dependency maintenance may repair reviewed generated artifacts using the bounded procedure in `CONTRIBUTING.md`. Every resulting PR still requires successful exact-head CI. Development-only updates with unchanged release artifacts may be merged without starting publication; collect release-affecting updates into one synchronized patch release. A merged update alone does not authorize publication or change public availability.

## Release boundary

`.github/workflows/distribution-candidate.yml` is the default, manually dispatched release check. It produces a private GitHub Actions artifact and has no registry-write or OIDC permission. It does not publish, tag, promote, or approve an npm version.

`.github/workflows/release.yml` runs only after an operator pushes an annotated `v*` tag. It requires the tag to match the root and CLI versions and to point to the exact `origin/main` commit. Registry writes are confined to its protected `release` environment and use GitHub OIDC trusted publishing without an npm token.

The protected tag workflow published all five npm packages at `0.3.15`. Tag creation and release-environment approval remain separate operator actions. A missing package identity or trusted-publisher configuration is release drift: stop and restore the protected configuration instead of falling back to a manual publish.

## Two distribution surfaces and authorization

The aggregate Plugin and Git Marketplace Plugin are independent outputs:

- The aggregate Plugin is assembled only inside a verified release candidate from the root manifests and bundled `skills/` tree. It contains compiled CLI/runtime assets and all four architecture-matched native helpers in the multi-platform candidate.
- The Git Marketplace Plugin is tracked under `plugins/utsuri/`. It contains only manifests plus a deterministic documentation-only Skill, and starts an exact published CLI through native `npx`. Git catalog files and `plugins/utsuri/` must never enter the aggregate artifact.

CLI release and Git Plugin promotion are separate operations and approvals. Preparation changes the root/CLI identity and aggregate manifests to the next stable version. It leaves the entire Git Plugin tree, both marketplace catalogs, and the Git distribution identity at the previous verified public version. Ordinary verification accepts this state only when the previous surface matches its recorded public Git commit byte-for-byte and mode-for-mode, that commit follows its annotated release tag and is reachable from `origin/main`, and the public verification record remains unchanged from `origin/main`. Fetch main and release tags before local verification; CI retrieves complete history.

The previous Git Plugin is checked against its own published canonical Skill and illustration; the candidate aggregate uses current source inputs. The required `Bun / primary` CI job independently runs its exact pin through native `npx` and `bunx` before Safe-chain setup, so synchronizing an unpublished pin cannot pass that gate. The legacy unrestricted root-version-skew allowance is not used. The Skill sync command refuses the staged state; post-publication promotion is the only version-advance path.

After the target CLI is publicly verified, the promotion workflow and local `plugin-promote.mjs --version VERSION --write` transaction verify that exact public version before changing Git Plugin manifests, pin, generated Skill, catalogs, and distribution identity together. The source-change PR requires fresh CI and another exact-public-pin smoke. Public Git verification then records the promoted source commit, which may follow the annotated CLI release tag. Final synchronized availability requires both phases and live installation verification; no source change alone authorizes publication or promotion.

The root `package.json` sets the CLI and aggregate Plugin version. The Git Plugin manifests and `distribution` in the [runtime record](compatibility/plugin-runtime.json) identify the public Git Plugin `0.3.15`. The `publicGitVerification` entry records the independent installation checks at commit `59abec27` with `@utsu-ri/cli@0.3.15`. The public Git record binds the promoted source commit separately from its immutable CLI release tag. Complete SemVer is mandatory. Verification rejects `latest`, tags, ranges, and workspace specifiers.

## Package identities

| Artifact         | Package or directory        | Runtime target        |
| ---------------- | --------------------------- | --------------------- |
| CLI              | `@utsu-ri/cli`              | Node 22 and 24        |
| Native helper    | `@utsu-ri/cli-darwin-arm64` | macOS arm64           |
| Native helper    | `@utsu-ri/cli-darwin-x64`   | macOS x64             |
| Native helper    | `@utsu-ri/cli-linux-arm64`  | Linux arm64           |
| Native helper    | `@utsu-ri/cli-linux-x64`    | Linux x64             |
| Aggregate Plugin | `plugin/` in the candidate  | Codex and Claude Code |
| Git Plugin       | `plugins/utsuri/` in Git    | Codex and Claude Code |

The CLI JavaScript is bundled. Private workspace packages are never registry runtime dependencies. Each native package contains exactly `LICENSE`, `package.json`, `bin/utsuri-fs-ops`, `integrity.json`, and `proof.json` according to the release manifest contract. The proof binds the separately reviewed source hash used to build the helper.

## Candidate workflow

`.github/workflows/distribution-candidate.yml` is manually dispatched or called by the tag-triggered release workflow.

1. Build and execute the native-helper proof on matching GitHub-hosted runners for all four targets.
2. Pack each exact native optional package.
3. Reconstruct the four verified helper directories in the aggregate job.
4. Assemble the private-staged CLI and aggregate Plugin.
5. Verify exact recursive inventories, file hashes, source/proof binding, architecture, and executable modes.
6. Pack all npm tarballs and carry the manifest-bound Plugin tree without extracting an intermediate archive.
7. Create the deterministic aggregate Plugin archive, `release-assets.json`, and `SHA256SUMS`; verify their exact inventory and bytes.
8. Install only the exact local CLI and current-platform helper tarballs under Node 22 and Node 24 with registry fallback disabled.
9. Upload the candidate artifact with seven-day retention.

Candidate assembly explicitly omits `.claude-plugin/marketplace.json`, `.agents/`, and `plugins/utsuri/`. The aggregate verifier rejects any Git Marketplace catalog or Plugin source path in its manifest.

Local structural verification uses:

```bash
node scripts/safe-chain.mjs bun run build
node scripts/safe-chain.mjs bun run verify:release-layout
node scripts/safe-chain.mjs bun run verify:sbom
node scripts/safe-chain.mjs bun run eval:skills
claude plugin validate . --strict
```

The four-platform aggregate cannot be claimed from one host. The workflow must provide the architecture-matched proof for every target.

## Exact artifact rules

- Assemble public packages only in a newly created private staging directory.
- Reject symlinks, extra files, missing files, install lifecycle scripts, private workspace dependencies, mutable-branch documentation links, and former identifiers.
- Preserve native helper mode `0755`; preserve ordinary file mode `0644`.
- Bind every candidate file in `candidate-manifest.json` by SHA-256 and mode.
- Bind each npm tarball and the deterministic Plugin archive in `release-assets.json` by SHA-256, byte size, and npm SHA-512 integrity where applicable. Generate exact `SHA256SUMS` from that manifest.
- Transport regular files through Actions artifacts, verify their hashes, then restore only manifest-declared `0644` / `0755` modes. Never extract a downloaded Plugin or helper tarball in the candidate or promotion workflow.
- Create the promoted Plugin archive only from the exact tree that passed manifest, release-layout, Skill, and Claude strict validation.
- Verify the helper architecture from its executable bytes, not its directory name.
- Require the audited platform no-replace operation; never fall back to ordinary `rename`.
- Install generated tarballs in an isolated directory with an empty user config, isolated cache, `--ignore-scripts`, and no workspace or ambient CLI fallback.

## CI review artifacts

`utsuri pack` writes `report.zip`, `report.json`, and `ci-summary.json` to a new output directory. A configured `failOn` match returns exit code `10` after preserving all artifacts. The CLI never uploads them; `.github/workflows/ci.yml` owns artifact upload and retention.

## Protected release workflow

The tag-triggered workflow performs these ordered gates:

1. Require an annotated `v<version>` tag at the exact `main` commit, a dated CHANGELOG entry, and successful exact-main CI.
2. Scan the complete release history for private local paths and secrets with the repository scanner and Gitleaks.
3. Call the same read-only four-platform Distribution Candidate workflow.
4. Enter the protected `release` environment with `id-token: write`, verify the downloaded candidate, and publish through npm trusted publishing without `NODE_AUTH_TOKEN` or `NPM_TOKEN`.
5. Process the four helper packages before the CLI. A missing version is published; an existing version is accepted only when registry integrity exactly equals the candidate. Different bytes fail closed, allowing safe recovery after a partial multi-package publish.
6. Run the exact published SemVer through native `npx` and `bunx` before Safe-chain setup. Require one strict version JSON line plus strict `initialize` and `tools/list` NDJSON, no stderr, no notices, no ambient fallback, the exact broker identity, six bounded tools, and no arbitrary path/session/destination input.
7. Create a draft GitHub Release, upload the five npm tarballs, Plugin archive, manifests, and checksums, then publish the draft only after every upload succeeds. Any pre-existing release fails closed instead of bypassing asset verification.

Required repository configuration mirrors Kyoso:

- GitHub Environment `release`, with the repository owner as required reviewer;
- active tag ruleset `protect-release-tags` for `refs/tags/v*`, restricting creation, update, and deletion with only the intended repository-role bypass; and
- an npm trusted publisher on each of the five packages with owner `hokupod`, repository `utsuri`, workflow `release.yml`, and environment `release`.

## Tag-triggered release procedure

1. Merge the verified CLI/aggregate candidate to `main`, retaining the unchanged verified public Git Plugin, and require successful exact-main CI.
2. Use the existing protected GitHub Actions OIDC publisher. Local npm login, a local token, and an authenticated trusted-publisher settings query are not prerequisites. Confirm the five package identities and target-version availability through public registry metadata; never change publisher permissions or fall back to a local publish when Actions rejects publication.
3. Run the manual Distribution Candidate workflow on the exact `main` commit. Verify the exact run SHA and successful four-platform candidate before tagging.
4. Read the target SemVer from the verified candidate and confirm that it matches the root and CLI versions at the exact `main` commit. Confirm that none of the five target package versions already exists. If one exists, reconcile its registry integrity against the approved candidate before continuing.
5. Confirm the corresponding `v<version>` tag does not exist; create the annotated tag at the still-current exact `main` commit and push only that tag through the existing owner-authorized role. If the tag already exists, follow the immutable-tag recovery procedure below instead of moving or recreating it.
6. Approve the protected `release` environment. The workflow publishes the four helpers before the CLI, verifies every registry integrity, runs native `npx` and `bunx` smoke, and creates the immutable GitHub Release. An actual rejection stops publication; do not create credentials or use another route.
7. Verify the published tag, five package integrities, provenance, and release assets. The Git Plugin continues to execute its previous verified public pin throughout this phase.
8. Run post-publication promotion below, normally merge its separately verified source PR, then perform public Git-source installation and new-process runtime checks before declaring synchronized availability.

Do not declare a release publicly available until step 8 succeeds. A later release remains publicly available while its new candidate is prepared; documentation alone is not a release-authorization signal.

After npm accepts a package, registry integrity verification waits up to ten minutes for propagation without publishing it again. A different integrity fails immediately, and an exhausted wait stops before the next package. If publication fails after some package versions appear, wait for any accepted package to become visible, reconcile it against the candidate, and rerun the same immutable tag workflow; the integrity reconciliation accepts only exact candidate bytes. Never move or recreate the tag. If a draft GitHub Release remains after an upload failure, the workflow intentionally refuses to overwrite it; inspect and reconcile that draft explicitly before retrying. Follow [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/) and [npm provenance](https://docs.npmjs.com/generating-provenance-statements/) for current operator-side behavior.

## Post-publication promotion

`.github/workflows/plugin-promotion.yml` is manually dispatched only after a separate publication approval. It must:

1. run `scripts/verify-published-cli.mjs` before Safe-chain setup or dependency installation;
2. execute the exact SemVer through native `npx` and `bunx` with isolated cache/config and strict JSON plus MCP NDJSON stdout;
3. reject `latest`, ranges, notices, ambient executables, unsafe tool schemas, timeouts, and surviving descendants;
4. download the approved candidate by exact workflow run ID and verify the aggregate Plugin against its candidate manifest;
5. install and verify the exact published current-platform helper and CLI;
6. run `plugin-promote.mjs` with one operator-supplied exact version in its default no-write dry-run mode; its controlled preflight verifies the tracked Git Plugin inventory, coherent previous version and exact pin, generated Skill digest, and allowed environment inputs; and
7. rerun Skill evaluations and Claude strict validation before uploading the separately verified aggregate Plugin artifact.

Ordinary `plugin:verify` validates the staged preimage against the recorded published source and validates the synchronized result against current canonical inputs. The workflow never passes `--write`, commits, pushes, or opens a pull request. After the dry-run passes, an operator may separately authorize a local `--write`. The write rechecks every preimage, stages same-directory files, atomically replaces only the declared catalog/manifest/generated-Skill/compatibility targets, and runs the complete strict Plugin verifier. Any post-write failure restores every original byte and mode; rollback failure is terminal and must be investigated before retrying. The separate source-change CI also requires ordinary `plugin:verify` after the synchronized bytes are committed for review.

Commit, push, pull request, and merge remain further separate approvals. Only after the exact promoted source is merged and publicly reachable may an operator run live Git-source installation in isolated Codex and Claude configurations. Record the exact commit, host versions, package identity, and sanitized boolean results. Never copy raw session values, credentials, local paths, or support correspondence into repository evidence.

No post-publication smoke may filter wrapper output to make invalid JSON appear valid.

## Verified synchronized `0.3.15` release

The protected release workflow published the CLI from tag `v0.3.15` at `557e7e7b25d730870bb151cf5a2b5b62964b050b`. [PR #199](https://github.com/hokupod/utsuri/pull/199) promoted the Git Plugin to `59abec277797561f70c556e1c69cebdeb5702a71`.

On 2026-12-30, Codex `0.179.0` and Claude Code `2.1.354` each fetched that commit from the public Git marketplace in an isolated profile.

- Both hosts listed, installed, and enabled the Plugin. All 14 installed files matched the commit in bytes and modes, including the Skill and both MCP configurations.
- Native `npx` started `@utsu-ri/cli@0.3.15`. Codex App Server discovered broker `0.3.15` and all six review tools. Claude Code reported `connected` through `mcp_status` with the same broker version and tools.
- Codex used App Server `config/value/write` for disablement. Claude Code used `plugin disable`. Fresh processes on both hosts showed no Utsuri MCP after disablement and again after uninstallation. Both host CLIs removed their marketplaces.
- The probes used synthetic session inputs without model inference, real credentials, or direct configuration or database edits.

The [previous runtime record](https://github.com/hokupod/utsuri/blob/59abec277797561f70c556e1c69cebdeb5702a71/docs/compatibility/plugin-runtime.json) preserves the `0.3.14` checks.

## Verified synchronized `0.3.14` release

The protected release workflow published the CLI from tag `v0.3.14` at `389eb5fee3093a1918f4bd0de95e29580f6261e6`. [PR #195](https://github.com/hokupod/utsuri/pull/195) promoted the Git Plugin to `9dcf382e3b0f95b446b7e54b133f660dcb1092ea`.

On 2026-12-29, Codex `0.179.0` and Claude Code `2.1.354` each fetched that commit from the public Git marketplace in an isolated profile.

- Both hosts listed, installed, and enabled the Plugin. All 14 installed files matched the commit in bytes and modes, including the Skill and both MCP configurations.
- Native `npx` started `@utsu-ri/cli@0.3.14`. Codex App Server discovered broker `0.3.14` and all six review tools. Claude Code reported `connected` through `mcp_status` with the same broker version and tools.
- Codex used App Server `config/value/write` for disablement. Claude Code used `plugin disable`. Fresh processes on both hosts showed no Utsuri MCP after disablement and again after uninstallation. Both host CLIs removed their marketplaces.
- The probes used synthetic session inputs without model inference, real credentials, or direct configuration or database edits.

The [previous runtime record](https://github.com/hokupod/utsuri/blob/9dcf382e3b0f95b446b7e54b133f660dcb1092ea/docs/compatibility/plugin-runtime.json) preserves the `0.3.13` checks.

## Verified synchronized `0.3.13` release

The protected release workflow published the CLI from tag `v0.3.13` at `b7045e8abe1492d5b82066cc9159fc5615d8cfd6`. [PR #191](https://github.com/hokupod/utsuri/pull/191) promoted the Git Plugin to `92a381b79da85cda1867d28733a6ea56f83d8078`.

On 2026-12-27, Codex `0.179.0` and Claude Code `2.1.354` each fetched that commit from the public Git marketplace in an isolated profile.

- Both hosts listed, installed, and enabled the Plugin. All 14 installed files matched the commit in bytes and modes, including the Skill and both MCP configurations.
- Native `npx` started `@utsu-ri/cli@0.3.13`. Codex App Server discovered broker `0.3.13` and all six review tools. Claude Code reported `connected` through `mcp_status` with the same broker version and tools.
- Codex used App Server `config/value/write` for disablement. Claude Code used `plugin disable`. Fresh processes on both hosts showed no Utsuri MCP after disablement and again after uninstallation. Both host CLIs removed their marketplaces.
- The probes used synthetic session inputs without model inference, real credentials, or direct configuration or database edits.

The [previous runtime record](https://github.com/hokupod/utsuri/blob/92a381b79da85cda1867d28733a6ea56f83d8078/docs/compatibility/plugin-runtime.json) preserves the `0.3.12` checks.

## Verified synchronized `0.3.12` release

The protected release workflow published the CLI from tag `v0.3.12` at `f8ae62da02b01f49e986bfd9ef1fa32e4553b2ad`. [PR #188](https://github.com/hokupod/utsuri/pull/188) promoted the Git Plugin to `a3ed4206f5a4718dc26b58f0b6d779c4ba8c0a8a`.

On 2026-12-26, Codex `0.179.0` and Claude Code `2.1.354` each fetched that commit from the public Git marketplace in an isolated profile.

- Both hosts listed, installed, and enabled the Plugin. All 14 installed files matched the commit in bytes and modes, including the Skill and both MCP pins.
- Native `npx` started `@utsu-ri/cli@0.3.12`. Codex App Server listed broker `0.3.12` and all six review tools. Claude Code reported `connected` with the same broker version and tools through `mcp_status`.
- Fresh processes on both hosts showed no Utsuri MCP after disablement and again after removal. Codex used App Server `config/value/write` for disablement. The host CLIs removed both installations and marketplaces.
- The probes used synthetic session inputs without model inference, paid API calls, or direct configuration or database edits.

The [previous runtime record](https://github.com/hokupod/utsuri/blob/a3ed4206f5a4718dc26b58f0b6d779c4ba8c0a8a/docs/compatibility/plugin-runtime.json) preserves the `0.3.8` checks.

## Verified synchronized `0.3.8` release

The 2026-11-18 CLI publication used annotated tag `v0.3.8` at source commit `e86dccad32f56bd60d2908e68a1892a4054b44b5`:

- [Preparation PR #143](https://github.com/hokupod/utsuri/pull/143), [exact-main CI](https://github.com/hokupod/utsuri/actions/runs/44225687430), and the [four-platform candidate](https://github.com/hokupod/utsuri/actions/runs/44226236979) passed, including isolated exact-tarball installs under Node 22, 24, and 26. The release rebuild matched all 47 approved candidate files in bytes and modes.
- The [protected Release workflow](https://github.com/hokupod/utsuri/actions/runs/44227049833) published all five packages through existing OIDC settings, passed native public `npx`/`bunx` JSON and MCP checks, and published [GitHub Release `v0.3.8`](https://github.com/hokupod/utsuri/releases/tag/v0.3.8). All five public tarballs matched the candidate, with verified registry signatures and Sigstore SLSA provenance bound to the tag, source, and workflow. All nine public Release assets also matched the candidate.
- [Post-publication promotion verification](https://github.com/hokupod/utsuri/actions/runs/44229775178) passed. [Promotion PR #144](https://github.com/hokupod/utsuri/pull/144) was normally merged to `81b94d2b4240e6ed8383daefac36eeedd68a1105`; its [exact-main CI](https://github.com/hokupod/utsuri/actions/runs/44231930716) passed all required checks.
- Isolated public Git-source installations at that promoted commit passed the recorded lifecycle contract on Codex `0.169.0` and Claude Code `2.1.325`. Installed Plugin files matched the public source in bytes and modes, both pins matched the public CLI, Codex discovered the new broker `0.3.8` and all six tools, and Claude connected to the MCP. Both hosts stopped exposing the MCP after disablement and removal. Codex disablement used the documented App Server configuration API only in the isolated profile. No model inference, paid API test, direct configuration-file edits, or database edits were used. These checks do not claim a model-driven conversation round trip.
- The public macOS arm64 tarballs passed an offline isolated install, native-helper architecture/proof validation, exact version JSON, report finalization, and strict report validation. The test Plugins and marketplaces were removed through official host CLIs. Existing user configuration hashes were unchanged. Existing chats and MCP processes were not stopped.

## Verified synchronized `0.3.7` release

The 2026-10-29 CLI publication used annotated tag `v0.3.7` at source commit `695a0f38dca2911fef94db9b7e8deddf5755981e`:

- [Exact-main CI](https://github.com/hokupod/utsuri/actions/runs/40854706950) and the [four-platform candidate](https://github.com/hokupod/utsuri/actions/runs/40855226464) succeeded, including isolated exact-tarball installs under Node 22 and 24.
- The [protected Release workflow](https://github.com/hokupod/utsuri/actions/runs/40855818221) published all five packages through existing OIDC settings, passed native published `npx`/`bunx` JSON and MCP checks, and published [GitHub Release `v0.3.7`](https://github.com/hokupod/utsuri/releases/tag/v0.3.7).
- Independent verification matched all five public tarball bytes and integrities, registry signatures, and Sigstore SLSA provenance to that tag/source/workflow; all nine public Release assets matched the approved candidate.
- [Post-publication promotion verification](https://github.com/hokupod/utsuri/actions/runs/40858399337) passed. [Promotion PR #126](https://github.com/hokupod/utsuri/pull/126) was normally merged to `7aca81a1f90cbef50fde2f51c7952f56cfa3f2f0`; its [exact-main CI](https://github.com/hokupod/utsuri/actions/runs/40862961328) passed all required checks.
- Isolated public Git-source installations at that promoted source passed the recorded lifecycle contract on Codex `0.165.0` and Claude Code `2.1.312`: exact pin, installation/enabled state, MCP discovery/connection, and disabled/removed behavior. Codex used the [documented App Server configuration API](https://developers.openai.com/codex/app-server) only inside the isolated configuration; no direct configuration-file or database edits were used. Synthetic host session inputs were confined to temporary workspaces, with no model inference or paid API test. These checks do not claim a real model-driven conversation round trip.
- The Mac's existing Codex Plugin was upgraded through `codex plugin marketplace upgrade utsuri --json`. Its enabled state and policies were preserved, its exact CLI pin is `@utsu-ri/cli@0.3.7`, and a new MCP process reported broker version `0.3.7` with all six bounded tools and no discovery error. Existing chats and MCP processes were not forcibly stopped.
- The formal public macOS arm64 tarballs also passed an offline isolated install, native-helper architecture/proof validation, exact version JSON, report finalization, and strict report validation. The temporary installations and isolated host configurations were removed.

## Verified synchronized `0.3.3` release

The 2026-09-07 release completed every external publication gate:

- exact release source commit `3680a056060b192d05448b3d785d7f5555611391` passed `main` CI run `34072412571` and four-platform Distribution Candidate run `34072618846`;
- all five exact npm package versions were published with candidate-matching integrity and SLSA provenance through protected Release run `34077275746`;
- [GitHub Release `v0.3.3`](https://github.com/hokupod/utsuri/releases/tag/v0.3.3) was published with the bound candidate manifest, checksums, five tarballs, and aggregate Plugin archive;
- promotion run `34077718476` verified the exact public CLI, helper, approved candidate manifest, Skill evaluations, and Claude strict validation; and
- isolated public Git-source installations on Codex `0.151.0` and Claude Code `2.1.251` verified the sanitized contract in the [historical availability record](https://github.com/hokupod/utsuri/blob/39d369e1671ff84705f00999fa6c870b938472c2/docs/compatibility/plugin-runtime.json).

## Verified synchronized `0.3.4` release

The 2026-09-11 release completed every external publication gate:

- exact release source commit `6d950103a4ccc7906f025accf7c90524caaadbbe` passed `main` CI run `34434632854` and four-platform Distribution Candidate run `34434907555`;
- protected Release run `34546244737` reproduced the approved candidate byte-for-byte, published all five exact npm packages with matching integrity and SLSA provenance, and passed native `npx` and `bunx` smoke;
- npm propagation exceeded the original one-minute wait. Attempts 2–4 reconciled already-published versions against the same candidate and completed the same immutable tag; no package or tag was replaced;
- [GitHub Release `v0.3.4`](https://github.com/hokupod/utsuri/releases/tag/v0.3.4) published all nine expected assets, and their downloaded bytes matched the approved candidate;
- promotion run `34548180981` passed the public CLI/helper, candidate manifest, Skill evaluations, and Claude strict validation. All 38 promoted Plugin files matched the released aggregate payload in bytes and modes; and
- isolated public Git-source installations on Codex `0.151.0` and Claude Code `2.1.251` verified the exact commit and package pin, six MCP tools, disablement, and removal as recorded in the [historical availability record](https://github.com/hokupod/utsuri/blob/74c66d78256cab7680199e11cd31da60851d8473/docs/compatibility/plugin-runtime.json). Claude's first probe ended before MCP initialization; the retained isolated installation passed the subsequent connection probe.

The subsequent maintenance change extends the bounded registry propagation wait to ten minutes. It preserves exact integrity checks, publishes each missing package only once per attempt, and stops before the next package when verification fails. It does not alter the published `v0.3.4` tag or artifacts.

## Verified synchronized `0.3.5` release

The 2026-09-17 release completed every external publication gate:

- exact source `e3036e1acdccb765cfad8d9d7fb6b398f440e4cd` passed main CI `35191523340` and four-platform Distribution Candidate `35191827174`;
- protected Release run `35192132195` reproduced the approved candidate and published all five exact npm packages with matching integrity and source-bound SLSA provenance; native `npx` and `bunx` smoke passed;
- [GitHub Release `v0.3.5`](https://github.com/hokupod/utsuri/releases/tag/v0.3.5) contains all nine expected assets, whose downloaded bytes match the approved candidate;
- promotion run `35193311630` verified the exact public CLI/helper, candidate-bound aggregate Plugin, Skill evaluations, and Claude strict validation; and
- isolated public Git installations on Codex `0.151.0` and Claude Code `2.1.251` verified the release source, exact package pin, MCP availability, and lifecycle behavior recorded in `docs/compatibility/plugin-runtime.json`.

## Verified synchronized `0.3.6` release

The 2026-10-05 release completed every external publication gate:

- exact source `adf875f0fbb398202a93500b3ec47e0aa78e869a` passed main CI `37305928827` and four-platform Distribution Candidate `37306404118`;
- protected Release run `37307692895` reproduced the approved candidate in bytes and modes, published all five exact npm packages with matching integrity, valid registry signatures and source-bound SLSA provenance, and passed native `npx` and `bunx` smoke;
- [GitHub Release `v0.3.6`](https://github.com/hokupod/utsuri/releases/tag/v0.3.6) contains all nine expected assets, whose downloaded bytes match the approved candidate;
- promotion run `37309919463` verified the exact public CLI/helper, candidate-bound aggregate Plugin, Skill evaluations, and Claude strict validation. All 38 promoted Plugin files match the approved payload in bytes and modes; and
- isolated public Git installations on Codex `0.151.0` and Claude Code `2.1.251` verified the release source, exact package pin, MCP availability, and lifecycle behavior recorded in `docs/compatibility/plugin-runtime.json`.
