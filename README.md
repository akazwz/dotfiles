# dotfiles

Personal development environment managed with [mise](https://mise.jdx.dev/).

## What's managed

- mise tools and settings
- GitHub-authenticated upstream version checks

More shell, Git, and editor configuration can be added under `dotfiles/` as
the setup grows.

## Bootstrap

Install and authenticate the prerequisites:

```sh
brew install mise gh
gh auth login
```

Clone the repository and preview the dotfile changes:

```sh
git clone https://github.com/akazwz/dotfiles.git
cd dotfiles
mise trust
mise bootstrap dotfiles apply --force --dry-run
```

Apply the configuration and install the declared tools:

```sh
mise bootstrap --force-dotfiles --yes
mise install
```

The mise configuration is linked into `~/.config/mise/config.toml`, so edits
made in this repository remain the source of truth.

## Security

This is a public repository. Do not commit tokens, private keys, `.env` files,
cookies, credentials, internal hostnames, or other machine-specific secrets.
The `github.credential_command` setting stores only the command used to read an
existing token from the GitHub CLI keyring.

## Verify latest versions

For a GitHub-hosted tool, compare mise's resolved version, the highest remote
version, and the upstream Latest Release:

```sh
mise latest claude-code
mise ls-remote claude-code | tail -1
gh api repos/anthropics/claude-code/releases/latest --jq '.tag_name'
```

The values should match, apart from an optional leading `v` in the GitHub tag.
