# ai-models-fourcastnet

`ai-models-fourcastnet` is an `ai-models` plugin that adds the `fourcastnet` model.

It now supports the shared `ai-models` sensitivity workflow (YAML targets, NetCDF output, JSON summary, and optional plots).

## Install

Install core + plugin:

```bash
pip install ai-models ai-models-fourcastnet
```

For local development from sibling repos:

```bash
pip install -e ./ai-models -e ./ai-models-fourcastnet
```

Verify model is available:

```bash
ai-models --models
```

You should see `fourcastnet`.

## Fastest Way to Run

```bash
ai-models --yaml ./examples/sensitivity-config.example.yaml
```

## Minimal YAML (Forecast + Sensitivity)

```yaml
model: fourcastnet
model_version: "0"
assets_sub_directory: false

run:
  input: cds
  output: none
  date: 20230110
  time: 0000
  lead_time: 24
  only_gpu: true

runtime:
  assets_dir: ./assets/fourcastnet0.0

output:
  path: ./sensitivity-results.nc
  summary_path: ./sensitivity-results.json

plotting:
  enabled: true
  prefix: ./sensitivity-results
  top_k: 6

targets:
  - name: west-coast-r850
    param: r
    level: 850
    area: [50, 230, 30, 245]
    metric: mean-square
```

Full example file: `examples/sensitivity-config.example.yaml`.

## Notes for FourCastNet

- `model_version` can be `0`, `1`, `release`, or `latest`.
- Prefer setting `assets_sub_directory: false` and a version-specific `runtime.assets_dir` path.
- Sensitivity objectives operate on backbone forecast channels (not accumulated precipitation output).

## Outputs

A sensitivity run writes:

- NetCDF file (`output.path`) with target/channel/lat/lon sensitivity arrays
- JSON summary (`output.summary_path`) with top channels and peak locations
- PNG plots (if enabled), including optional signed-gradient maps

## Development

Run plugin tests:

```bash
pytest ai-models-fourcastnet/tests -q
```

## License

Apache License 2.0 for plugin code. See `LICENSE`.

The upstream FourCastNet model code is BSD 3-Clause. See `LICENSE_fourcastnet`.
