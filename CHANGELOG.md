# typg Changelog

made by FontLab https://www.fontlab.com/

## v0.0.0 (unreleased)

### Packaging fix: `import typg` works from the PyPI wheel

- The wheel now ships the public `typg` package next to `typg_python` (`[tool.maturin] include` in `py/typg-python/pyproject.toml`). maturin only packaged the directory holding the native module, so `import typg` failed in 5.0.23 and 5.0.24.

- CI builds a wheel, installs it into a clean venv and imports both `typg` and `typg_python`, so this cannot regress silently.

- **Glyph-name search (`--glyph-names` / `-g`)**:

  - `typg find` and `typg cache find` accept glyph names (comma-separated or repeated). A font matches only if it contains *all* of them; matching is exact and case-sensitive.
  - Names come from `post` format 2.0 or the `CFF ` charset (`skrifa::GlyphNames`); synthesized `gidN` fallbacks are excluded.
  - `TypgFontFaceMeta` gains `glyph_names` (serde-defaulted, so old JSON caches still load — re-run `cache add` to populate). `Query::with_glyph_names` / `Query::glyph_names` added.
  - `hpindex`: glyph names are stored per font and filtered (AND); records written by older versions still deserialize, and `cache add --index` re-indexes them (even with unchanged mtime) to fill in glyph names.
  - HTTP `/search` accepts `glyph_names`; Python `find`, `find_paths`, `filter_cached`, `find_indexed` and the `typgpy find` CLI accept `glyph_names=`, and result dicts expose `metadata["glyph_names"]`.
  - Tests: query unit tests (AND, missing, case, empty), index filter + legacy-record compatibility, CLI integration on TrueType (`post`) and CFF (STIX2Math) fixtures, cache find, Python bindings.

- **Release/CI path corrections**: The `typg-python` crate lives at `py/typg-python/`, but `ci.yml` and `release.yml` still referenced a top-level `typg-python/`. Fixed the pytest job (`maturin develop --manifest-path py/typg-python/Cargo.toml`, `pytest py/typg-python/tests`) and the wheel build (build from the workspace root with `--manifest-path py/typg-python/Cargo.toml` so the `typg-core` path dependency resolves inside the manylinux container; upload wheels from the workspace-level `target/wheels`).

- **`.gitignore` hygiene**: Ignore agent/orchestration state (`.omc/`, `.codegraph/`, `.swarm/`, `.cursor/`) and correct the stale maturin target path to `py/typg-python/target/`.

- **Project icon**: Added `docs/assets/icon.png`, a single-line pen illustration used as the repo's concept icon.

- **Multi-wise `--scripts` matching**:

  - `--scripts` now accepts both ISO 15924 (`Latn`, `Deva`) and OpenType (`latn`, `dev2`) tags, case-insensitively.
  - Each input resolves to an OpenType tag *group* (Indic scripts expand to all shaping variants, e.g. `deva` → `deva`/`dev2`/`dev3`) plus a Unicode script.
  - A font matches if it supports *every* requested script via a GSUB/GPOS group tag, **or** its cmap covers *every* requested Unicode script (≥4 codepoints each). The OpenType and Unicode paths are evaluated whole, not mixed per-script.
  - New `typg-core::scriptmap` module (`resolve_scripts`, `ScriptRequirement`); `Query::with_scripts` now takes resolved requirements. Added the `unicode-script` dependency.
  - The `hpindex` index path verifies scripts per-candidate (no longer prefilters on OpenType tags only), so cmap-only matches are no longer dropped.

- **Details Keyword Renaming**:

  - Strictly renamed details keywords: `is_var`/`variable` to `var`, `weight` to `wt`, `width` to `wd`, `family_class` to `panf`, `scripts` to `scr`, `scripts_n` to `scr_n`, `tables` to `tab`, `tables_n` to `tab_n`, `creator_names` to `crea`, and `license_names` to `lic` in custom details formatting.
  - Completely removed support for the old keyword aliases.
  - Updated CLI help messages, unit tests, and integration tests to only expose the canonical keywords.

- **Custom Details & CSV Output**:

  - Added `--details` / `-d` option to `typg find`, `cache find`, and `cache list` accepting preset integers (0, 1, 2, 5, 8, 9) or custom comma-separated property names.
  - Added `--csv` output format to export structured font details to standard CSV format.
  - Refactored `FontIndex::writer::add_font` inside index module to accept a unified `&TypgFontFaceMeta` instead of 14 flat arguments.
  - Extended name table parsing in `typg-core` to extract PostScript, legacy family, typographic family, and subfamily names into distinct meta fields.
  - Added relative path solver and property value extractor to support formatting details dynamically across JSON, NDJSON, columns, CSV, and plain text.
  - Exposed name table metadata fields to Python dictionary output in PyO3 bindings and updated Python metadata inputs.
  - Integrated full unit and integration test coverage for property extraction, presets, relative paths, CSV escaping, and Python bindings.

- Initialized planning docs (PLAN, WORK, TODO updates) and recorded reuse/metrics direction for typg.

