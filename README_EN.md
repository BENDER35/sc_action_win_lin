# sc_action_win_lin

Interactive installer for **recommended action games** on **Windows** and **Linux**, with documentation in **Spanish**, **English** and **Asturian (Bable)**, an automatic bidirectional GitHub ⇄ GitLab mirror and a ZIP release.

[![Mirror GitHub → GitLab](https://github.com/BENDER35/sc_action_win_lin/actions/workflows/mirror-to-gitlab.yml/badge.svg)](https://github.com/BENDER35/sc_action_win_lin/actions/workflows/mirror-to-gitlab.yml)
[![Pipeline GitLab → GitHub](https://gitlab.com/BENDER_5000/sc_action_win_lin/badges/main/pipeline.svg)](https://gitlab.com/BENDER_5000/sc_action_win_lin/-/pipelines)

- GitHub: <https://github.com/BENDER35/sc_action_win_lin>
- GitLab: <https://gitlab.com/BENDER_5000/sc_action_win_lin>

## Principles

- **Legal sources only**: distro repositories, Flathub, Steam, Epic and official open-source project sites.
- **No cracks, no keys, no pirate repositories**.
- **Nothing is installed without confirmation**: use `--dry-run` / `-DryRun` to preview the plan.
- **Idempotent**: running it again does not duplicate installations.

## Catalog

| ID | Game | Type | Linux | Windows |
|----|------|------|-------|---------|
| `warframe` | Warframe | F2P | Steam (native) | Steam URI `230410` |
| `destiny2` | Destiny 2 | F2P | Steam (native) | Steam URI `1085660` |
| `supertux2` | SuperTux 2 | Open source | Package | Official download |
| `lugaru` | Lugaru | Open source | Package | Official download |
| `steam` | Cliente Steam | Launcher | Package manager | winget `Valve.Steam` |
| `epic` | Epic Games Launcher | Launcher | Package manager | winget `EpicGames.EpicGamesLauncher` |

## Quick start

### Linux

```bash
git clone https://github.com/BENDER35/sc_action_win_lin.git
cd sc_action_win_lin
chmod +x install_action.sh
./install_action.sh --list --lang en
./install_action.sh --dry-run --install warframe,supertux2 --lang en
./install_action.sh --install warframe,supertux2 --lang en
```

Options: `--list`, `--check`, `--install ID[,ID...]`, `--all`, `--dry-run`, `--yes`, `--lang es|en|ast`, `--help`.

### Windows

PowerShell (5.1 or 7+):

```powershell
.\install_action.ps1 -List -Lang en
.\install_action.ps1 -All -DryRun -Yes -Lang en
.\install_action.ps1 -Install warframe,destiny2,steam -Lang en
```

Options: `-List`, `-Check`, `-Install ID[,ID...]`, `-All`, `-DryRun`, `-Yes`, `-Lang es|en|ast`, `-Version`, `-Help`.

> On Windows the script uses `winget` for launchers and the `steam://install/<appid>` URI for Steam free-to-play games. If `winget` is missing, install **App Installer** from the Microsoft Store.

## Tests

```bash
make test          # bash -n + Linux tests + PowerShell tests (pwsh)
make lint          # shellcheck (when available)
```

The PowerShell suite (`tests/test_windows.ps1`) runs with `pwsh` and validates the catalog, dry run, languages, parameters and exit codes.

## Bidirectional mirror

| Direction | Mechanism | Required secret |
|-----------|-----------|-----------------|
| GitHub → GitLab | GitHub Actions `.github/workflows/mirror-to-gitlab.yml` | `GITLAB_TOKEN` (repository secret on GitHub) |
| GitLab → GitHub | GitLab CI `.gitlab-ci.yml` | `GH_TOKEN` (CI/CD variable on GitLab) |

`scripts/mirror.sh` pushes branches and tags **without `--force`**, refuses diverged refs and prevents loops with the `[mirror-skip]` marker. Verification mode:

```bash
bash scripts/mirror.sh --to gitlab --verify
bash scripts/mirror.sh --to github --verify
```

## Documentation

- [Tutorial (Spanish)](GUIA_DIDACTICA.md)
- [Tutorial (English)](GUIA_DIDACTICA_EN.md)
- [Tutorial (Asturian)](GUIA_DIDACTICA_AST.md)
- [README (Spanish)](README.md)
- [README (Asturian)](README_AST.md)
- [Release notes](RELEASE_NOTES.md)

## License

MIT. Games and services belong to their respective authors; this project only automates official links and installers.
