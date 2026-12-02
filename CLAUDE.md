# Godot engine fork (Syr3/godot)

A fork of `godotengine/godot` with custom engine changes for the game at `..\clever_code_name`. Game content never goes in this repo.

## Remotes and branches

- `origin`: `Syr3/godot` (our fork, public)
- `upstream`: `godotengine/godot`
- `game-4.7`: **our working branch.** It's based on the `4.7.2-stable` tag, and all engine changes go here.
- `master`: upstream's master, left untouched. Don't commit to it.

### Updating to a new upstream release

```powershell
git fetch upstream --tags
git switch game-4.7
git merge 4.7.3-stable      # next patch release; resolve conflicts, rebuild, test the game
```

For a minor version jump (e.g. 4.8), create `game-4.8` from `4.8-stable` and rebase or cherry-pick our commits onto it. Keep our commits small and well-described so this stays easy.

## Building (Windows, MSVC from VS 2022)

SCons is installed for the user at `%APPDATA%\Python\Python315\Scripts\scons.exe` (not on PATH).

One-time dependency setup (already done on this machine; installs into the gitignored `bin\build_deps`). Re-run it after upstream bumps the dependency versions:

```powershell
python misc\scripts\install_accesskit.py
python misc\scripts\install_d3d12_sdk_windows.py
```

```powershell
# Editor build (debug-enabled editor, used for day-to-day dev)
& "$env:APPDATA\Python\Python315\Scripts\scons.exe" platform=windows target=editor -j22

# Export templates (needed when shipping the game)
& "$env:APPDATA\Python\Python315\Scripts\scons.exe" platform=windows target=template_debug -j22
& "$env:APPDATA\Python\Python315\Scripts\scons.exe" platform=windows target=template_release -j22
```

Output goes to `bin\`. The game's `CLAUDE.md` references `bin\godot.windows.editor.x86_64.exe` and the `.console.exe` variant.

Incremental rebuilds are fast. A clean build takes a long time, so avoid `--clean` unless necessary.

## Making engine changes

- Follow upstream code style (`.clang-format`, `.editorconfig`). Keep diffs minimal to reduce merge conflicts.
- Prefer self-contained additions (a new module under `modules/`, or new classes) over editing core files where possible.
- Mark modified upstream code with a short `// [clever_code_name]` comment so our changes are easy to find during merges.
- Engine unit tests: build with `tests=yes`, run `bin\godot.windows.editor.x86_64.console.exe --test`.
