# Developer Guide

This guide is for maintainers and contributors working on `neewer-cli` internals.

## Project Intent

`neewer-cli` is a CLI-only Bluetooth LE control utility for Neewer lights, optimized for:

- fast command execution in fixed lighting setups
- deterministic behavior under flaky BLE conditions
- scriptability (no GUI runtime concerns)

Primary source repository: https://github.com/SergeDubovsky/neewer-cli

## Repository Layout

- `neewer_cli.py`: main runtime (single-file core)
- `neewer_config_cli.py`: interactive configuration wizard (`neewer-config`)
- `neewer_config_tui.py`: Textual TUI config editor (`neewer-config-tui`)
- `tests/test_neewer_cli.py`: unit tests and behavior regressions
- `tests/test_neewer_config_cli.py`: wizard and config-editor regression tests
- `tests/test_neewer_config_tui.py`: TUI helper and validation tests
- `.github/workflows/ci.yml`: lint/type/test/build checks on push/PR
- `.github/workflows/release.yml`: tag-driven release pipeline
- `pyproject.toml`: package metadata, dependencies, tool config

## Local Development Setup

```bash
git clone https://github.com/SergeDubovsky/neewer-cli.git
cd neewer-cli
python -m pip install -U pip
python -m pip install -e ".[dev]"
```

Run the full local quality gate before PRs:

```bash
python -m ruff check .
python -m mypy neewer_cli.py tests/test_neewer_cli.py
python -m pytest -q --cov=neewer_cli --cov-report=term-missing --cov-fail-under=60
python -m build
python -m twine check dist/*
```

## Runtime Flow

High-level execution path:

1. `main()` parses CLI args and validates incompatibilities.
2. `async_main()` loads config and applies merge precedence.
3. Target light addresses are resolved (`--light`, groups, presets, per-light presets).
4. Discovery path is chosen:
   - scan path via `discover_with_retries(...)`, or
   - static path via `--skip-discovery` with config-defined MACs.
5. Optional handle resolution in skip-discovery path:
   - `resolve_static_ble_devices(...)` performs a short filtered scan (`resolve_timeout`) and attaches `BLEDevice` handles when available.
5. Connect to each target with retries.
6. Build command(s), send via adaptive retry (`send_command_adaptive`) for up to `passes` attempts.
7. Disconnect cleanly and compute final status code.
8. In `--serve` mode, connections stay open and commands are accepted from stdin until `exit`.

## Configuration Semantics

Default config path is `~/.neewer` (Windows: `%USERPROFILE%\.neewer`).

Supported root keys:

- `defaults`
- `lights`
- `groups`
- `presets`

Precedence order:

1. parser defaults
2. config `defaults`
3. selected `preset`
4. explicit CLI flags

Notes:

- Config normalization is strict and fail-fast.
- Invalid MAC/group/preset shapes raise `ConfigError` with user-facing messages.
- Direct MAC selectors are validated before connect attempts.

## Key Data Structures

### `LightInfo`

Represents one target light (discovered or static), including:

- identity: `name`, `realname`, `address`, `rssi`
- protocol traits: `cct_only`, `infinity_mode`, `hw_mac`
- runtime state: `ble_device`, `client`

### `AppConfig`

Runtime behavior options (timeouts, retries, passes, debug, etc.) after CLI/config merge.

## Discovery and Target Resolution

- `parse_addresses(...)` resolves selector forms:
  - comma-separated MACs
  - `group:<name>`
  - `ALL` / `*`
- `discover_with_retries(...)` scans with retry loop and target filtering.
- List mode can aggregate discoveries across attempts (`collect_all=True`) for more complete inventories.
- `--skip-discovery` bypasses scanning and creates static light entries from config, minimizing latency.

## Command Build Pipeline

`build_base_command(...)` translates CLI/preset intent into protocol base bytes.

Supported intent paths:

- power: `--on`, `--off`
- CCT: `--mode CCT --temp --bri [--gm]`
- HSI: `--mode HSI --hue --sat --bri`
- Scene: `--mode ANM|SCENE --scene --bri`

Per-light overrides:

- `build_per_light_command_map(...)` supports mixed commands in one invocation via `presets.<name>.per_light`.

Temperature parsing behavior:

- protocol-scale input (e.g. `56`) is accepted directly
- Kelvin-style input (e.g. `5600`) is converted to protocol-scale
- conversion applies only for values `>= 1000`

Wizard temperature behavior:

