# Changelog

[Back to the documentation index](docs/README.md)

This file follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and focuses on changes that matter to users and operators. GitHub Releases provide the full diff for each published version.

## [Unreleased]

### Security

- Upgrade the Go toolchain and SHA-pinned Docker builder from `1.26.11` to
  `1.26.12` for GO-2026-7051 (excessive CPU consumption in IDNA processing)
  and GO-2026-7052 (`net/http/httputil` ReverseProxy excessive CPU usage when
  forwarding many trailers). Both were reachable through the Node's HTTP
  client paths; `govulncheck` reports no remaining vulnerabilities.

### Changed

- Update `golang.org/x/net` to 0.65.0, `golang.org/x/sys` to 0.51.0,
  `golang.org/x/term` to 0.49.0, `golang.org/x/text` to 0.45.0, and
  `google.golang.org/grpc` to 1.85.1.
- Update `klauspost/compress` to 1.20.5 and `andybalholm/brotli` to 1.3.0.
- Update `actions/setup-go` to 7.1.0 and `softprops/action-gh-release` to
  3.0.5.

## [3.4.6] - 2026-11-15

Align with official Node `3.4.6` at
`52d0f1c00c23bf99912687cb3b75faffb2d3bffb`. This entry covers both official
`3.4.5` and `3.4.6`; `3.4.6` changes dependency metadata only. The public
25-route `/node` contract is unchanged.

### Changed

- Update the bundled Xray-core runtime from `v26.10.31` to `v26.11.9` for both
  Linux architectures, including the locked archive and binary digests.
- Update project and contract versions, deployment defaults, source evidence,
  third-party notices, and current documentation to `3.4.6`.
- Track plugin schema `0.9.0`. Its compiled schema is structurally identical to
  `0.8.3`; only a `postStart` documentation string changed.
- Bump `andybalholm/brotli` to `1.2.8`, `docker/login-action` to `4.8.0`, and
  `softprops/action-gh-release` to `3.0.4`.

### Security

- Upgrade the Go toolchain and SHA-pinned Docker builder from `1.26.10` to
  `1.26.11` for GO-2026-6859, an HTTP/1 server crash caused by a
  `MaxBytesReader` header race in `net/http`. The flaw is reachable through the
  request-body limit path, which every public `/node` route uses.

### Fixed

- Derive the runtime-lock mutation fixture from the lock file instead of a
  hard-coded digest, so a runtime asset upgrade can no longer turn the
  uppercase-digest rejection test into a silent no-op.

### Known differences

- Official `3.4.5` stops injecting the `REMNAWAVE_API_INBOUND` routing rule when
  `routing.script` is present. Lite keeps the rule and logs a warning, because
  without it rw-core's gRPC API becomes unreachable and every Handler and Stats
  operation fails while the Node still reports a healthy start.
- `NFTABLES_TABLE_NAME` and `SUPPRESS_DUPLICATE_INSTANCE_WARNING` are not
  implemented. Lite keeps the fixed `remnanode`/`remnanode6` tables and the
  single-instance model; both defaults match official behavior.

## [3.4.4] - 2026-11-03

Align with official Node `3.4.4` at
`c1e40e6d27c68e8a2325419a6c193488d8952984`. The upstream contract and Node
application behavior are unchanged; official npm dependency updates are not
part of this Go implementation.

### Changed

- Update the bundled Xray-core runtime from `v26.7.28` to `v26.10.31` for
  both Linux architectures, including the locked archive and binary digests.
- Update project and contract versions, deployment defaults, source evidence,
  third-party notices, and current documentation to `3.4.4`.

## [3.4.3] - 2026-10-26

Align the source baseline with official Node `3.4.3` at
`2ad154f8f1016c94c1872f337268af878af61b18`. The reviewed upstream diff
only changes the Node.js Docker base from `24.20` to `24.22` and package
version metadata; the 25-route API, plugins, and runtime assets are unchanged.

### Changed

- Update project and contract versions, deployment defaults, pinned official
  source evidence, and current documentation to `3.4.3`.
- Record the official Node.js/Brotli security update (CVE-2026-111497).
  Remnanode Lite uses the independent Go implementation and has no Node.js runtime.

### Security

- Upgrade the Go toolchain and SHA-pinned Docker builder to `1.26.10` for
  GO-2026-6809 (CVE-2026-111943), fixing the reachable `crypto/x509`
  certificate-verification finding in the repository security scan. Bundled
  upstream rw-core and GeoCheck retain their reviewed versions and build toolchains.

