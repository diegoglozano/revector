# Changelog

All notable changes to revector are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/), and the project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.7.0] - 2027-01-01

### Changed
- Upgrade to `qdrant-client` 1.21 and pin the integration suite to Qdrant `v1.21.0`.

## [0.6.1] - 2026-11-29

### Changed
- Pin integration tests to Qdrant `v1.20.2`.

### Security
- Update the locked `url` dependency to `2.5.9` to address RUSTSEC-2026-0592.

## [0.6.0] - 2026-10-23

### Added
- Qdrant 1.20 schema/config support: text index `scoring: { type: bm25 }`,
  `tokenizer: code`, and `nested` array paths on every payload index type.
- `turbo8` and `turbo16` vector datatypes and TurboQuant `bits: "8"` quantization.
- `id_tracker: { memory: cold | cached | pinned }` on collection creation and
  updates, with declaration-driven drift detection.
- Minimum-server guards for all new 1.20 settings, including rollback plans.
- Live 1.20 coverage for BM25 code search, nested indexes, TurboQuant storage,
  ID tracker retiering and rollback; rejection against a 1.19 server.

### Changed
- Upgrade to `qdrant-client` 1.20 with integration tests pinned
  to Qdrant `v1.20.0`. Existing migration fields keep their previous wire format.
- `diff` now checks explicitly declared vector datatypes.

### Security
- Update locked `rustls-webpki` and `webpki-root-certs` dependencies to address
  RUSTSEC-2026-0382 and RUSTSEC-2026-0383.
- Update the locked `rustls` dependency to 0.23.46 to address
  RUSTSEC-2026-0346, RUSTSEC-2026-0347, RUSTSEC-2026-0348, and RUSTSEC-2026-0349.

## [0.5.0] - 2026-08-12

### Added
- **Qdrant 1.19 support.** The `qdrant-client` dependency moves to 1.19 and the
  integration suite is pinned to server `v1.19.0`. revector 0.4.x does not build
  against the 1.19 client, so this is the upgrade path.
- Memory placement (`memory: cold | cached | pinned`) — Qdrant 1.19's unified
  replacement for the `on_disk` / `always_ram` / `on_disk_payload` booleans.
  Accepted on `VectorSpec`, `HnswConfigSpec`, `SparseVectorSpec`, every
  quantization variant, `update_collection.vectors.*`, payload index `params`,
  and the new collection-level `payload` block. Declaring the legacy booleans
  keeps working and keeps sending exactly what it always sent — nothing is
  rewritten under a committed migration.
- `payload: { memory: … }` on `create_collection` specs and `update_collection`,
  Qdrant 1.19's successor to `on_disk_payload`.