- Documented no direct dependency on fontgrep/fontgrepc, added typg-core workspace crate with initial filesystem discovery helper plus tests.

- Implemented query/filter parsing with property tests, added baseline search pipeline with metadata extraction and JSON/NDJSON writers in typg-core.

- Added cached-metadata filter path in typg-core to support future cache indexes without filesystem IO.

- Scaffolded typg-cli with clap-based `find` subcommand and output selection (plain/JSON/NDJSON).

- Extended `typg-cli find` with `--text`, STDIN path intake, and `--system-fonts` discovery, plus helper tests and env override for deterministic system font roots.

- Hardened discovery/output by testing nested directories, symlink following, and NDJSON line formatting; expanded CLI help/columns coverage with colorized output defaults.

- Added columnar + colorized text output to `typg-cli find`, with help snapshots and flag parsing coverage.

- Introduced criterion bench `codepoints` to compare typg-core codepoint parsing against the original fontgrep implementation.

- Added `typg-python` crate with PyO3 bindings for `find`/cached filtering, Fire-based `typgpy` CLI wrapper, maturin `pyproject.toml`, and Rust-side binding tests to seed Python parity work.

- Aligned publish pipeline to git tags via hatch-vcs, renamed the PyPI package to `typg`, and synced Cargo crate versions/dependency constraints for crates.io releases.

- Swapped the Rust CLI binary name to `typg`, fixed build/publish scripts for git-tag semver + tokenized publishing, and added a GitHub Actions release flow that builds cross-platform wheels, publishes crates, and attaches artifacts on `vN.N.N` tags.

- Dropped the fontgrep dev-dependency/criterion bench, fixed TTC suffix rendering in CLI plain output tests, and verified `cargo test --workspace` runs without linked/fontgrep present.

- Expanded README with CLI/Python/Rust usage examples plus migration guidance for fontgrep/fontgrepc users; deepened ARCHITECTURE.md with reuse/limitation notes.

- Refreshed CI to mirror typf/twasitors layout (lint gate, cross-OS Rust tests, Python bindings check).

- Captured live-scan microbench on `typf/test-fonts` (9 faces; 20 runs: mean 30.6 ms, min 6.5 ms, max 226 ms) and documented current limitations.

- Added pytest coverage for typg-python (variable filter + system font env override) using shared test fonts.

- Added rayon-backed `--jobs` search parallelism (Rust + Python bindings), CLI integration tests against typf/test-fonts, and Python/Fire CLIs that accept the jobs knob.

- Added JSON cache support with `typg cache add/list/find/clean`, dedup/clean handling, and integration tests exercising cached search over typf/test-fonts.

- Added `--paths` output for `find` and cache commands plus Python `find_paths`/`paths_only` support to feed typf/fontlift/testypf pipelines without parsing JSON.

- Added optional HTTP server (`typg serve`) exposing `/health` and `/search` (JSON or paths-only) for remote querying.

- Added OS/2 weight/width shorthands across core, CLI/cache, Python bindings, and HTTP server with new unit/integ tests; documented flags and silenced clippy noise on binding entrypoints.

- Added validation polish: Axum tests for `/search` bad requests, CLI regression test keeping `--paths` output ANSI-free even with forced color, and Python coverage for `find_paths`/`paths_only` surfaces.

- Added OS/2 family-class filtering (major or `major.subclass`, with aliases like `sans`/`ornamental`/`script`) across core, CLI/cache, HTTP, and Python bindings; updated README/spec/examples and added unit/property coverage.

- Ignored Python build artifacts/wheels/pycache and removed stray generated binaries from the working tree to keep commits clean.

- Ingest name-table strings (family/typographic/full/PostScript) into metadata, deduplicate/sort tags/codepoints/names for deterministic cache/CLI output, and point integration fixtures at shared test fonts with name-filter regression coverage.

- **Phase 11: High-Performance Embedded Index (hpindex feature)**:

  - Added LMDB-backed index via `heed` crate for O(K) query performance on large font collections.
  - Implemented Roaring Bitmaps for ultra-fast tag intersection queries.
  - Added bincode serialization for font metadata storage.
  - Implemented incremental updates via xxhash path hashing and mtime comparison.
  - CLI: `--index` and `--index-path` flags on `cache add/find/list/clean` commands.
  - Python bindings: `find_indexed()`, `list_indexed()`, `count_indexed()` functions.
  - HTTP server: `/search` endpoint now supports `use_index` and `index_path` fields.
  - Added criterion benchmark comparing live scan vs LMDB index (~5x speedup on test fonts).
  - Build with `cargo build --features hpindex` to enable.

- **CLI polish**:

  - Added global `--quiet` / `-q` flag to suppress informational stderr messages for scripting use.
  - Added `cache info` subcommand to show cache/index statistics (path, type, font count, size in bytes).
  - Added `--count` flag to `cache find` to output only the number of matching fonts (useful for scripting).
  - `cache info` supports `--json` output and `--index` flag for LMDB index stats.