## [3.4.2] - 2026-10-19

Align the Node with official `3.4.2` at
`ea7a835485af81ec464ebbf7acaaa7d6dd486a05`, retaining the 25-route API and
the release-selected rw-core and GeoCheck assets.

### Added

- Support plugin schema `0.8.3` post-start webhooks. A newly ready core emits
  `service.core_started` with validated Node metadata; unchanged syncs and
  failed starts emit no event. Delivery shares the bounded plugin queue,
  has a five-second timeout, and is canceled during shutdown.

### Changed

- Reject the retired Shadowsocks `NONE` cipher (`cipherType=9`) before user
  mutations. Other user protocol variants remain unchanged.
- Update Brotli to `1.2.6`, Compress to `1.20.3`, x/net to `0.61.0`, x/sys to
  `0.49.0`, x/term to `0.47.0`, and x/text to `0.43.0`.
- Update the SHA-pinned artifact upload/download Actions to `7.0.2`/`8.0.2`.

### Security

- Upgrade the release toolchain and Docker builder to Go `1.26.9` for the
  October standard-library security fixes. Separately bundled upstream
  rw-core and GeoCheck binaries retain their original build toolchains.

### Fixed

- Preserve cancellation and idle-timeout errors when an asset response ends
  with EOF, preventing a canceled download from replacing a cached asset.

### Upgrade Notes

- Post-start webhooks are disabled by default. Lite bounds the URL at 512
  bytes and metadata at an 8 KiB pre-encoding budget; capacity exhaustion or
  delivery failure never changes a successful core start.

## [3.4.1] - 2026-08-31

This stable release aligns Remnanode Lite with the official Node `3.4.1`
contract. It retires two unused Handler query routes, follows the new optional
SNI policy, and closes previous connections when Panel replaces a user's
credentials.

### Added

- Added `SNI_VERIFICATION`, defaulting to `false` like official Node 3.4.1.
  Enabling it restores the exact derived-SNI certificate gate; TLS 1.3, mTLS,
  JWT validation, and Secret integrity checks remain mandatory in both modes.
- Added `NFTABLES_LOGGING`, defaulting to `true`, for ingress and Torrent
  Blocker kernel-log expressions. Egress filters never log, and busy hosts can
  disable the option explicitly.
- Added `NFTABLES_ACCEPT_REPLY_TRAFFIC`, defaulting to `false`. When enabled,
  conntrack reply-direction traffic is accepted before ingress block sets so
  replies to host-originated connections are not mistaken for new inbound
  traffic.

### Changed

- Removed the retired `POST /node/handler/get-inbound-users` and
  `POST /node/handler/get-inbound-users-count` routes, reducing the official
  public route inventory from 27 to 25.
- When `add-user` supplies `prevVlessUuid`, read the user's IP statistics
  without resetting them, remove the old credentials, attempt one bounded
  connection-drop batch, and then add the replacement credentials. Connection
  cleanup remains best-effort, matching the official response behavior.
- Pinned the behavioral contract to official Node `3.4.1` at commit
  `44912631321664dbd5822e9bf8d96766ccff7c93`, the official contract package
  to `@remnawave/node-contract@3.4.1`, and the external plugin package to
  `@remnawave/node-plugins@0.8.2`.
- Re-audited the plugin archive and confirmed that its schema is byte-for-byte
  identical to 0.7.3; no new Panel plugin document structure is introduced.
- Updated Brotli to `1.2.3` and gRPC-Go to `1.83.2`.

### Security

- gRPC-Go `1.83.2` rejects malformed server requests that omit both
  `:authority` and `Host`.
- Disabling derived-SNI verification does not expose an unauthenticated Node:
  the public listener still requires a valid Panel client certificate and JWT.

### Fixed

- Kept the bounded Xray JSON preflight byte-for-byte aligned with the selected
  Go standard-library encoder when invalid UTF-8 is replaced, including the
  Go 1.27 encoding change, without adding a Go-version branch or another JSON
  implementation.

### Upgrade Notes

- Existing deployments that want the stricter 3.3.2 certificate-selection
  behavior must set `SNI_VERIFICATION=true`; the new official default is
  `false`.
- `NFTABLES_LOGGING=true` can increase kernel/journald traffic on a busy
  blocked address. Set it to `false` if that operational cost is undesirable.
- Leave `NFTABLES_ACCEPT_REPLY_TRAFFIC=false` unless ingress lists interfere
  with replies to connections initiated by the host and conntrack is available.

