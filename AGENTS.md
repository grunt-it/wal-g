# AGENTS.md: grunt-it/wal-g

Sources: README.md (fork section), Makefile, `.github/workflows/*`, and the hub pages `wal-g`, `coolify-backup-retention`, `coolify-pitr-restore`, `coolify-release`. Code outranks the hub. There is no CLAUDE.md here.

## What this is
Fork of upstream WAL-G (Postgres backup and WAL archiving). Forked at upstream `v3.0.8`; HEAD is `v3.0.8-age.4` plus fixes. Upstream tags `v3.0.9` and `v3.0.10` exist in the clone but are not merged (checked 2026-11-30). The one grunt addition is a native `age` crypter in `internal/crypto/age/` (multi-recipient). It is the encryption layer for grunt's backup/PITR system: the Coolify fork (grunt-it/coolify) installs the binary on database hosts, ships WAL and base backups age-encrypted to R2, and restores with it. Everything else in the tree is upstream WAL-G; keep upstream code untouched unless the task needs it, so upstream merges stay easy.

## Domain rules and boundaries
- Never print or paste age identities (`AGE-SECRET-KEY-1...`). No keys live in this repo; tests generate ephemeral keys (`age.GenerateX25519Identity()`). Do not add key fixtures.
- Hosts hold only the public recipient (`WALG_AGE_RECIPIENT_FILE` / `WALG_AGE_RECIPIENT`, upload). The private identity (`WALG_AGE_IDENTITY_FILE` / `WALG_AGE_IDENTITY`, restore) stays in a human vault or the Coolify instance's drill setting, never on a backup-producing host. Do not weaken this split, and do not make upload paths need an identity.
- Encryption must fail closed: no recipients configured is an error, never plaintext output. Keep it that way.
- Do not rotate keys, change recipients, or touch live buckets, lifecycle, object lock or retention from here. Retention tiers and fan-out live in the Coolify fork and the Workers (`coolify-backup-fanout`, `coolify-backup-verify`), and are Nik's call.
- Do not run against live servers or buckets. Use local/ephemeral tests only. Reading secrets is a human task; if you need one, ask Nik.
- Repos: `grunt-it/coolify` (fork, consumer and orchestrator of backups/restores/drills), `coolster` (separate tool, see hub `coolster`), `coolify-backup-fanout` (Workers replicating R2 to immutable tiers), `coolify-backup-verify` (inventory and integrity). This repo only produces the `wal-g` binary. Wire-format changes here (age crypter behaviour, env var names) break the Coolify fork's archive and restore scripts, so flag them in the PR.

## Local checks
Go 1.25 with `GOEXPERIMENT=jsonv2` (workflows); needs `liblzo2-dev`, `brotli`, `libsodium-dev`, `cmake`, and submodules (brotli).
- Install deps: `make deps` (submodules, `go mod vendor`, links brotli/libsodium; `USE_BROTLI=1 USE_LIBSODIUM=1 USE_LZO=1` as CI sets them).
- Format: `make fmt`.
- Vet and unit tests (what CI runs): `USE_BROTLI=1 USE_LIBSODIUM=1 USE_LZO=1 TEST_MODIFIER=-race make all_unittests`.
- Lint: CI uses golangci-lint v2.4; locally `make docker_lint` (Makefile warns self-built golangci-lint is unreliable).
- Build the only binary we ship: `make pg_build` (output `main/pg/wal-g`).
- Narrow check for an age change: `GOEXPERIMENT=jsonv2 go test ./internal/crypto/age/...` (use `-mod vendor` after `make go_deps` if vendoring is set up).
- `make pg_test` and other `*_integration_test` targets need docker compose; not part of CI here.

## Deploy rules
- Nothing is deployed from this repo. `release.yml` runs on pushed tags `v*`: it creates a GitHub release and builds Postgres-only assets (Ubuntu 20.04/22.04/24.04 amd64+arm64, plus a static `CGO_ENABLED=0` build with `.sha256` files). Hosts and the Coolify fork consume those assets.
- Bots do not push tags, cut releases, or install the binary on hosts. Hand over: the merged commit, the proposed tag, and the checksum/asset names to verify. Nik tags and releases.
- Deploying the Coolify fork stays on Nik's Mac (see hub `coolify-release`).

## Working rules
- The default branch is `master`.
- Write a test that fails first, then the fix. Add tests only for behaviour that could regress.
- Before reporting ready, wait for `Unit tests` and `golangci-lint` on the PR to go green; fix failures yourself.
- Anything on crypto, key handling or backup format counts as infrastructure/client data for the verifier rule.
