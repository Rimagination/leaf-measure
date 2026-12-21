<p align="center">
  <img src="docs/assets/cover.jpg" alt="Leaf measurement" width="720">
</p>

<div align="center">

# leaf-measure

[简体中文](./README.md) · **English**

Measure leaf area, perimeter, length, width, circularity and solidity from images with Fiji and FAMeLeS. Results default to pixels. Check the image scale before reporting physical units.

[Quick start](#quick-start) · [Modes](#modes) · [Outputs](#outputs) · [Manual installation](#manual-installation)

</div>

Compare the outlines with the source image to check that individual leaves were segmented correctly, then verify the corresponding rows in `results.csv`.

## Quick Start

Start with a small folder of leaf images. Setup may download Fiji and public assets. Subsequent runs check for updates automatically.

### For Agent Users

If you normally install and use projects by telling Codex or Claude Code to do it for you, this repository should be used that way.

#### Quick Install From GitHub

1. Ask your agent's skill installer to install:
   - repo: `Rimagination/leaf-measure`
   - path: `skills/leaf-measure`
2. Restart Codex or refresh the skill list
3. Then tell the agent:

```text
Use leaf-measure to analyze this folder. If I have not specified Full image or Thumbnails, explain the difference and ask me to choose. Then report area, perimeter, length, width, circularity, and solidity.
```

This path has been validated end-to-end:
- the skill installs into `$CODEX_HOME/skills/leaf-measure`
- first use clones the shared repo into `$CODEX_HOME/vendor/leaf-measure`
- later runs refresh the shared repo cache and sync the installed skill to the latest canonical bundle
- then it bootstraps the runtime and produces `results.csv`

**Check the first run** for merged or missing leaves before analyzing the full batch.

## Modes

- `Full image`
  - keeps the whole source image intact
  - measures all leaves in the scene
  - writes full-image binary and outline outputs
- `Thumbnails`
  - also exports each detected leaf as its own cropped artifact

Example:

- `Full image`: one image contains 5 leaves, and the run produces 5 measured rows plus one binary image and one outline image for the full scene
- `Thumbnails`: the same image still produces 5 measured rows, but also exports 5 individual leaf crops plus per-leaf binary and outline artifacts

### Traits

For each detected leaf object, the workflow reports:

- `Area`
- `Perim.`
- `Length`
- `Width`
- `Circ.`
- `Solidity`

Outputs are in pixels by default. If DPI metadata is present, the run records it and explains conversion, but does not silently switch units.

## Outputs

Each run writes:

- `results.csv`
- `results_fameles_particles_raw.csv` when `leaf-measure` preserves the original Fiji particle-level table
- `manifest.json`
- `run_summary.md`
- `method_summary.md`
- `trait_explanations.md`

Mode-specific folders:

- `full`: `01b_bandpass/`, `01c_contrasted/`, `02_area/`, `03_outline/`
- `thumbnails`: `01a_bandpass/`, `01b_contrasted/`, `02_thumbnails/`, `03_area/`, `04_outline/`

Reporting behavior:

- `Full image`: `results.csv` is the cleaned user-facing table. When a full-image mask looks hole-dominated, `leaf-measure` keeps the original Fiji table in `results_fameles_particles_raw.csv`, then re-measures that mask with corrected polarity for the user-facing `results.csv`.
- if that same repaired mask still appears to have missed large leaf objects, `leaf-measure` reruns the original `Full image` macro on a small number of conservative crop regions for the user-facing measurement pass instead of switching to a separate segmentation algorithm
- `Thumbnails`: `results.csv` is one row per exported leaf artifact. If the original FAMeLeS second-stage measurement detects multiple particles inside an exported thumbnail, the raw particle-level table is preserved separately as `results_fameles_particles_raw.csv`.

Filename handling:

- non-ASCII input names are staged internally to ASCII-safe temporary names before Fiji runs
- output images, labels, and final CSVs are mapped back to the original user filenames before delivery

## Limitations

- outputs remain in pixels by default
- segmentation quality still depends on image quality, background quality, and contrast
- `PyImageJ interactive` is platform-sensitive:
  - macOS requires a GUI-capable session
  - Linux servers or containers typically require `Xvfb`
- `Thumbnails` depends on legacy ImageJ behavior and should be validated before deployment

### Automatic Repair Behavior

`leaf-measure` preserves the published FAMeLeS path by default and only applies repairs when it detects a specific artifact pattern.

- `Full image`: if the binary mask shows an edge-connected background region enclosing the leaves, the run removes that artifact and re-measures the corrected mask
- `Thumbnails`: the run first performs a lightweight preflight on the source image to detect strong dark-edge artifacts; affected scans go straight to the stable repair path, while unaffected images continue to use the original FAMeLeS thumbnails macro path
- this avoids an unnecessary full-image probe on clean thumbnail jobs

After each run, check:

- `run_summary.md` to see whether automatic repair was triggered
- `method_summary.md` to see whether the run stayed on the original path or used the repair path
- binary and outline outputs for a quick visual review

### Execution Notes

The baseline executor is direct Fiji batch invocation via `-batch`.

- `Full image`: supported as a baseline path
- `Thumbnails`: supported, but still worth validating on the target environment
- `PyImageJ interactive`: optional enhancement path, not the default executor
- `PyImageJ headless`: not a supported default path for this project

## Advanced Usage and Validation

### Overview

`leaf-measure` packages the published Fiji-based FAMeLeS workflow into a repo and skill that agents can run on new folders of leaf images.
It is a shared Python engine plus a canonical skill source, not only a standalone skill package.
Repo-local `.agents/` and `.claude/` skills are generated locally by `bootstrap` or `sync-skills` rather than kept as permanent tracked directories on GitHub.
The current release note is [docs/releases/v0.1.0.md](docs/releases/v0.1.0.md).

The target request is:

`Measure leaf area, perimeter, length, width, circularity, and solidity for the images in this folder.`

It keeps the scientific core fixed:

- original FAMeLeS macros remain the method core
- Fiji remains the execution engine
- a shared Python CLI provides a stable interface
- lightweight skills make the workflow callable from Codex and Claude Code

### Quick Start Inside The Repository

If the repository is already open as the workspace, the shortest path is to tell the agent:

```text
Run .\scripts\bootstrap.ps1 to install Python dependencies for the current environment, download Fiji if it is missing, fetch the public Figshare assets if they are missing, and write a machine-readable doctor report.
```

Open the repository as the workspace and say:

```text
Set up this project, detect Fiji, explain Full image vs Thumbnails if I have not chosen a mode, and run leaf measurement on my image folder.
```

Or more specifically:

```text
Use leaf-measure to analyze this folder. If I have not specified Full image or Thumbnails, explain the difference and ask me to choose. Then report area, perimeter, length, width, circularity, and solidity.
```

The repository already gives agents what they need:

- a shared CLI: `python -m engine.cli analyze ...`
- a canonical skill source: `skills/leaf-measure/`
- locally generated repo-local skills:
  - `.agents/skills/leaf-measure/`
  - `.claude/skills/leaf-measure/`
- a runtime template: `config/runtime.example.toml`
- an automatic bootstrap script: `scripts/bootstrap.ps1`
- an upstream-asset staging script: `scripts/stage-assets.ps1`
- a skill sync script: `scripts/sync-skills.ps1`

If you do not want to open the whole repository every time, you can also install the canonical skill into your global skill directory:

```powershell
python -m engine.cli install-skill
```

By default this installs to `$CODEX_HOME/skills/leaf-measure` (or `~/.codex/skills/leaf-measure` when `CODEX_HOME` is unset).
The bundled `scripts/setup_and_analyze.py` helper then clones or updates the shared repo cache under `$CODEX_HOME/vendor/leaf-measure`, refreshes the installed skill from the latest canonical `skills/leaf-measure/`, and runs `doctor` plus `bootstrap` when needed.
If you are working inside the repository itself, `.\scripts\bootstrap.ps1` also syncs the canonical `skills/` directory into local `.agents/` and `.claude/` host directories.

If you want to refresh the installed skill explicitly instead of waiting for the next analysis run to sync it, run:

```powershell
python scripts/setup_and_analyze.py self-update
```

If you are already inside the repository, you can also refresh the global install directly:

```powershell
python -m engine.cli update-skill
```

If you want to install the standalone skill directly from GitHub instead of cloning the repository first, tell your agent's skill installer to install:

- repo: `Rimagination/leaf-measure`
- path: `skills/leaf-measure`

After installation, restart Codex or refresh the skill list so the new `leaf-measure` skill is discoverable.

For agent-native users, the important thing is not leading with `pip install`, but making sure:

- the repository is understandable to the agent
- the skill can be discovered
- runtime resolution is explicit
- outputs are structured

The recommended first step for an agent is:

```text
Run .\scripts\bootstrap.ps1 to install Python dependencies for the current environment, download Fiji if it is missing, fetch the public Figshare assets if they are missing, and write a machine-readable doctor report.
```

If you only want to override one missing component, tell the agent to continue with:

```text
Search this machine for fiji-windows-x64.exe, then run leaf-measure with that Fiji path.
```

The most direct override is:

```powershell
python -m engine.cli analyze --input "<folder>" --output "<run-dir>" --mode full --fiji "D:\path\to\Fiji"
```

If the run only needs the public upstream macros and trial package, tell the agent to do this first:

```text
Run python -m engine.cli fetch-assets, then run leaf-measure with that assets path.
```

Equivalent commands:

```powershell
python -m engine.cli fetch-assets
python -m engine.cli analyze --input "<folder>" --output "<run-dir>" --mode full --assets ".\.leaf-measure-assets"
```

If you have already installed the canonical skill globally, you can also tell the agent to run the bundled helper from the installed skill directory:

```text
Run python scripts/setup_and_analyze.py analyze --input "<folder>" --output "<run-dir>" --mode full from the installed leaf-measure skill directory.
```

### Manual Installation

If you want to install or debug the environment yourself, use this section.

#### 1. Clone the repository

```powershell
git clone https://github.com/Rimagination/leaf-measure.git leaf-measure
cd leaf-measure
```

If you are still working locally and do not have a published repository URL yet, you can also just enter the existing directory:

```powershell
cd D:\path\to\leaf-measure
```

#### 2. Easiest install path

```powershell
.\scripts\bootstrap.ps1
```

It will:

- install `leaf-measure` into the current Python environment
- download Fiji from the official distribution if it is missing
- fetch the public Figshare macros and `Trial.zip` if they are missing, then stage them into `.leaf-measure-assets/`
- write a machine-readable runtime report to `config/doctor.json`

#### 3. Manual Python environment and dependency install

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -U pip
python -m pip install -e .[dev]
```

#### 4. Manual Fiji setup

You need a local Fiji installation. Recommended options:

- place Fiji inside or near the repository so discovery can find it
- or set the path explicitly via `config/runtime.toml` or `FIJI_DIR`

You can also download Fiji directly:

```powershell
python -m engine.cli fetch-fiji
```

#### 5. Create a local runtime config

```powershell
Copy-Item config\runtime.example.toml config\runtime.toml
```

or:

```powershell
.\scripts\bootstrap.ps1
```

or write a runtime report explicitly:

```powershell
python -m engine.cli doctor --output config\doctor.json
```

#### 6. If you only want to prepare upstream assets

```powershell
python -m engine.cli fetch-assets
```

If you already downloaded and extracted the upstream package yourself, the local staging path still works:

```powershell
.\scripts\stage-assets.ps1 -SourceRoot "<downloaded-or-extracted-upstream-package>"
```

### Manual Run

Requirements:

- Python 3.11+
- a local Fiji installation
- Windows is the currently validated platform in this repository

Runtime discovery order:

1. explicit CLI paths such as `--fiji` or `--assets`
2. environment variables
3. `config/runtime.toml`
4. `PATH` for Fiji launchers
5. repo-local and common install directories
6. the cached last-known-good Fiji launcher in `config/runtime-cache.json`

For Fiji, `--fiji` may point either to a Fiji directory or directly to a launcher such as `ImageJ-win64.exe`, `ImageJ.exe`, or `fiji-windows-x64.exe`.

Configure runtime discovery:

```powershell
Copy-Item config\runtime.example.toml config\runtime.toml
```

or:

```powershell
.\scripts\bootstrap.ps1
```

Run analysis:

```powershell
python -m engine.cli analyze --input "D:\path\to\images" --output "D:\path\to\run-full" --mode full
```

```powershell
python -m engine.cli analyze --input "D:\path\to\images" --output "D:\path\to\run-thumbnails" --mode thumbnails
```

### Validation

The repository includes:

- regression tests under `tests/`
- reference inputs and golden outputs from an external assets directory

Note:

- this repository now follows Option B
- upstream macros, trial inputs, and golden outputs are expected to live outside the public repository

Current tests cover:

- runtime resolution
- macro patching
- `Full image` reproduction against golden outputs from the external assets directory
- `Thumbnails` reproduction against golden outputs from the external assets directory
- unit coverage for the automatic repair path on artifact-heavy masks

Run the suite with:

```powershell
python -m pytest tests -q
```

### Method Fidelity

The paper documents the upstream FAMeLeS package at Figshare DOI `10.6084/m9.figshare.22354405`.

This repository now follows Option B: upstream macros and reference data are expected in an external assets directory, not as bundled public repository contents. Runtime edits are applied only to temporary macro copies inside a run workspace.

See:

- `docs/method.md`
- `docs/licensing.md`
- `docs/validation.md`
- `docs/limitations.md`

## License

Repository-authored code and documentation in this repository are released under the [MIT License](LICENSE.md).

Boundary notes:

- the MIT license applies to the code, scripts, docs, and skill definitions authored in this repository
- upstream FAMeLeS macros, trial inputs, and golden outputs are not bundled with the public repository by default
- those external assets must be obtained under their original source terms and are not covered by this repository license

See also:

- `docs/licensing.md`
- `docs/public-release-strategy.md`

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fleaf-measure&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fleaf-measure&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fleaf-measure&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/leaf-measure">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fleaf-measure&type=date&legend=top-left)