## [3.3.2] - 2026-08-21

This stable release aligns Remnanode Lite with the official Node `3.3.2`
contract and adds the new GeoCheck route. Existing Panel synchronization and
proxy traffic behavior remain compatible with the `3.2.2` baseline.

### Added

- Added `POST /node/stats/get-geocheck` with the official success and `A018`
  error envelopes. The release bundles the official Remnawave GeoCheck
  `v0.3.0` binary and runs it behind existing mTLS/JWT authentication, a
  single-run gate, a 45-second timeout, and 32 MiB output limits.
- Added the official derived-SNI TLS gate so the Node certificate is presented
  only for the server name derived from the complete Panel Secret.
- Added startup integrity checks for the complete `SECRET_KEY`: certificate
  parsing, CA validity and self-signature, node certificate issuer, matching
  node private key, and a parseable JWT public key.
- Added Torrent Blocker `rulePlacement` support for selecting the injected
  Xray routing-rule position.

### Changed

- Pinned the behavioral contract to official Node `3.3.2` at commit
  `afdfa2d837118efd95c317700e60e9429a169b48`, the official contract package
  to `@remnawave/node-contract@3.2.3`, and the external plugin schema to
  `@remnawave/node-plugins@0.7.3`.
- Added official GeoCheck `v0.3.0` as a release-locked Docker and Native asset,
  with exact archive and executable digests and MIT license provenance.

### Security

- The derived-SNI gate rejects TLS ClientHello messages that do not carry the
  expected server name before exposing the Node certificate. mTLS and JWT
  authentication remain required after that gate.
- GeoCheck `v0.3.0` is redistributed unchanged and was built upstream with Go
  `1.26.5`; this release does not claim that residual toolchain vulnerabilities
  in that fixed binary were removed. Its execution is constrained by the
  authenticated, single-concurrency, timeout, and output-size boundaries above.

### Upgrade Notes

- Upgrade the Panel to a compatible `3.3.x` release before upgrading the Node.
  Older Panels do not send the derived SNI required by the `3.3.2` Node TLS
  gate and therefore cannot connect after the Node is upgraded.

## [3.2.2] - 2026-08-15

This stable release aligns Remnanode Lite with the official Node `3.2.2`
contract. The public `/node` route set remains unchanged from `3.0.0`.

### Added

- Accepted the optional `metadata` and `integrations` fields introduced under
  `/node/xray/start` internals. The stock Node has no enabled Integration
  modules, so these fields do not add a second runtime extension system.
- Added the optional Torrent Blocker report webhook from the official plugin
  schema while preserving local blocking and report collection when delivery
  is unavailable.
- Added Panel-selected custom Core and GeoData preparation with bounded HTTPS
  downloads, a deletable persistent cache, and bundled runtime fallbacks.

### Changed

- Pinned the behavioral contract to official Node `3.2.2` at commit
  `2c532c4e33bf5864e9867a7bdc36245cc1057eb1` and the external plugin schema
  to `@remnawave/node-plugins@0.6.3`.
- Aligned plugin IP, IPv6, CIDR, and webhook URL validation with the updated
  official schema.
- Aligned selected rw-core version reporting with official prerelease SemVer
  coercion while retaining the configured bundled-Core override.
- Updated `github.com/klauspost/compress` to `1.19.2` for Zstandard arm64 and
  concurrency correctness fixes.
- Docker upgrades must use the Compose template from this Release, which adds
  the `remnanode-state` volume required by dynamic assets on the read-only
  container filesystem; preserve the existing `.env` when replacing it.

### Security

- Upgraded the release toolchain and Docker builder from Go `1.26.5` to
  `1.26.6` so published binaries include the August 2026 standard-library
  security fixes.

## [3.0.0] - 2026-08-03

This stable release aligns Remnanode Lite with the official Node `3.0.0`
contract and updates the bundled runtime selected by that release. The public
`/node` route surface remains unchanged from `2.8.0`.

### Added

- Added the official plugin `preStart.cleanupSockets` behavior. When enabled by
  trusted Panel configuration, the Node removes matching stale Unix sockets
  after the previous rw-core process stops and before its replacement starts.
  Regular files, directories, and symbolic links are preserved, and cleanup
  failures remain non-fatal as in the official Node. The Panel first exposes
  this configuration in release `3.1.0`; release `3.0.0` does not send it.

### Changed

- Pinned the behavioral contract to official Node `3.0.0` at commit
  `46fc5d2d736ff60f6c6a9a56e2661acb95d3f559` and the external plugin schema
  to `@remnawave/node-plugins@0.6.0`.
