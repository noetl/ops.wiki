The **prod release ledger** in [noetl/ops](https://github.com/noetl/ops) is the append-only record of which container *image digest* has been observed running in production (GCP project `shastaratech-noetl-prod`, namespace `noetl`). It exists because the committed Kubernetes manifests are supposed to declare **shape**, not the image that is live. A digest is applied with `kubectl set image` — by `@sha256:…`, not by tag — and a new ledger row is written by hand after that digest is seen on the cluster.

This page describes the files as they stand on `main` after [ops#404](https://github.com/noetl/ops/pull/404) (merged 30 Nov 2026, 7:06 PM PT). Claims below are taken from those files; anything not verified in-repo is marked as such.

## Where it lives

| Path | Role |
| --- | --- |
| [`ci/manifests/noetl/RELEASE-LEDGER.md`](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/RELEASE-LEDGER.md) | Format and rationale. Status line: “format + rationale. The recording step is not wired yet.” |
| [`ci/manifests/noetl/ledger/README.md`](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/ledger/README.md) | Operator-facing how-to: TSV columns, append-only rule, the rollback `kubectl set image` command. |
| [`ci/manifests/noetl/ledger/server-rust.tsv`](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/ledger/server-rust.tsv) | Server control-plane rows. |
| [`ci/manifests/noetl/ledger/noetl-worker-rust.tsv`](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/ledger/noetl-worker-rust.tsv) | Worker rows (user pool, auth pool, system pools, and the command-bus writer all share this one file). |

Those two TSV files are the only ledgers under `ci/manifests/noetl/ledger/` on `main`. There is no ledger file here for the CLI, EHDB as a separate component, or other images.

The directory README points at `../RELEASE-LEDGER.md` for “format and rationale.” The root [README.md](https://github.com/noetl/ops/blob/main/README.md) and [ci/README.md](https://github.com/noetl/ops/blob/main/ci/README.md) do not describe the ledger.

## What a row contains

The header on both TSV files, and the format in [`ledger/README.md`](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/ledger/README.md), is five tab-separated fields:

```
version<TAB>digest<TAB>released_at<TAB>git_sha<TAB>note
```

| Field | What the files actually store |
| --- | --- |
| `version` | The release version string. Server rows use a `v` prefix (`v3.165.5`). Worker rows are mixed (`v6.1.0` earlier, `6.19.2` later). |
| `digest` | The full image digest, `sha256:` plus 64 hex characters. |
| `released_at` | A timestamp for the *release* (ISO-8601 UTC, sometimes only a date, sometimes a placeholder like `2026-09-16T?`). This is **not** always the prod roll time; the roll time, when known, is written in `note`. |
| `git_sha` | Usually a short commit SHA. Some rows use a substitute (`see server#585`, `see worker#403`, `?`, or a SHA with a `^`). |
| `note` | Free text. This is where the **workload target**, **roll clock time**, health checks, feature flags, and the **ROLLBACK TARGET** are recorded. There are no first-class columns for those. |

The component name is the filename, not a column. One worker row may apply to only some of the worker workloads; the `note` has to say which Deployments or StatefulSets actually moved.

[`RELEASE-LEDGER.md`](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/RELEASE-LEDGER.md) shows a four-column example and omits `note`. The files on disk, and the ledger README, have five columns.

Rows are append-only. The ledger README: they are “a *record*, not a representation — they are correct precisely because they are never updated. A row that has gone stale is still a true statement about what ran at that moment.” A hand-written row is supposed to say who observed the digest and why; “a hand-written row with no provenance is worse than no row.”

The release job does not write these rows yet. Both the ledger README and `RELEASE-LEDGER.md` say so. Until it does, a row is appended by hand “at the moment a digest is observed running in prod.”

### Example rows from ops#404

[ops#404](https://github.com/noetl/ops/pull/404) (“docs(ledger): record v3.165.5 and 6.19.2 prod rolls; retarget CQRS and state-builder runbooks”) appended three rows after the 30 Nov 2026 rolls in `shastaratech-noetl-prod`. Digests, per the PR body, “are the full values observed on the cluster (and, for the rollback targets, in the pre-roll STS/Deployment snapshots).”

**Server v3.165.2** — back-filled so the rollback target for v3.165.5 is a recorded *full* digest. `released_at` is the release time (18 Nov 2026, 2:38 PM PT). The PR states the original prod roll time is not invented. The 1:20:29 PM PT `MIRROR_ASYNC=false` stopgap was applied while this image was serving; the ledger does not get a separate config-change row.

```
v3.165.2	sha256:3d5e6959967453f60f38071630f2c4dc2b8ac6577bb662589cca08f55e89cd58	2026-11-18T22:38Z	dc7dc7a9	noetl/server#594 (adiona/frontend#122): lift the execution routes' body cap to 64 MB. Released 2026-11-18T22:38:10Z. Observed running on sts/noetl-server-rust-embedded immediately before the v3.165.5 roll (live change-cause: "roll to v3.165.2 (sha256:3d5e6959) for adiona/frontend#122"; full imageID snapshotted from the STS on 2026-11-30). ⚠ The original prod roll time is not in this ledger — this row is back-filled so the rollback target for v3.165.5 is a recorded full digest, not a truncated hash. On 2026-11-30T21:20:29Z (13:20:29 PT) NOETL_EHDB_EVENTLOG_MIRROR_ASYNC=false was set on this STS (owner-approved stopgap for noetl/ehdb#444); tolerance stayed 30. ROLLBACK TARGET for v3.165.5.
```

**Server v3.165.5** — rolled to `sts/noetl-server-rust-embedded` at 4:46:24 PM PT on 30 Nov 2026, Ready 4:46:50 PM PT, “by image-only kubectl set image.” `released_at` is 4:35 PM PT the same day (`2026-12-01T00:35Z`); the roll is eleven minutes later.

```
v3.165.5	sha256:63d85999ca430e1345eb8a91dc77ed85f30e93d45c037205b66b941fe4a63136	2026-12-01T00:35Z	748c64d6	noetl/server#608 (noetl/ehdb#444): oversize mirror events are terminal; repair runs outside the live queue; per-execution retry lanes; lag recorded at settle (120/300/600 s); parity holds back in-flight events. Also carries v3.165.3 and v3.165.4 (not previously deployed): auth user_id i64 decode, and empty NOETL_* vars treated as unset with fatal config parse errors. Rolled to sts/noetl-server-rust-embedded 2026-12-01T00:46:24Z (16:46:24 PT) by image-only kubectl set image; Ready 00:46:50Z on revision noetl-server-rust-embedded-867764468b. Env byte-identical to before (104 vars), including MIRROR_ASYNC=false and tolerance 30. Health to 00:58Z: 0 ERROR/DROPPED/REFUSED, mirrored 175 dropped 0 oversize 0, parity 7 match 0 divergent. ROLLBACK TARGET v3.165.2 sha256:3d5e6959967453f60f38071630f2c4dc2b8ac6577bb662589cca08f55e89cd58.
```

**Worker 6.19.2** — rolled by digest to the two *system pools only* (shard1 started 5:03:10 PM PT, `system-pool` 5:13:53 PM PT). The user pool, auth pool, and writer were deliberately left on older versions. The rollback target in the note is **6.11.9**, the image those two pools were running, not the previous TSV row (`6.19.0`, the user-pool image).

```
6.19.2	sha256:28b4c5a50a7d281ba1b5c69ec6697ded07dcb3d045fb6ba10f935b26a840312c	2026-11-30T22:57Z	e2d23f5f	noetl/worker#411 (noetl/ehdb#444): an over-cap tier frame is a terminal refusal (rejected / 413 refused_oversize), not an outage; relay body limit 64 MiB (also fixes worker#408). Also carries worker#409/#410 (CI only). Rolled by digest, system pools ONLY: deploy/noetl-worker-system-pool-shard1 started 2026-12-01T01:03:10Z (17:03:10 PT) Ready 01:03:45Z; deploy/noetl-worker-system-pool (the server's tier relay) started 01:13:53Z Ready 01:14:10Z. Health to 01:23Z: both 1/1 Ready 0 restarts, build_info 6.19.2, 0 ERROR, 0 did-not-land; server mirrored 189->385 dropped 0 oversize 0, parity 25 match 0 divergent. ⚠ NOT rolled: deploy/noetl-worker-rust stays 6.19.0 0bdd9a47, deploy/noetl-worker-auth-pool stays 6.18.0 e5b1d72c, sts/noetl-cmdbus-writer stays 6.11.9 sha256:f866f6140476c1ab9e17be888a9bbae8bb792ea0cbaa6666c4b89be1560a3081 (PROTOCOL_VERSION 1 and the 1 MiB request cap unchanged; writer-side tier_service.rs unchanged from 6.11.9 to 6.19.2). ROLLBACK TARGET for the two system pools: 6.11.9 sha256:f866f6140476c1ab9e17be888a9bbae8bb792ea0cbaa6666c4b89be1560a3081.
```

## End-to-end flow: tag, build, digest, deploy, row

`RELEASE-LEDGER.md` describes the *intended* recording step — the release job already resolves the Artifact Registry digest, and appending that value would be “correct **by construction**.” That step is **not wired**. The same document leaves open “which release job writes it, and whether the ledger lives in `ops` or beside each component's releases,” because wiring it means changing the release workflows in `noetl/server` and `noetl/worker`.

What the ops files show happening in practice is the hand path:

```mermaid
flowchart TD
  A["semantic-release cuts a version tag<br/>in noetl/server or noetl/worker"] --> B["Build the image"]
  B --> C["Push the image to a registry"]
  C --> D["Operator records the sha256 digest"]
  D --> E["kubectl set image ... @sha256:..."]
  E --> F["Observe the digest running on the cluster"]
  F --> G["Append a TSV row by hand in noetl/ops"]
```

- **Release.** Rows routinely name a component PR and a git SHA that matches a tagged release (for example server#608 / `748c64d6` for v3.165.5, worker#411 / `e2d23f5f` for 6.19.2). Older worker rows also discuss semantic-release, including a major bump driven by `BREAKING CHANGE` and cases where the tag was chosen by hand because every commit since the previous tag was `ci:`.
- **Build placement (current ops policy, owner decision 27 Nov 2026).** [AGENTS.md](https://github.com/noetl/ops/blob/main/AGENTS.md) and [`scripts/local-build/README.md`](https://github.com/noetl/ops/blob/main/scripts/local-build/README.md) say Linux/amd64 release binaries and `linux/amd64` images are built on the AMD box; Apple Silicon binaries and `linux/arm64` images are built on the Mac Studio; GitHub Actions stays at lightweight checks; Google Cloud Build is not used without an explicit owner OK. [`noetl-publish-mac.sh`](https://github.com/noetl/ops/blob/main/scripts/local-build/noetl-publish-mac.sh) publishes Mac/arm64 artifacts and can push `ghcr.io/noetl/<repo>:<version>-arm64`.
- **Where the *prod* digest is stored.** Live and as-built references use Google Artifact Registry in the prod project, not GHCR:
  - Server: `us-central1-docker.pkg.dev/shastaratech-noetl-prod/noetl/server-rust@sha256:…`
  - Worker: `us-central1-docker.pkg.dev/shastaratech-noetl-prod/noetl/noetl-worker-rust@sha256:…`
- **Not fully specified in ops.** The local-build README documents `--push` to `ghcr.io/noetl`. It does not document the step that places the amd64 image used in prod into `us-central1-docker.pkg.dev/shastaratech-noetl-prod`. Historical ledger rows describe Cloud Build and a GitHub Actions `release.yml` (see worker `v6.0.1` / `v6.0.1-rebuild`). How today's prod AR digest is produced after the 27 Nov 2026 policy change was not verified from these files.
- **Deploy.** Image-only `kubectl set image`, by digest. The container name on the serving server StatefulSet is `noetl-server`; on the worker Deployments it is `noetl-worker`. Most as-built worker manifests omit `image:` entirely (“DECLARED BY THE DEPLOY, NOT HERE — noetl/ai-meta#323”), so a re-apply cannot silently roll the image backward.
- **Ledger row.** Written after the digest is observed on the cluster, often in a follow-up docs PR such as #404. Config-only changes (for example the 1:20:29 PM PT `MIRROR_ASYNC=false` stopgap) do not get their own row.

## How a rollback uses the ledger

The ledger is the authority for *which digest to restore*. The as-built server manifest says the same: treat its `image:` pin as documentation, not as the deploy mechanism, because pins inside manifests are a drift source ([noetl/ai-meta#323](https://github.com/noetl/ai-meta/issues/323)).

[`ledger/README.md`](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/ledger/README.md) gives one command, for the serving server StatefulSet, and one default rule:

> The **rollback target is the row above the one currently running.**

```bash
kubectl -n noetl set image sts/noetl-server-rust-embedded \
  noetl-server=us-central1-docker.pkg.dev/shastaratech-noetl-prod/noetl/server-rust@<digest>
```

In the TSV `note`s, many rows also name an explicit `ROLLBACK TARGET` (version plus digest, sometimes truncated). That named target is not always “the row above.” Worker `6.19.2` is the clear case: the row above is `6.19.0` (user pool), but the note says to roll the two system pools back to **6.11.9** `sha256:f866f6140476c1ab9e17be888a9bbae8bb792ea0cbaa6666c4b89be1560a3081`.

Some notes prefer an env flip over an image rollback (for example the chain-store gates on v3.118.0, or `kubectl set env … NAME-` to turn a flag off — never `NAME=`). The v3.164.0 note records a CrashLoop after `NOETL_EVENT_PUBLISH_BATCH=''`. Older rows also mention `kubectl rollout undo sts/noetl-server-rust-embedded`.

The ledger README does not give a worker `set image` command. A worker rollback would use the same digest style against the Deployments named in the note, with repository `…/noetl/noetl-worker-rust` and container `noetl-worker`, but that exact command is not written in the ledger docs.

```mermaid
flowchart TD
  A["Decide to roll back"] --> B["Open the component TSV"]
  B --> C{"Does the running row's note<br/>name a ROLLBACK TARGET?"}
  C -->|yes| D["Use that version and full digest"]
  C -->|no| E["Default in ledger README:<br/>the row above the one currently running"]
  D --> F["kubectl set image by @sha256 digest"]
  E --> F
  F --> G["Wait until Ready"]
  G --> H["Verify health / smoke"]
  H --> I["The existing row remains;<br/>a failed roll may be annotated in its note"]
```

Worked example from #404, if v3.165.5 had to come off `sts/noetl-server-rust-embedded`:

```bash
kubectl -n noetl set image sts/noetl-server-rust-embedded \
  noetl-server=us-central1-docker.pkg.dev/shastaratech-noetl-prod/noetl/server-rust@sha256:3d5e6959967453f60f38071630f2c4dc2b8ac6577bb662589cca08f55e89cd58
```

That is v3.165.2, the digest named in the v3.165.5 `ROLLBACK TARGET` and recorded as a full hash in the back-filled row above it.

`RELEASE-LEDGER.md` also describes disaster-recovery use: if the cluster is gone, the last row (or a named older row) supplies the digest. It still contains a **retired** example that applies `server-rust-deployment-prod.yaml` and sets the image on `deploy/noetl-server-rust`. A later warning in the same file says those commands restore a 0-replica Deployment and no longer describe DR for the serving control plane; DR for what actually serves is `sts/noetl-server-rust-embedded`.

## Runbooks, alerts, and the runbook-targets CI check

The ledger does not drive alerts. The link is indirect: alerts point at runbooks, runbooks must target the workload that actually serves, and the ledger is what you use if a runbook or incident requires an *image* rollback rather than an env flip.

```mermaid
flowchart LR
  subgraph sources [Alert definitions that the CI check reads]
    GMP["ci/manifests/noetl/gmp/rules-*.yaml"]
    VM["ci/manifests/noetl/vmrule-*.yaml"]
    CM["ci/monitoring/alertpolicies.json"]
  end
  subgraph runbooks [Runbooks discovered by the check]
    RA["runbooks/noetl-ehdb-mirror-async.md"]
    RB["runbooks/noetl-cqrs-publish-only-flip.md"]
    RC["runbooks/noetl-state-builder-wedge.md"]
  end
  GMP --> RA
  GMP --> RB
  GMP --> RC
  VM --> RA
  VM --> RB
  VM --> RC
  CM --> RA
  CI["ci/checks/validate.py<br/>check_runbook_targets"] --> sources
  CI --> runbooks
  CI --> STS["ci/manifests/noetl/<br/>server-rust-embedded-sts-prod.yaml"]
  runbooks --> STS
  Ledger["ledger/*.tsv"] --> Image["kubectl set image @digest"]
```

### What the CI check validates

Ops CI is [`.github/workflows/validate.yml`](https://github.com/noetl/ops/blob/main/.github/workflows/validate.yml) only (`python3 ci/checks/validate.py`, plus `ci/monitoring/check-alertpolicies.sh`). It does not cut a release and does not inspect the ledger TSVs.

[`check_runbook_targets()`](https://github.com/noetl/ops/blob/main/ci/checks/validate.py) (added for [noetl/ehdb#444](https://github.com/noetl/ehdb/issues/444)) does the following:

1. Reads the serving workload **name** from the as-built manifest [`ci/manifests/noetl/server-rust-embedded-sts-prod.yaml`](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/server-rust-embedded-sts-prod.yaml) (the StatefulSet’s `metadata.name`, not a hardcoded string).
2. Discovers runbooks by regex `runbooks/[a-z0-9-]+\.md` in tracked `gmp/rules-*.yaml`, `vmrule-*.yaml`, and `alertpolicies.json`.
3. In each linked runbook, finds `kubectl` lines that mention `deployment|deploy|statefulset|sts` plus a `noetl-server…` name.
4. Fails if the kind is not `statefulset` or `sts`, or if the name is not the serving StatefulSet. Missing linked files also fail.
5. Fails if the number of such `kubectl` references is below a population floor (so a broken glob cannot report a clean “0 failures”).

The docstring records why: `noetl-ehdb-mirror-async.md`’s revert used to say `deployment/noetl-server`. Prod serves from `statefulset/noetl-server-rust-embedded`; the old Deployments are 0/0, so the documented revert was a silent no-op during the 28 Nov 2026 alert flood.

### How #404 widened it

Before #404 the glob was only `gmp/rules-ehdb-*.yaml` plus `alertpolicies.json`, and the floor was 3. Other alert-linked runbooks still named `deploy/noetl-server-rust` and were “tracked separately rather than silently widened into this gate.”

#404 changed the globs to all `gmp/rules-*.yaml` and `vmrule-*.yaml` (plus `alertpolicies.json`), raised the floor from **3 to 10**, and retargeted:

- [`runbooks/noetl-cqrs-publish-only-flip.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-cqrs-publish-only-flip.md)
- [`runbooks/noetl-state-builder-wedge.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-state-builder-wedge.md)

Live flip, revert, and log commands in those runbooks now say `statefulset/noetl-server-rust-embedded`. The 20 Jun 2026 CQRS flip/revert is kept as a historical record, with the old `deploy/noetl-server-rust` commands taken out of copy-pasteable `kubectl` fences so they are not treated as today’s procedure (and so they no longer match the check’s `kubectl…` pattern). The PR body reports a local result of “examined 13, failures 0.”

The runbooks the widened check can discover today, from the committed alert files, are:

| Runbook | Linked from |
| --- | --- |
| [`runbooks/noetl-ehdb-mirror-async.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-ehdb-mirror-async.md) | `gmp/rules-ehdb-mirror-lag.yaml`, `vmrule-ehdb-mirror-lag.yaml`, and six policies in `alertpolicies.json` |
| [`runbooks/noetl-cqrs-publish-only-flip.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-cqrs-publish-only-flip.md) | `gmp/rules-materializer-lag.yaml`, `vmrule-materializer-lag.yaml` |
| [`runbooks/noetl-state-builder-wedge.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-state-builder-wedge.md) | `gmp/rules-state-builder-wedge.yaml`, `vmrule-state-builder-wedge.yaml` |

[ops#403](https://github.com/noetl/ops/pull/403) is the earlier change that pointed the EHDB mirror revert at the serving StatefulSet and recorded the #444 stopgap on the as-built STS.

### Alerts versus paging

[`ci/monitoring/README.md`](https://github.com/noetl/ops/blob/main/ci/monitoring/README.md) and the header of [`alertpolicies.json`](https://github.com/noetl/ops/blob/main/ci/monitoring/alertpolicies.json) describe two paths: Cloud Monitoring policies that attach to `notificationChannels` (channel `8780236184765331124`, email `shastaratech@gmail.com`, project `shastaratech-noetl-prod`), and GMP `Rules` objects that fire into an Alertmanager with no configured secret, so they do not page. The header says anything that must page belongs in `alertpolicies.json` until that receiver is configured.

The live Cloud Monitoring project was not inspected for this write-up. CI, as `validate.yml` notes, has no prod credentials and checks the file, not the cloud.

## Gaps and inconsistencies

These are observations only; nothing here is a proposed fix.

1. **`RELEASE-LEDGER.md` is stale in two places.** It still says a committed manifest for `sts/noetl-server-rust-embedded` “does not exist yet” (open half of [noetl/ai-meta#359](https://github.com/noetl/ai-meta/issues/359)). The file [`server-rust-embedded-sts-prod.yaml`](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/server-rust-embedded-sts-prod.yaml) exists and is what the CI check reads. The same document’s four-column TSV example omits the `note` column that the real files use. Its last commit on `main` is dated 29 Sep 2026, before the as-built STS was added.

2. **The as-built STS image pin lags the ledger.** After the v3.165.5 roll, the manifest still pins `…/server-rust@sha256:3d5e6959…` (v3.165.2). The file itself says that pin is a point-in-time record and that the ledger is the authority. #404 updated the ledger and the runbooks, not this pin. That is consistent with “manifests declare shape,” but it means `kubectl apply -f` of the as-built file would not deploy the ledger’s current server digest.

3. **“Row above” versus named `ROLLBACK TARGET`.** The ledger README’s default rule is not always the right rollback, especially when one TSV is shared across worker pools that run different versions. The reliable field is the `note`.

4. **`released_at` is not the roll time.** On the v3.165.5 row the release is 4:35 PM PT and the roll is 4:46:24 PM PT. Back-filled rows may have a release timestamp and no original roll time at all.

5. **Ledger holes are admitted in-file.** `server-rust.tsv` still notes missing v3.111.x, v3.113.x–v3.116.x, and a stretch of releases after v3.118.0 that were not back-filled because times could not be verified. Worker `6.12.0` appears as a rollback target in the `6.17.0` note but has no row of its own in the TSV. Version prefixes are inconsistent (`v6.1.0` vs `6.19.2`).

6. **The CI check does not cover everything that can still name the wrong server.** It only inspects `kubectl` lines in runbooks discovered by the `runbooks/….md` regex. It does not read the `documentation` text in `alertpolicies.json`, which still includes `kubectl -n noetl set env deploy/noetl-server-rust NOETL_EHDB_EVENTLOG_MIRROR_ASYNC=false` (and an `exec deploy/noetl-server-rust` example). It does not check worker workload names. [`rules-oq5-result-store-retirement.yaml`](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/gmp/rules-oq5-result-store-retirement.yaml) points `runbook_url` at [noetl/ai-meta#104](https://github.com/noetl/ai-meta/issues/104), which the regex never sees. [`runbooks/noetl-ehdb-durability-window.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-ehdb-durability-window.md), [`runbooks/noetl-projection-tier-shadow.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-projection-tier-shadow.md), and [`runbooks/noetl-server-rust-cutover.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-server-rust-cutover.md) are not discovered by this check. There is no CI check that the ledger TSV is well-formed or append-only.

7. **Paging claims disagree across docs.** `alertpolicies.json` / the monitoring README say Cloud Monitoring policies attach to a verified email channel and page; [`noetl-ehdb-mirror-async.md`](https://github.com/noetl/ops/blob/main/runbooks/noetl-ehdb-mirror-async.md) still says “These alerts currently page nobody” and that prod has zero `notificationChannels` ([noetl/ai-meta#238](https://github.com/noetl/ai-meta/issues/238)). Which of those is true in the live project was not verified here.

8. **Recording is still manual.** A missed follow-up PR means prod can move and the ledger does not. That is the situation `RELEASE-LEDGER.md` flagged when it said the recording step is not wired.

## Sources

- [ci/manifests/noetl/RELEASE-LEDGER.md](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/RELEASE-LEDGER.md)
- [ci/manifests/noetl/ledger/README.md](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/ledger/README.md)
- [ci/manifests/noetl/ledger/server-rust.tsv](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/ledger/server-rust.tsv)
- [ci/manifests/noetl/ledger/noetl-worker-rust.tsv](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/ledger/noetl-worker-rust.tsv)
- [ops#404](https://github.com/noetl/ops/pull/404) (and its predecessor [ops#403](https://github.com/noetl/ops/pull/403))
- [ci/checks/validate.py](https://github.com/noetl/ops/blob/main/ci/checks/validate.py)
- [.github/workflows/validate.yml](https://github.com/noetl/ops/blob/main/.github/workflows/validate.yml)
- [ci/manifests/noetl/server-rust-embedded-sts-prod.yaml](https://github.com/noetl/ops/blob/main/ci/manifests/noetl/server-rust-embedded-sts-prod.yaml)
- [AGENTS.md](https://github.com/noetl/ops/blob/main/AGENTS.md) and [scripts/local-build/README.md](https://github.com/noetl/ops/blob/main/scripts/local-build/README.md)
