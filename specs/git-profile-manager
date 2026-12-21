# Technical Specification: Multi-Profile `git` and `gh` CLI Setup on macOS

**Document Version:** 1.0  
**Target Environment:** macOS (zsh default shell)  
**Scope:** Multi-account identity management (`user.name`, `user.email`) and credential routing across `github.com` and GitHub Enterprise Server (GHES) using `git` CLI and GitHub CLI (`gh`).

---

## 1. Architecture & Tool Separation

Understanding how `git` and `gh` interact prevents credential collisions when managing multiple identities on the same machine.

| Responsibility | `git` CLI | `gh` CLI |
| :--- | :--- | :--- |
| **Primary Config Files** | `~/.gitconfig`, `~/.config/git/config`, `.git/config` | `~/.config/gh/config.yml`, `~/.config/gh/hosts.yml` |
| **Commit Author Identity** | Controls `user.name` and `user.email` via `.gitconfig`. | Does **not** read or modify Git commit author details. |
| **API & CLI Operations** | N/A | Reads active host/user from `hosts.yml` and retrieves OAuth token from storage. |
| **Git Transport Auth** | Delegates HTTPS auth to a `credential.helper` or delegates SSH auth to `ssh` / `core.sshCommand`. | Can act as a `git` HTTPS credential helper (`gh auth git-credential`). |

---

## 2. `.gitconfig` Precedence & Override Hierarchy

Git reads configuration files from broadest scope to narrowest scope. **Settings in higher-precedence (narrower) files overwrite identical keys from lower-precedence (broader) files.**

### Order of Precedence (Highest Priority / Wins Overwrites $\rightarrow$ Lowest Priority)

1. **Command-Line Flags (`git -c key=value`)**
   * *Scope:* Single command execution only.
   * *Behavior:* Overwrites all configuration files below.
2. **Worktree Config (`$GIT_DIR/config.worktree`)**
   * *Scope:* Active only when using `git worktree` and `extensions.worktreeConfig = true` is enabled.
   * *Behavior:* Overwrites Local, Global, and System configs for that specific worktree.
3. **Local Repository Config (`.git/config`)**
   * *Scope:* Single repository only.
   * *Behavior:* Overwrites Global and System configs.
4. **Global User Config (`~/.gitconfig` and `~/.config/git/config`)**
   * *Scope:* Current macOS user across all repositories.
   * *Behavior:* Overwrites System config.
   * *Internal Precedence:* If both global files exist, Git reads `~/.config/git/config` first, and **`~/.gitconfig` overwrites** conflicting keys.
5. **System Config (`/etc/gitconfig` or `/opt/homebrew/etc/gitconfig` / `/usr/local/etc/gitconfig`)**
   * *Scope:* All users and repositories on the Mac.
   * *Behavior:* Lowest file-based priority; overwritten by all levels above.

### Conditional Includes (`includeIf`) Evaluation Rule
* `includeIf` directives inside `~/.gitconfig` are evaluated **in top-to-bottom order** at the Global level.
* If an `includeIf` block appears *after* a default `[user]` block in `~/.gitconfig`, the included file overwrites the default `[user]` block.
* Local (`.git/config`) and Worktree configs still overwrite anything loaded via `includeIf`.

### Diagnostic Commands
```bash
# List every active setting and the exact file it originated from
git config --list --show-origin

# Verify which file won for a specific key
git config --show-origin user.email
git config --show-origin credential.helper
```

---

## 3. Directory Structure & Profile Matrix

To isolate identities cleanly, map each GitHub profile to a dedicated parent directory on macOS:

| Profile Name | Host | Local Directory Path | Dedicated Git Config |
| :--- | :--- | :--- | :--- |
| **Personal** | `github.com` | `~/personal/` | `~/.gitconfig-personal` |
| **Work (Cloud)** | `github.com` | `~/work-cloud/` | `~/.gitconfig-work-cloud` |
| **Work (Enterprise)** | `github.enterprise.corp` *(custom)* | `~/work-enterprise/` | `~/.gitconfig-work-enterprise` |

### Master `~/.gitconfig` Template
Configure `~/.gitconfig` to route directories to their respective profile files. **Always include the trailing slash (`/`) in `gitdir:` patterns.**

```ini
[includeIf "gitdir:~/personal/"]
    path = ~/.gitconfig-personal

[includeIf "gitdir:~/work-cloud/"]
    path = ~/.gitconfig-work-cloud

[includeIf "gitdir:~/work-enterprise/"]
    path = ~/.gitconfig-work-enterprise
```

---

## 4. Credential Storage Mechanisms on macOS

Credentials for both `git` and `gh` can be stored using macOS Keychain or alternative backends depending on security and workflow requirements:

