<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
advance in `0.0.1` steps in lockstep with the jspassgen suite.

## [0.0.26] - 2026-12-10

The suite's fifth lockstep version, in step with jspassgen 0.0.26.
The library is unchanged: same `RandomGeneratorPort` and
`SecretsRandom`, same behaviour.

### Added

- `docs/adr/index.md`, the index of this SDK's architecture decision
  records, which `GOVERNANCE.md` already named but did not exist. It
  has no record yet, points to the suite-wide records, and is in the
  manual's navigation.
- The README's Security section links the project's [OpenSSF Best
  Practices entry](https://www.bestpractices.dev/projects/17853), which
  reached the passing level on 2026-12-09.

### Fixed

- Dependabot's uv updates resolve again. pymdown-extensions 13 needs
  Python 3.11.5 or later, below the project's `>=3.11` floor, so its
  update to 13.1.2 had no solution. The `docs` dependency group now
  resolves on Python 3.12 and later only (`[tool.uv.dependency-groups]`
  in `pyproject.toml`), so the documentation tools never narrow the
  library's Python support: `requires-python` stays `>=3.11`. The
  development lock moves pymdown-extensions from 12.3 (for Python
  before 3.11.5) and 13.1 to 13.1.2. `make sync` installs every group
  but `docs`, which `make docs` adds, so the Python 3.11 tests still
  install. The published package never depended on the docs tools.

### Changed

- Dependabot waits 7 days after a release before it proposes an update
  (`cooldown` `default-days: 7` on every ecosystem in
  `.github/dependabot.yml`), the minimum release age applied to every
  dependency. Security updates are not delayed.
- `mise.toml` pins Node 24.23.0 instead of the floating `24`. It
  bundles npm 11.21.3, which honours npm's `min-release-age` setting;
  npm 11.9.0, bundled with Node 24.14.0, ignores it. Node only runs
  markdownlint here.
- The README logo loads from cloudcdn.pro
  (`https://cloudcdn.pro/jspassgen/v1/logos/jspassgen.svg`), as every
  image in the suite does, instead of from the core repository on
  raw.githubusercontent.com.

## [0.0.25] - 2026-12-08

The suite's fourth lockstep version, in step with jspassgen 0.0.25.
The library is unchanged: same `RandomGeneratorPort` and
`SecretsRandom`, same behaviour.

### Fixed

- The release notes' checksums list `SHA256SUMS` itself, so every
  asset attached to a release has its SHA-256 in the notes. The 0.0.23
  and 0.0.24 notes omitted it; the 0.0.24 notes were corrected.

### Changed

- Development tools: ruff moves from 0.17.5 to 0.17.6, hypothesis from
  6.170.15 to 6.170.17 and mkdocs-material from 9.8.1 to 9.8.2. The
  library itself is unchanged.
- hypothesis moves on to 6.170.27 (#13), a development-only update;
  no other package in the lock changed.
- CI actions (#15), still pinned by commit SHA: astral-sh/setup-uv
  10.3.3 to 10.4.2, github/codeql-action 4.39.3 to 4.39.5,
  actions/setup-node 7.1.0 to 7.2.0 and ossf/scorecard-action 2.5.0 to
  2.6.0. No action is added.

### Security

- The development lock moves filelock, pulled in by pip-audit through
  cachecontrol, from 4.2.12 to 4.3.2, and `[tool.uv]` sets a 4.3.0
  floor so no affected version resolves again. pip-audit reported 30
  advisories against 4.2.12 (CVE-2026-144334 among them). The published
  package never depended on filelock.

## [0.0.24] - 2026-11-21

The suite's third lockstep version. The library is unchanged: same
`RandomGeneratorPort` and `SecretsRandom`, same behaviour.

### Added

- Releases carry their SLSA build provenance. The release workflow
  attests every release file with `actions/attest-build-provenance`,
  signed through Sigstore and stored as a GitHub attestation, and
  attaches the bundle, listed in the release checksums, as
  `jspassgen-sdk-python-<version>.intoto.jsonl`. Check a download with
  `gh attestation verify <file> --repo sebastienrousseau/jspassgen-sdk-python`.
  This answers the OpenSSF Scorecard Signed-Releases check.

## [0.0.23] - 2026-11-20

The suite's second lockstep version. The library is unchanged: same
`RandomGeneratorPort` and `SecretsRandom`, same behaviour.

### Added

- Fuzzing with Atheris: `fuzz/fuzz_random.py` runs the public API's
  contract (`tests/fuzz_contract.py`: range, length, errors and their
  messages, and the rejection loop) under libFuzzer from a seed corpus,
  through `make fuzz` and a 60-second CI job on Linux. The unit tests
  replay the corpus and Hypothesis input through the same contract on
  every platform. Atheris is a `fuzz` dependency group, installed only
  on Linux x86-64 with CPython 3.12 to 3.14.
- `.github/CODEOWNERS`, naming the maintainer as owner of every file.

### Changed

- The release workflow's post-publish check saves PyPI's JSON and reads
  the file digests with `jq` instead of piping `curl` into `python3`
  (OpenSSF Scorecard, PinnedDependencies). An empty file list now
  retries instead of passing.

## [0.0.22] - 2026-11-18

The repository's first version, released as the first jspassgen suite
release.

### Added

- `RandomGeneratorPort`, the Python form of the core's random port:
  `random_bytes(n)` and `random_int(max)`.
- `SecretsRandom`, the port on the `secrets` module, with `random_int`
  unbiased by rejection sampling; `TypeError` for a non-`int` argument,
  `ValueError` for one below 1.
- Tests for range, uniformity (chi-squared), the absence of modulo bias,
  the rejection loop and every error; a test that the library imports
  nothing that reaches the network and not `random`.
- The repository standard: `make check` gate, CI on Python 3.11 to 3.14,
  CodeQL, DCO, docs lint (markdownlint, codespell, REUSE, links), OpenSSF
  Scorecard, Dependabot, community files and the manual in `docs/`.
- The release workflow (`.github/workflows/release.yml`), run on a
  pushed `v*` tag: it refuses a tag that is not annotated and signed,
  not on the checked-out commit, or whose message or version does not
  match `pyproject.toml`; runs `make check` and `make audit`; builds the
  sdist and wheel with `SHA256SUMS`; publishes to PyPI through trusted
  publishing behind the `pypi` environment; and drafts the GitHub
  release with the files and checksums.
