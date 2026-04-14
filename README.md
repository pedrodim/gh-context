# gh-context

Automatic GitHub account switching for `gh` CLI, powered by `git config`.

Uses `git config github.account` to automatically select the right authenticated account per repository — no manual `gh auth switch` needed. Works with git's `includeIf` for directory-based account switching.

Inspired by [automationpi/gh-context](https://github.com/automationpi/gh-context) and [cli/cli#12459](https://github.com/cli/cli/issues/12459).

## Install

```bash
gh extension install pedrodim/gh-context
```

## Setup

### 1. Configure git

Set the account per repo:

```bash
cd ~/work/my-repo
gh context set work-user
```

Or use git's `includeIf` for directory-based switching:

```ini
# ~/.gitconfig
[includeIf "gitdir:~/personal/"]
    path = ~/.gitconfig-personal
[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

```ini
# ~/.gitconfig-personal
[github]
    account = personal-user

# ~/.gitconfig-work
[github]
    account = work-user
```

### 2. Enable the wrapper

```bash
gh context set-alias
```

This adds a shell function to your `.zshrc` / `.bashrc` that intercepts `gh` calls and automatically sets the right token based on your git config.

Restart your shell or `source` the RC file.

## Usage

```bash
# Show current context
gh context

# List all authenticated accounts (highlights active)
gh context list

# Set context for current repo (local git config)
gh context set <account> [--host <host>]

# Set context globally
gh context set <account> --global

# Manage the wrapper
gh context set-alias       # Install wrapper
gh context remove-alias    # Remove wrapper

# Find the real gh binary
gh context which
```

## Wrapper bypass

If you need to skip context switching:

```bash
# Flag (for interactive use)
gh --no-context auth login

# Environment variable (for scripts)
GH_CONTEXT_SKIP=1 gh api /user
```

## How it works

1. You run `gh pr create` (or any gh command)
2. The wrapper checks `git config github.account` for the current directory
3. If set, it resolves the token via `gh auth token --user <account>`
4. Runs the real `gh` with `GH_TOKEN` set to the resolved token
5. If `github.account` is not set, passes through to `gh` unchanged

## Uninstall

```bash
gh context remove-alias
gh extension remove context
```