- Aligned UUID, scoped IPv6, and JavaScript safe-integer validation with the
  Zod 4 boundary used by the official Node. Normal Panel-generated values are
  unaffected.
- Updated the bundled rw-core to `v26.7.28` and refreshed the release-selected
  GeoIP and GeoSite data with exact source and payload digests.

### Upgrade Notes

- rw-core `v26.7.28` defaults an omitted REALITY `minClientVer` to `26.3.27`.
  Older Xray-based or third-party clients may therefore be rejected even when
  the configuration starts successfully. Prefer updating clients. Explicitly
  setting `minClientVer` to `0.0.0` restores the previous compatibility
  boundary, but rw-core warns that doing so may increase blocking risk.

## [2.8.0-rnl.4] - 2026-08-03

This preview keeps the verified official Node `2.8.0` contract while making
Native operations easier to inspect and recover through a concise overview and
safer, state-aware command guidance.

### Added

- Added `rnlctl overview` as a concise human-oriented entry point combining
  lifecycle and service state, version and generation details, the configured
  non-secret endpoint, reported problems, and state-specific commands without
  contacting Panel or generating proxy traffic. Automation continues to use
  the unchanged `status --json` schema.

### Changed

- Made the human `rnlctl` workflow more action-oriented: root help highlights
  the main inspection commands, successful install, activate, upgrade,
  rollback, and repair operations print state-aware next steps, and failed
  lifecycle mutations suggest safe local diagnostics. Suggestions are never
  executed automatically, are hidden by quiet mode, and are omitted after
  cancellation.

### Fixed

- Stopped `status` and `doctor` from recommending repair for unreadable
  lifecycle metadata. Repair is now suggested only for a readable pending
  transaction; other recovery-required states direct operators to inspect the
  reported problem.
- Corrected Native diagnostic and resource-profile wording so a parsed Panel
  Secret is described by its actual parsing guarantees, and Rocky Linux 8 with
  cgroup v1 is documented as following the host swap policy.

## [2.8.0-rnl.3] - 2026-07-27

This preview keeps the verified official Node `2.8.0` contract while making
Native host support claims explicit and evidence-bound across current Linux
distribution lines.

### Changed

- Expanded the Native host matrix with evidence-bound candidate status for
  Debian 13, Ubuntu 24.04 and 26.04 LTS, Rocky Linux 10, and Alpine Linux 3.23,
  plus Alpine 3.24 as the next qualification target.
- Reclassified Alpine 3.22 as a legacy qualification candidate because the
  existing evidence does not meet the project's full-system VM rule and its
  required `community/shadow` package is outside Alpine's maintained repository
  scope for that release line.
- Corrected the Alpine boot contract: the normal Alpine init process is PID 1,
  while OpenRC manages services.

## [2.8.0-rnl.2] - 2026-07-26

This preview keeps the verified official Node `2.8.0` contract and gives Native
installation and `rnlctl` clearer interactive feedback, with safer interruption
and lifecycle recovery.

### Added

- Added adaptive progress for Native installation and `rnlctl` lifecycle
  operations. Interactive terminals receive live transfer and phase feedback;
  redirected output receives stable lines, with explicit
  `--progress auto|plain|never` control.

### Changed

- Kept progress on stderr and final results on stdout, disabled progress for
  quiet and JSON output, and applied color and terminal capability checks per
  output stream.
- Process signals now request graceful cancellation first. Required rollback
  and cleanup use a bounded compensation window, Ctrl-C returns `130`, and a
  repeated signal can force termination through the operating-system default.
  Recovery reasserts and verifies the previous service-manager state before it
  clears the transaction journal.

### Fixed

- Pull requests targeting `main` now validate release metadata against the full
  Git tag history before merge, preventing a published project version from
  being reused for different source.

## [2.8.0-rnl.1] - 2026-07-25

This preview keeps the verified official Node `2.8.0` contract and focuses on
Native Linux administration, lifecycle recovery, and qualified Alpine support.

### Added

- Added `rnlctl config show|get|set|unset|check|apply` for validated edits to the
  six administrator-controlled Native settings. `rnlctl secret set --file`
  rotates the Panel Secret without placing it in command arguments or output.
- Added exact-release upgrade preflight with human and JSON plans through
  `rnlctl upgrade --to VERSION --dry-run`. It verifies the complete candidate
  and current host state without changing generations or service state.
