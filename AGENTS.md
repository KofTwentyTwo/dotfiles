# dotfiles

Level: Everything

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/shell.md`.

## Commands

```bash
bash -n .dotfiles-scripts/setup.sh && bash -n .dotfiles-scripts/setup-local.sh
```

## Map

`setup` is the entry point. `.dotfiles-scripts/` contains the setup helpers.

## Traps

Check syntax without sourcing the scripts. Running setup can replace settings in the current home directory.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
