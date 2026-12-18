# FinanceManager
![Ubuntu Build](https://github.com/artick788/FinanceManager/actions/workflows/ubuntu.yml/badge.svg?branch=main)

Manage your finances with this handy app!

## Features
- **Dashboard**: this month's income, expenses and what is left over, 12 month averages, savings rate, cash flow and
  savings charts and a breakdown of your fixed costs
- **Income**: every paycheck per income source, grouped per year with yearly totals
- **Savings**: balance vs. expected balance per account, with yearly growth, gains and a trend line
- **Monthly expenses**: one row per month, one column per expense, missing months are filled in automatically
- All tables show the newest data first, amounts are edited in place by clicking them, right click a row to delete it
- Optionally sync your data with a git repository (File > Settings), so it stays the same on every PC

## Shortcuts
| Shortcut           | Action                     |
|--------------------|----------------------------|
| Ctrl+1 ... Ctrl+5  | Dashboard, Income, Savings, Monthly expenses, Manage |
| Ctrl+P / E / M     | Add a paycheck / savings entry / monthly expense entry |
| Ctrl+S             | Save (and sync with git if enabled) |
| Ctrl+Shift+S       | Sync with git              |
| Ctrl+B / Ctrl+G    | Toggle the sidebar / charts |
| Ctrl+,             | Settings                   |

## Data
Data is stored in `~/.config/FinanceManager/settings_FinanceManager.json` under the `Store` key, in the same format as
before. Files written by versions before VelyraAppFramework v0.4 (data under `AppSettings`/`Store`) are imported
automatically on the first start, the original file is kept as `settings_FinanceManager.pre-v0.4-backup.json`.

## Installing
FinanceManager is installed as a Debian package, so apt can upgrade and remove it. It shows up in your app launcher as
"Finance Manager", or start it from a terminal with `FinanceManagerApp`. Your data in `~/.config/FinanceManager` is
never touched by installing, upgrading or removing.

**From a release**: download `financemanager_<version>_amd64.deb` from the
[releases](https://github.com/artick788/FinanceManager/releases) and install it:
```bash
sudo apt install ./financemanager_*.deb
```

**From source**: clone the repository and run the install script. It builds the app, makes the `.deb` and installs it
with apt. Run it again to upgrade.
```bash
git clone git@github.com:artick788/FinanceManager.git
cd FinanceManager
./install.sh
```
Use `./install.sh --user` to install in `~/.local` instead, without root (make sure `~/.local/bin` is on your PATH).

**Uninstall**: `sudo apt remove financemanager`

## Releasing
Every push is built, tested and packaged by the Ubuntu workflow, the `.deb` is an artifact of the run. Pushing a tag
`v*` also publishes it as a GitHub release:
```bash
git tag v1.0.0
git push origin v1.0.0
```
Bump `VERSION` in `project()` in `CMakeLists.txt` for a new release. The workflow comes from VelyraBuildUtils and is
pinned to the same commit as the `VelyraBuildUtils` submodule: update both together.