- Added Bash, Zsh, and Fish completion, global `--quiet`/`-q` and `--no-color`
  controls, and support for the standard `NO_COLOR` convention.
- Added systemd Node-log filtering with `rnlctl logs node --since DURATION`.
- Added qualified Native support for persistent Alpine Linux 3.22.x `sys`
  installations on `amd64` and `arm64`, with distribution OpenRC as PID 1,
  Linux 5.14 or newer, and the documented unified cgroup v2 controls.

### Changed

- Bare `rnlctl status` now prints a stable human-oriented lifecycle summary
  instead of proxying raw service-manager output. Automation must continue to
  use the unchanged `status --json` contract.
- `rnlctl doctor` now ends with a concise result summary and deterministic next
  steps for known failures. Node and rw-core logs share one documented command
  surface across systemd and OpenRC.
- Configuration and Secret changes validate the full candidate, preserve the
  lifecycle lock, use atomic file replacement, and attempt to restore the prior
  file and active service when `--apply` fails.
- Upgrade validates the staged Node binary before stopping an active service.
  Uninstall removes only the managed systemd hardening drop-in and preserves
  local override files or unusual directory objects.

### Fixed

- Prevented a failed upgrade to a retained generation from overwriting or
  deleting the repair cache still referenced by committed lifecycle state.
- Preserved a committed upgrade generation, its verified repair cache, and the
  recovery journal when rollback cannot durably restore the previous state.
- Rejected invalid UTF-8, whitespace, control characters, and literal `\n` in
  `rnlctl config set` values so CLI validation and daemon dotenv parsing cannot
  disagree or emit terminal control data.
- OpenRC now waits for the Alpine `cgroups` service and no longer treats the
  OpenRC-internal `checkpath` helper as a command in the administrator's
  normal `PATH`.
- Failed host commands now include genuinely bounded diagnostic output, so
  OpenRC and systemd startup errors retain the underlying service failure
  reason without allowing command output to grow memory without limit.
- Lifecycle operations and `logs node` now use the same service-manager
  selection policy when systemd and OpenRC client tools coexist on a recovery
  host without runtime markers.
- Release validation now rejects an existing exact tag that targets another
  source commit while preserving idempotent reruns from the tagged commit.
- Aligned Native configuration, lifecycle recovery, CLI help, release state,
  and their English, Chinese, and Russian documentation with the implemented
  behavior. CI now installs both non-default completion runtimes it tests.

## [2.8.0] - 2026-07-22

This stable release implements the official Node `2.8.0` contract and adds the
self-contained Native Linux distribution. It publishes exact `2.8.0` images
and bundles and advances the stable GHCR and GitHub `latest` channels.

### Added

- Added verified Native bundles for Linux `amd64` and `arm64`. Each bundle
  contains `remnanode-lite`, `rnlctl`, rw-core, GeoIP, GeoSite, ASN data,
  service material, exact source and license notices, a strict file manifest,
  and an SPDX SBOM.
- Added the POSIX `install.sh` bootstrap for an exact online Release, a local
  archive plus SHA-256, or an extracted bundle. Interactive and unattended
  Secret input, custom Node port, and prepare-only installation are supported.
- Added `rnlctl` as the Native lifecycle interface: install, activate, exact
  upgrade, rollback, repair, uninstall, start/stop/restart, structured status
  and doctor output, and service/core log access.
- Added durable Native transaction state, a verified repair cache, and atomic
  `current`/`previous` generation selection. Only the active and one rollback
  generation are retained.
- Added a systemd 239-compatible base unit for Rocky Linux 8/9 and Debian 12.
  A version-gated hardening drop-in is installed on systemd 247 or newer.
  OpenRC is available as an experimental cgroup v2 path.
- Added draft-first Release publication for Native assets, SHA-256 and GitHub
  attestations for every asset, exact image promotion without rebuilding, and
  a reconcile action for a failed post-publication channel update.

### Changed

- Native host paths now consistently use `/etc/remnanode-lite`,
  `/usr/local/lib/remnanode-lite`, `/var/lib/remnanode-lite`, and
  `/var/log/remnanode-lite`; the service name is `remnanode-lite` on systemd
  and OpenRC.
- Replaced the former distribution-specific shell installers and independent
  runtime-asset update paths with one complete release bundle and a Go
  lifecycle engine. Node, rw-core, geo data, ASN data, notices, and service
  definitions now upgrade and roll back as one generation.