### A. For `gh` CLI
1. **macOS Keychain (Default):** Stores OAuth tokens encrypted in the system keyring under service entries like `gh:github.com` and `gh:github.enterprise.corp`. `~/.config/gh/hosts.yml` stores only usernames and protocols.
2. **Plain-Text File (`--insecure-storage`):** Passing `gh auth login --insecure-storage` writes the `oauth_token` directly into `~/.config/gh/hosts.yml`. *Use only in headless/CI environments where Keychain is locked.*
3. **Environment Variables (Ephemeral Override):** Setting `GH_TOKEN` (for `github.com`) or `GH_ENTERPRISE_TOKEN` (for GHES) overrides Keychain and `hosts.yml` for the current shell session.

### B. For `git` CLI
1. **`gh` Credential Helper (`gh auth git-credential`):** `git` delegates HTTPS credential lookups to `gh`, which fetches the active account's token from macOS Keychain.
2. **`osxkeychain` (`git-credential-osxkeychain`):** Native macOS Git credential helper that stores HTTPS usernames and Personal Access Tokens (PATs) directly in macOS Keychain. Requires `credential.useHttpPath = true` when distinguishing two accounts on the *same* host (`github.com`).
3. **SSH Keys + macOS Keychain (`ssh-agent`):** Private keys stored in `~/.ssh/` with passphrases saved in macOS Keychain (`UseKeychain yes` in `~/.ssh/config`).
4. **Alternative Storage Options:**
   * **Git Credential Manager (GCM):** Cross-platform Microsoft helper supporting OAuth/browser flows and macOS Keychain backend (`credential.helper = manager`).
   * **Plain-Text Store (`credential.helper = store`):** Saves unencrypted credentials in `~/.git-credentials` (not recommended on developer workstations).
   * **In-Memory Cache (`credential.helper = cache`):** Holds credentials in RAM for a set timeout (default 15 minutes).

---

## 5. Implementation Options (User-Driven Credential Setup)

Choose **one** of the three authentication architectures below depending on your preferred transport protocol and tooling.

---

### Option 1: Unified `gh` Auth for Both `gh` and `git` (HTTPS) — *Recommended for HTTPS*

`gh` manages authentication for all three accounts in macOS Keychain, and `git` borrows credentials from `gh` during `push`/`pull`.

#### Step 1: Authenticate All Profiles in `gh`
```bash
# 1. Personal account on github.com
gh auth login --hostname github.com --git-protocol https

# 2. Work account on github.com (adds second user under same host)
gh auth login --hostname github.com --git-protocol https

# 3. Work account on GitHub Enterprise Server
gh auth login --hostname github.enterprise.corp --git-protocol https

# Verify all accounts are registered
gh auth status
```

#### Step 2: Configure `gh` as `git`'s Credential Helper
Run `gh auth setup-git` (or add the blocks below to `~/.gitconfig`). Ensure no conflicting `helper = osxkeychain` or `extraheader` entries remain.

```ini
[credential "https://github.com"]
    helper = 
    helper = !/opt/homebrew/bin/gh auth git-credential

[credential "https://github.enterprise.corp"]
    helper = 
    helper = !/opt/homebrew/bin/gh auth git-credential
```
*(Note: Verify `gh` binary path via `which gh`; Intel Macs typically use `/usr/local/bin/gh`).*

#### Step 3: Populate Profile `.gitconfig-*` Files
```ini
# ~/.gitconfig-personal
[user]
    name = Personal Name
    email = personal@example.com

# ~/.gitconfig-work-cloud
[user]
    name = Work Name
    email = work@company.com

# ~/.gitconfig-work-enterprise
[user]
    name = Work Name
    email = work@enterprise.corp
```

#### Step 4: Add Automatic Directory-Switching Hook to `~/.zshrc`
Because `github.com` hosts two accounts (Personal and Work Cloud), `gh` must switch the active `github.com` user when changing directories:

```zsh
auto_switch_gh() {
  if [[ "$PWD" == "$HOME/personal"* ]]; then
    gh auth switch --hostname github.com --user PERSONAL_USERNAME >/dev/null 2>&1
  elif [[ "$PWD" == "$HOME/work-cloud"* ]]; then
    gh auth switch --hostname github.com --user WORK_CLOUD_USERNAME >/dev/null 2>&1
  elif [[ "$PWD" == "$HOME/work-enterprise"* ]]; then
    gh auth switch --hostname github.enterprise.corp --user WORK_ENT_USERNAME >/dev/null 2>&1
  fi
}

autoload -U add-zsh-hook
add-zsh-hook chpwd auto_switch_gh
auto_switch_gh
```

---

### Option 2: Standalone `git` CLI HTTPS (`osxkeychain`) + Separate `gh` CLI Auth

Use this option if you want `git` HTTPS operations to work independently of `gh` (without relying on shell hooks to switch `git` credentials).

