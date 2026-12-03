# GitHub authentication

Prove you are allowed to connect without exposing secrets.

## What is it?

Git records a name and email on commits; that is your commit identity. GitHub authentication is different: it proves which account is connecting. The account still needs permission to read or write the repository.

## How it works

SSH uses a pair of keys. Your private key stays on your computer; GitHub receives only the public key (.pub). Your computer proves it has the matching private key without sending it. Check for existing keys before creating a new one. Protect the private key with a passphrase and use the SSH agent when appropriate.

HTTPS uses a credential helper (such as Git Credential Manager) or a personal access token rather than your GitHub account password for Git operations. Prefer a narrowly scoped, expiring token when one is needed. The remote URL decides which connection method Git uses.

![SSH proves possession of the private key. HTTPS uses an authorised credential. Neither method grants permissions you do not already have.](../assets/diagrams/github-authentication.svg)

*SSH proves possession of the private key. HTTPS uses an authorised credential. Neither method grants permissions you do not already have.*

> [!IMPORTANT]
> Never paste a private key or token into a repository, command URL or screenshot. Verify GitHub’s host-key fingerprint on first connection. Revoke and replace any exposed credential.

## Common actions / commands

| Action / command | What it does |
|---|---|
| `git config --get user.email` | Check commit identity; not a login test. |
| `ls -al ~/.ssh` | Look for an existing key before generating one. |
| `ssh-keygen -t ed25519 -C "email"` | Generate a key pair; avoid overwriting existing keys. |
| Settings → SSH and GPG keys | Add the public key (.pub), never the private key. |
| `ssh -T git@github.com` | Test GitHub account authentication (no shell access). |
| `git ls-remote origin` | Test read access to this configured repository. |

**Related:** [Remotes](remotes.md) · [GitHub repositories](github-repositories.md) · [Fetch, pull & push](fetch-pull-and-push.md)

**References:** [Authentication to GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github) · [SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) · [Testing SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection)

[Back to index](../README.md)