- Native install and upgrade accept exact `X.Y.Z` or `X.Y.Z-rnl.N` versions
  only. `latest`, `preview`, `edge`, and `sha-*` are container references and
  are never resolved by Native lifecycle commands.
- Reworked the English deployment, configuration, operations, architecture,
  development, security, and contribution documentation around Docker as the
  default path and Native Linux as a first-class release format.

### Security

- Verify the outer Native archive digest, strict manifest schema, target
  architecture, project and contract versions, every payload path/mode/size/
  digest, and the embedded Node/rnlctl ELF architecture before installation.
- Snapshot caller-provided bundles into a root-only workspace before
  validation, preventing path replacement during installation.
- Keep `rnlctl` as an independent root-owned regular file so repair remains
  available while generation links are damaged or changing.
- Track user and group creation separately. Purge removes only identities the
  installer created and refuses deletion when an identity no longer matches
  the recorded account.

## Pre-release implementation history

This entry covers the first independent release line of
`luxiaba/remnanode-lite`. It implements the official Node 2.8.0 contract. Real
Panel integration is a release acceptance step, but no particular Panel
version defines the project version or compatibility promise.

The release candidate passed GitHub CI, multi-architecture image and
attestation checks, and maintainer verification with a real compatible Panel
connection and representative proxy traffic under the maintained Compose
limits.
Operational test data is intentionally not stored in the source repository.

### Added

- Split CI into focused Go, repository, offline-installer, and Linux
  network-administration jobs under the stable `ci / gate` check. Vulnerability
  scanning runs separately on a schedule, and GitHub-hosted runners use Ubuntu
  24.04.
- Added multi-architecture GHCR publishing with an SBOM, BuildKit provenance,
  and a GitHub build attestation. Every `main` commit publishes a `sha-*`
  candidate and updates `edge` while it remains the branch head;
  the release workflow promotes the accepted digest to the version tag and
  `latest` without rebuilding it. Relevant pull requests validate the
  container build without publishing an image.
- Added scheduled monitoring for official Node Releases. A changed compatibility baseline opens a synchronization Issue but never changes code or publishes an image automatically.
- Added amd64/arm64 multi-stage Docker images and production Compose files with pinned and verified rw-core, geo, and ASN assets. The deployment preserves the official host-network and capability model while applying 448 MiB memory, no additional container swap, 1 CPU, 256 PID, read-only-rootfs, health, and log limits.
- Standardized the Compose service, container, and hostname as
  `remnanode-lite`. Both maintained production templates now interpolate the
  same explicitly allowed runtime settings from `.env`, apply documented
  defaults, and reject an unset or empty `SECRET_KEY` during Compose expansion.
- Removed persistent container log volumes. rw-core logs use bounded tmpfs storage, Docker logs rotate within fixed limits, and recreating the container reclaims all runtime logs.
- Captured 26 routes, Zod request and response behavior, error shapes, and side effects from official Node `2.8.0@596f015` as an executable contract.
- Added a read-only-by-default `contract-probe`, protected by mTLS and JWT, for controlled black-box comparison between official Node and the Go implementation.
- Added a unified Node API boundary covering Zod-equivalent required fields, unions, UUID/IP formats, enums, nullable and default values, and array-length rules.
- Added Linux network-namespace integration gates for nftables and socket destruction, including real dual-stack replacement, block, unblock, recreation, shutdown cleanup, and TCP connection termination.
- Added a streaming ASN build pipeline pinned to an `ipverse/as-ip-blocks` commit and archive digest. Releases include the compact `asn-prefixes.bin` database and `SHA256SUMS`.
- Added a real rw-core resource gate at `448 MiB / 1 CPU / no swap`. The dated 2026-07-15 M6 engineering baseline peaked at `143.9 MiB` with 50,000 users. It remains a historical baseline; repeating the 50,000-user load is deferred rather than a `2.8.0` candidate blocker.
### Security