- `neewer-config` displays defaults in Kelvin (`5600`)
- user input accepts both Kelvin (`5600`) and shorthand (`56`)
- wizard writes Kelvin values into preset fields for readability

TUI temperature behavior:

- `neewer-config-tui` accepts both `5600` and shorthand `56`
- TUI normalizes shorthand to Kelvin before writing overrides

## Protocol and Payload Internals

Core command bytes are built by `calculate_bytestring(...)`, then transformed per light by `build_payload_sequence(...)`.

### Classic vs Infinity handling

- Classic models use direct command payloads with checksum.
- Infinity mode (`infinity_mode == 1`) embeds MAC into payload and uses mode-specific wrappers.
- Infinity mode `2` uses a hybrid/newer payload path for some models.

### CCT-only behavior

For `cct_only` lights, CCT command is split into two writes:

1. brightness write (`0x82` path)
2. temperature write (`0x83` path)

HSI/scene commands are rejected for CCT-only models.

### Scene/effect conversion

`convert_fx_index(...)` translates effect index differences across protocol families.

### Checksums

`tag_checksum(...)` appends the required 8-bit packet checksum.

## Validation and Error Model

### Input/config validation

Validation uses `ConfigError` for user-actionable failures:

- malformed config
- invalid selectors/MACs
- incompatible CLI combinations

### Per-light capability validation

`validate_base_command_for_light(...)` checks model-specific CCT bounds when model specs are known.

### Exit codes

- `0`: all requested operations succeeded
- `1`: no target lights found for action
- `2`: configuration/partial failure (missing targets, connect failure, write failure, invalid config)
- `130`: interrupted by user (`Ctrl+C`)

## Reliability and Performance Controls

Key knobs:

- `--scan-timeout`, `--scan-attempts`
- `--resolve-timeout`
- `--connect-timeout`, `--connect-retries`
- `--write-retries`
- `--passes`
- `--parallel`
- `--settle-ms`
- `--skip-discovery`
- `--serve`

Recommended for stable fixed rigs:

- fully define `lights` in config
- use `--skip-discovery`
- keep `parallel=1` unless adapter reliability under concurrency is proven

## Testing Strategy

Tests are unit-focused and hardware-independent.

Coverage areas include:

- selector parsing and group expansion
- config normalization and load failures
- base command and per-light command mapping
- protocol payload generation behavior
- interactive wizard back-navigation and prompt handling
- preset CCT editing and per-light override mutation
- TUI parsing and preset/light candidate resolution helpers
- async main flow exit codes and regression paths

BLE I/O paths are tested via monkeypatched/fake clients, not physical devices in CI.

## CI and Release

### CI (`ci.yml`)

Runs on push/PR:

- `ruff`
- `mypy`
- `pytest` with coverage gate (`>=60%`)
- package build
- `twine check`
- install smoke test (`python -m neewer_cli --version`)

### Release (`release.yml`)

Triggered by tag (`v*`) or manual dispatch with `tag` input:

1. checks out tagged ref
2. runs same quality gate as CI
3. builds wheel + sdist
4. uploads artifacts
5. publishes to TestPyPI via OIDC Trusted Publishing (`testpypi` environment)
6. publishes to PyPI via OIDC Trusted Publishing (`pypi` environment)
7. publishes GitHub Release with assets

Trusted Publishing requirements:

- Add pending publisher in TestPyPI and PyPI for:
  - owner: `SergeDubovsky`
  - repository: `neewer-cli`
  - workflow: `.github/workflows/release.yml`
  - environment: `testpypi` (TestPyPI) / `pypi` (PyPI)
- No PyPI tokens are required in GitHub secrets.
- Use environment protection rules/reviewers on `pypi` for production gate.

## Contributor Change Checklist

When changing protocol behavior or command logic:

1. add/adjust parser or config fields
2. update command generation (`build_base_command`, payload path)
3. enforce validation with clear `ConfigError` / `UnsupportedModeError`
4. add regression tests for success + failure paths
5. run full quality gate locally
6. update wiki pages (Configuration and Developer Guide) for user-visible behavior changes

## Known Technical Debt

- Runtime is intentionally single-file for low friction; modular split may improve long-term maintainability.
- No CI hardware-integration tests (by design); real-device sanity checks remain a maintainer task before major releases.

## Attribution

Protocol/model behavior is derived from and credited to:

- NeewerLite-Python by Zach Glenwright
- https://github.com/taburineagle/NeewerLite-Python