#### Step 1: Enable Path-Aware Keychain Matching in `~/.gitconfig`
By default, `osxkeychain` matches only by hostname (`github.com`), causing two `github.com` accounts to overwrite each other. Setting `useHttpPath = true` forces macOS Keychain to store separate tokens per repository/organization URL path.

```ini
[credential]
    helper = osxkeychain
    useHttpPath = true
```

#### Step 2: Populate Profile `.gitconfig-*` Files with Usernames
```ini
# ~/.gitconfig-personal
[user]
    name = Personal Name
    email = personal@example.com
[credential "https://github.com"]
    username = PERSONAL_USERNAME

# ~/.gitconfig-work-cloud
[user]
    name = Work Name
    email = work@company.com
[credential "https://github.com"]
    username = WORK_CLOUD_USERNAME

# ~/.gitconfig-work-enterprise
[user]
    name = Work Name
    email = work@enterprise.corp
[credential "https://github.enterprise.corp"]
    username = WORK_ENT_USERNAME
```
*On first `git push` or `git pull` inside each directory, macOS will prompt for that user's Personal Access Token (PAT) and save it distinctly in macOS Keychain.*

#### Step 3: Configure `gh` Separately
Log into `gh` for CLI commands (`gh pr`, `gh issue`) using `gh auth login` and use the `~/.zshrc` `auto_switch_gh` hook from Option 1, **without** running `gh auth setup-git`.

---

### Option 3: `git` CLI via SSH Keys (macOS Keychain) + `gh` CLI via HTTPS/SSH

Use this option if you authenticate `git` via dedicated SSH keypairs per account while `gh` uses macOS Keychain tokens for API calls.

#### Step 1: Generate Separate SSH Keys & Add to macOS Keychain
```bash
ssh-keygen -t ed25519 -C "personal@example.com" -f ~/.ssh/id_ed25519_personal
ssh-keygen -t ed25519 -C "work@company.com" -f ~/.ssh/id_ed25519_work_cloud
ssh-keygen -t ed25519 -C "work@enterprise.corp" -f ~/.ssh/id_ed25519_work_ent

# Store key passphrases in macOS Keychain
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_personal
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_work_cloud
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_work_ent
```
*(Upload each corresponding `.pub` public key to its respective GitHub / GHES account settings).*

#### Step 2: Configure SSH Host Aliases in `~/.ssh/config`
```ssh-config
Host github-personal
    HostName github.com
    User git
    AddKeysToAgent yes
    UseKeychain yes
    IdentityFile ~/.ssh/id_ed25519_personal

Host github-work-cloud
    HostName github.com
    User git
    AddKeysToAgent yes
    UseKeychain yes
    IdentityFile ~/.ssh/id_ed25519_work_cloud

Host github-work-ent
    HostName github.enterprise.corp
    User git
    AddKeysToAgent yes
    UseKeychain yes
    IdentityFile ~/.ssh/id_ed25519_work_ent
```

#### Step 3: Map SSH Aliases Automatically in Profile `.gitconfig-*` Files
Using `url.<alias>.insteadOf` allows you to clone standard URLs (`git@github.com:org/repo.git`) without manually editing remote URLs:

```ini
# ~/.gitconfig-personal
[user]
    name = Personal Name
    email = personal@example.com
[url "git@github-personal:"]
    insteadOf = git@github.com:

# ~/.gitconfig-work-cloud
[user]
    name = Work Name
    email = work@company.com
[url "git@github-work-cloud:"]
    insteadOf = git@github.com:

# ~/.gitconfig-work-enterprise
[user]
    name = Work Name
    email = work@enterprise.corp
[url "git@github-work-ent:"]
    insteadOf = git@github.enterprise.corp:
```

#### Step 4: Configure `gh` CLI
1. Run `gh auth login` for each of the three accounts (select `SSH` as preferred Git protocol if cloning via `gh repo clone`).
2. Add the `auto_switch_gh` hook to `~/.zshrc` (from Option 1) so `gh pr` and `gh api` commands target the active account in each directory.

---

## 6. Verification Checklist

Run these checks inside a repository under each directory (`~/personal/`, `~/work-cloud/`, `~/work-enterprise/`):

1. **Identity Check:** `git config user.email` returns the expected profile email.
2. **Origin Trace:** `git config --show-origin user.email` confirms the value originates from `~/.gitconfig-<profile>`.
3. **`gh` Active User Check:** `gh auth status` shows the active checkmark (`✓`) on the matching username for that directory's host.
4. **Transport Check:**
   * *HTTPS (Options 1 & 2):* `git ls-remote origin` succeeds without prompting for a password.
   * *SSH (Option 3):* `ssh -T git@github-personal` (and other aliases) authenticates as the expected username.
