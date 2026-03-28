# LMOS

A Git repository licensed under the GNU General Public License v3.0.

## How to Push from a Remote Source

This guide explains how to connect a local repository (or another remote) to this repository and push code to it.

### Prerequisites

- [Git](https://git-scm.com/) installed on your machine
- A GitHub account with write access to this repository

### Option 1 — Push an Existing Local Repository

If you already have a local Git repository and want to push it here:

```bash
# Navigate to your local project
cd /path/to/your/project

# Add this repository as a remote (replace <url> with the repository URL)
git remote add origin https://github.com/8rq5tf58y7-cmd/LMOS.git

# Verify the remote was added
git remote -v

# Push your local branch to the remote repository
git push -u origin main
```

> **Note:** If you are pushing for the first time and the remote already contains commits (e.g. a LICENSE file), you may need to pull first to reconcile histories:
> ```bash
> git pull origin main --allow-unrelated-histories
> git push -u origin main
> ```

### Option 2 — Clone, Add Your Code, and Push

Start fresh by cloning this repository and then adding your files:

```bash
# Clone the repository
git clone https://github.com/8rq5tf58y7-cmd/LMOS.git
cd LMOS

# Add your files
cp -r /path/to/your/source/files .

# Stage and commit
git add .
git commit -m "Add initial source files"

# Push to the remote
git push origin main
```

### Option 3 — Mirror Another Remote into This Repository

To push all branches and tags from another remote repository into this one:

```bash
# Clone the source repository as a bare mirror
git clone --mirror https://github.com/source-org/source-repo.git

# Enter the mirrored repository
cd source-repo.git

# Add this repository as the push destination
git remote set-url --push origin https://github.com/8rq5tf58y7-cmd/LMOS.git

# Push all refs (branches, tags) to the new remote
git push --mirror
```

### Authenticating with GitHub

**HTTPS (recommended for most users):**

Use a [Personal Access Token (PAT)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) as your password when prompted, or configure it in your credential helper:

```bash
git config --global credential.helper store
# Then push once and enter your username + PAT when prompted.
# Credentials will be saved for future use.
```

**SSH (recommended for power users):**

```bash
# Generate an SSH key (if you don't already have one)
ssh-keygen -t ed25519 -C "your_email@example.com"

# Add the public key to your GitHub account:
# GitHub → Settings → SSH and GPG keys → New SSH key
cat ~/.ssh/id_ed25519.pub

# Use the SSH remote URL instead of HTTPS
git remote set-url origin git@github.com:8rq5tf58y7-cmd/LMOS.git

# Push
git push -u origin main
```

### Common Push Options

| Command | Description |
|---|---|
| `git push origin main` | Push the `main` branch |
| `git push -u origin main` | Push and set upstream tracking |
| `git push --all origin` | Push all local branches |
| `git push --tags origin` | Push all tags |
| `git push --force-with-lease origin main` | Force-push safely (won't overwrite unexpected remote changes) |

### Troubleshooting

- **Permission denied:** Make sure you have write access to the repository and that your credentials (PAT or SSH key) are correctly configured.
- **Rejected (non-fast-forward):** The remote has commits your local branch doesn't have. Run `git pull --rebase origin main` first, then push again.
- **Remote already has commits:** Use `--allow-unrelated-histories` when pulling if the local and remote histories were created independently.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
