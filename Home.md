# neewer-cli Wiki

`neewer-cli` is a standalone Neewer BLE command-line utility focused on fast and reliable command delivery.

## Start Here

- Configuration reference: [Configuration](Configuration)
- Developer internals: [Developer Guide](Developer-Guide)
- Source repository: https://github.com/SergeDubovsky/neewer-cli

## Installation

Install from PyPI (recommended):

```bash
python -m pip install --user pipx
python -m pipx ensurepath
pipx install neewer-cli
```

Alternative:

```bash
python -m pip install --user neewer-cli
```

## Typical User Flow

1. Run the Text UI config editor (recommended onboarding):

```bash
neewer-config-tui
```

2. Use the keyboard to select presets/lights and edit per-light CCT overrides quickly.
3. Optionally use the interactive wizard for scan-driven setup:

```bash
neewer-config
```

4. The wizard scans lights, helps assign names, builds groups, and creates presets.
5. Use presets:

```bash
neewer-cli --preset all_on
neewer-cli --preset all_off
```

6. Use direct command overrides when needed:

```bash
neewer-cli --light group:studio --mode CCT --temp 5600 --bri 30
```

7. Use persistent low-latency mode when running many commands:

```bash
neewer-cli --serve --light group:studio --skip-discovery --debug
```

Interactive commands in serve mode:

- `on`
- `off`
- `cct <temp> <bri> [gm]`
- `hsi <hue> <sat> <bri>`
- `scene <effect> <bri>`
- `preset <name>`
- `help`
- `exit`