- `turbo4` datatype — TurboQuant 4-bit primary vector storage (Qdrant 1.19).
- `create_payload_index.params` / `delete_payload_index.params` — payload index
  tuning knobs, including Qdrant 1.19's keyword `prefix` matching and `stemmer:
  disabled`, alongside the pre-existing ones (`is_tenant`, `is_principal`,
  `lookup`, `range`, `enable_hnsw`, and the text analysis settings). Params ride
  along into the auto-generated inverse, so a rollback recreates the same index.
  Params that don't apply to the declared `schema:` are rejected when the file is
  parsed, so `revector validate` catches them offline.
- `diff` compares declared memory placement for vectors, HNSW graphs, sparse
  indexes, and the payload store.
- **Minimum-server check.** `up` and `down` now read the live server version and
  refuse a plan the server is too old to apply, naming the offending field and
  revision (`Error::ServerTooOld`). gRPC drops fields a server predates instead
  of rejecting them, so without this a 1.19-only setting applied to a 1.18
  server would evaporate silently *and* be recorded as applied — with the
  checksum guard then blocking a retry. Only fields that actually reach the wire
  count, so specs the executor drops by design (per-vector tuning at
  `create_vector` time, `params` on a payload-index delete) don't raise the
  floor. An unparseable server version warns rather than blocks.
- `revector` still runs against older 1.x servers; the README documents which
  field needs which server version.

### Changed
- `down` resolves the whole rollback plan before executing any of it, so an
  irreversible step (or one the server is too old for) fails the run instead of
  leaving it half rolled back.
- `create_vector` now warns when a spec declares `on_disk` or `memory`, which
  Qdrant's add-vector API cannot accept — previously `on_disk` was dropped
  silently. Apply it with a follow-up `update_collection`, as with
  `hnsw_config` / `quantization_config`.

## [0.4.0] - 2026-07-12

### Added
- TurboQuant quantization (`quantization_config.turboquant`) — Qdrant's fast,
  data-oblivious quantization (1.18+). Configurable `bits` (`1`, `1.5`, `2`,
  `4`) and `always_ram`, usable anywhere a `QuantizationSpec` is accepted
  (`create_collection`, `update_collection`, per-vector).

## [0.3.0] - 2026-06-25

### Added
- Docs: a CI/CD integration guide covering offline `validate` on pull requests,
  `up` on deploy, drift checks via `diff`, and non-interactive usage, with
  GitHub Actions and GitLab CI examples.

### Fixed
- `create_collection` now provisions the `sparse_vectors` declared in a spec.
  They were silently dropped during spec→client conversion, so collections came
  up dense-only (and sparse-only specs sent an empty dense map). `diff` now also
  compares declared sparse vectors against the live collection.

## [0.2.0]

### Added
- `revector validate` — parse all migrations and resolve the revision chain
  offline (no Qdrant connection); a fast CI / pre-commit check.
- `revector stamp <rev|head|base>` — mark the database as being at a revision
  **without running** any operations (Alembic's `stamp`), for adopting an
  existing collection. Supports `--dry-run`.
- Advisory locking — `up`/`down`/`to`/`stamp` take a lock record in the tracking
  collection so concurrent runs don't race; `--force` overrides a stale lock.
- Rollback confirmations — `down` (and a backwards `to`) prompt before running;
  `-y`/`--yes` skips, and a non-interactive shell refuses without it.
- A Qdrant-style Agent Skill (`skills/revector/SKILL.md`) for schema migrations.
- Supply-chain CI: `cargo-deny` (advisories/licenses/bans/sources, run weekly),
  Dependabot, and SLSA build-provenance attestations on release artifacts.

### Notes
- Linear revision chains only; per-vector hnsw/quantization can't be set at
  `create_vector` time (apply via a follow-up `update_collection`).

## [0.1.0]

### Added
- Initial release: declarative, versioned schema & config migrations for Qdrant.
- Operations: create/delete collection, in-place config updates
  (hnsw/quantization/optimizers/per-vector), named dense & sparse vector
  add/drop, payload index create/delete, alias create/delete/switch, and an
  `exec` hook for re-embedding.
- Alembic-style revision chain with checksum tracking inside Qdrant.
- Commands: `init`, `new`, `status`, `up`, `down`, `to`, `diff`.
- Distribution via cargo-dist (binaries + installers), crates.io, and Homebrew.

[Unreleased]: https://github.com/diegoglozano/revector/compare/v0.7.0...HEAD
[0.7.0]: https://github.com/diegoglozano/revector/releases/tag/v0.7.0
[0.6.1]: https://github.com/diegoglozano/revector/releases/tag/v0.6.1
[0.6.0]: https://github.com/diegoglozano/revector/releases/tag/v0.6.0
[0.5.0]: https://github.com/diegoglozano/revector/releases/tag/v0.5.0
[0.4.0]: https://github.com/diegoglozano/revector/releases/tag/v0.4.0
[0.3.0]: https://github.com/diegoglozano/revector/releases/tag/v0.3.0
[0.2.0]: https://github.com/diegoglozano/revector/releases/tag/v0.2.0
[0.1.0]: https://github.com/diegoglozano/revector/releases/tag/v0.1.0