- Strip the Panel Secret, Secret-file path, Node configuration path, and caller-supplied internal token from the rw-core child environment. Only required resource paths and a controlled internal webhook token are reintroduced; that token is random by default for each start.
- Require JWT headers and claims to contain exactly one complete JSON value. A correctly signed token with a second trailing JSON value is rejected.
- Require TLS 1.3 or newer externally and disable HTTP/2. Invalid JWTs, unknown routes, and unsupported methods destroy the connection in line with the official behavior.
- Run native systemd and OpenRC services as the dedicated `remnanode-lite` user with only `CAP_NET_ADMIN` and `CAP_NET_BIND_SERVICE`. The systemd unit also applies capability bounding, sandboxing, 448 MiB/no-swap/1 CPU, and 256-task limits.
- Verify SHA-256, structure, and version before writing Release archives, rw-core, custom core, or ASN assets. The audited digest for the pinned rw-core version cannot be overridden, and GitHub Actions are pinned to complete commit SHAs.
- Start systemd and OpenRC from an empty environment. Go reads `node.env` and the Secret through the same bounded file descriptor with `O_NOFOLLOW|O_NONBLOCK`; symlinks, FIFOs, devices, oversized files, and files changed during reading fail before startup.
- Reject unsafe ownership, permissions, symlinks, and hard links in managed paths. Log helpers, rw-core, geo files, and ASN data use same-directory staging and atomic replacement; the outer upgrade transaction backs up and verifies service-file changes.
- Share one kernel lock across installation, upgrades, rw-core installation, and
  uninstall. Nested operations reuse the lock, and child processes inherit it
  only while they perform synchronous package, file, or service changes. Alpine
  installations explicitly depend on `util-linux`.

### Fixed

- Validate `NODE_PORT` while loading configuration and reject zero, negative values, and values above 65535, preventing the direct run path from binding an unintended random port.
- Validate formal tags, target architectures, and script allowlists in `release-url` and `install-script-url`, rejecting path-like and unknown inputs.
- Test the actual dispatcher registry for routes. `/node/xray/stop` now accepts only the official GET method and no longer accepts POST.
- Preserve JSON decoding and type errors in stats, handler, plugin, and Xray-start paths. Malformed, trailing, or incomplete input returns 400 before any provider, process, nftables, connection, or state side effect.
- Complete known application errors with the official `timestamp`, `path`, `message`, and `errorCode`; lower-level SDK errors no longer replace the official A001 and A010-A017 messages.
- Align contract edge cases for stripped unknown object fields, the `forceRestart=false` default, empty strings, arrays without a minimum length, five user unions, and numeric nftables timeouts.
- Model Xray start, stop, health, and natural exit with an explicit four-state lifecycle. Stop can cancel an in-progress start; failures and timeouts do not commit configuration or hashes, and every spawned child is reaped.
- Remove the non-official `last-start.json` persistence and boot-time restoration of stale configuration. After a Node restart, Panel health polling resends start configuration; the `/node/xray/healthcheck` endpoint reads cached state only.
- Make Panel stop confirm that rw-core has stopped before resetting plugins. A stop failure preserves the plugin snapshot and nftables rules so a running core never enters an unfiltered window.
- Place rw-core in a dedicated Linux process group so normal stop, timeout kill,
  and leader-exit cleanup cover the whole group. A parent-death signal protects
  the direct child; a forcibly killed Node or supervisor still requires service
  restart or redeployment.
- Make plugin synchronization an `apply -> Xray reconcile -> commit`
  transaction. nftables or Xray failures keep the old state and attempt to
  restore the previous firewall plan. Plugin changes and Xray lifecycle
  operations now share one gate.
- Consolidate nftables initialization, dual-stack batching, ingress/torrent unblock, recreation replay, error propagation, and shutdown table removal. Multiple kernel messages for an absent element are treated as idempotent success.
- Continue accepting valid plugin configuration with official semantics when nftables is unavailable, while keeping torrent effective state disabled. Reset no longer discards uncollected reports, and ASN/shared-list degradation is logged explicitly.
- Route listener failures through the common shutdown path instead of calling `log.Fatalf` from a goroutine. Shutdown stops rw-core before removing project-owned nftables tables.
- Serialize live-user mutations with cancellation support. Each request holds one process lease bound to a specific rw-core across RPCs, connection cleanup, and inbound-hash commit. A cleanup failure prevents adding that user, and partial batch failure remains visible and retryable.
- Normalize and deduplicate addresses before connection destruction, protecting invalid, special, local, and allowlisted addresses. Missing capability, failed address lookup, or any failed `NETLINK_SOCK_DIAG` destruction no longer reports false success.
- Prefer one batch RPC for `get-users-ip-list`. Older cores fall back only on
  `UNIMPLEMENTED`, use at most eight workers, and cache capability detection.
- Add cancellation propagation and bounded deadlines to every internal Handler and Stats unary gRPC call: five seconds by default, three seconds for health, and one shared budget for a legacy batch lookup.
- Bound the Xray webhook to a 64-item queue and one worker. Queue timeout,
  cancellation, and shutdown return 503. Once Plugin shutdown begins, admission
  never reopens, even if a timeout or nft cleanup fails; a failed `Close` can
  still be retried.
- Use one shared 25-second process shutdown budget. Background version detection is cancellable and joined, and nftables cleanup starts only after rw-core is confirmed stopped, avoiding accumulated inner timeouts beyond the service manager's TERM grace.
- Make user-mutation panics observable without changing the client contract. Clients still receive A001; bounded logs record the operation, panic type, value, and stack, while the process lease and mutation gate are always released.
- Serialize public `xray/stop` with start and stop operations, and reset plugins only after the core stops successfully. Failed stop no longer removes filtering early.
- Treat a repeated installation as a rollback-capable upgrade. Failures while
  replacing service files, binaries, support files, `node.env`, or rw-core
  restore the previous files, enablement, and running state. If restoration is
  incomplete, the backup is kept and the operation fails clearly.
- Calculate rw-core staging and backup peaks against the actual filesystems holding the installer, core, geo, and ASN destinations. Insufficient space on any mount fails before assets are replaced.
- Enter daemon mode only with zero CLI arguments; reject unknown commands and extra arguments. Unix socket startup rejects live sockets, symlinks, and non-socket paths, and shutdown removes only the socket instance it owns.
- Stop uninstalling by process name and stop deleting generic Xray paths. Uninstall removes only project-owned processes, sockets, nftables tables, and `/usr/local/{lib,share}/remnanode`.
- Let non-interactive installation without a Secret finish writing files while leaving the service stopped, instead of waiting for a port from a service that was never started.
- Keep every installer and upgrade wrapper's `--dry-run` path free of writes. Reject path-like Release tags before bootstrap or transaction start, and always source service/core support files from the verified target Release.
- Migrate legacy generic Xray, geo, and ASN paths only after the corresponding private assets install successfully. An upgrade that preserves the current core no longer redirects a working configuration to an empty path.

### Maintenance

- Rebuilt the documentation information architecture around project scope, runtime architecture, complete configuration, Docker and native deployment, operations, development, testing, versioning, Release management, contribution, and security. The root README is now a concise project entry point.
- Added an executable documentation gate for headings, fences, local files, anchors, and reachability. Added a pinned wire-regeneration entry point using `protoc 35.1` and `protoc-gen-go v1.36.11`.
- Decoupled project `Version` from official `ContractVersion`: `X.Y.Z-rnl.N` identifies an independent project iteration, while a plain `X.Y.Z` is reserved for a completed official-version alignment.
- Require build attestation before publishing a commit-specific candidate tag.
  A release promotes only the digest behind the tagged `main` commit's
  immutable `sha-*` image and refuses to replace an existing version tag with
  different content.
  The Release Git tag must point to the current `main` head.
- Set candidate OCI version metadata from the project version. The Git tag,
  candidate image, and generated GitHub Release all refer to the same `main`
  commit.
- Moved the Go module, installer URLs, Release addresses, and documentation ownership to this repository.
- Established the compatibility, architecture-remediation, and 512 MiB acceptance roadmap.
- Make contract CI read raw Git objects from the pinned official commit and
  verify all 58 registered blobs, including the lockfile. It checks Nest
  bootstrap and metadata, static imports, decorator ownership, global-prefix
  exclusions, and all 26 routes. Updating the official pin still requires human
  review.
- Bind the release gate to the current `main` candidate, CI,
  multi-architecture image shape, and exact build attestation. Maintainers
  verify the digest-pinned candidate with a real Panel and real traffic before
  tagging without committing runtime data.
- Separate HTTP transport from stats, user-handler, and plugin application services. The business layer no longer depends on `net/http` or decodes request JSON itself.
- Make `main` the single composition root. It explicitly constructs and injects the network monitor, system collector, version, request-body budget, and application services, removing import-time goroutines, process-global mutable body limits, and environment-variable rewrites.
- Pin and calibrate external schema evidence for `@remnawave/node-plugins@0.4.5`, including explicit null, AS numbers, `ext:`, and numeric limits.
- Replace the full Xray Go module with a minimal rw-core protobuf wire client, reducing both architecture binaries by about 30%.
- Complete the dated 2026-07-19 M7 engineering baseline on Ubuntu 24.04/systemd and Alpine 3.22/OpenRC for fresh install, upgrade rollback, start/stop, dedicated user and capabilities, logs, disk, and uninstall isolation. These remain historical engineering results; `native-systemd-install` and `native-openrc-install` are deferred from the `2.8.0` candidate gate.
