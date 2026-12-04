# GitHub SSH Setup – SwadScan Production Server

## 1. Generate SSH Key

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Key file location: `git_shh`

Passphrase: Empty (Enter)

## 2. Display Public Key

```bash
cat git_shh.pub
```

Copy the complete output.

## 3. Add SSH Key to GitHub

Open: https://github.com/settings/ssh/new

- Title: SwadScan Production
- Key type: Authentication Key
- Key: Paste the public key (`git_shh.pub`)

## 4. Configure SSH Directory

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

## 5. Start SSH Agent

```bash
eval "$(ssh-agent -s)"
```

## 6. Add Private Key to SSH Agent

```bash
ssh-add ~/swadscan/restaurant-saas/git_shh
```

## 7. Change Git Remote from HTTPS to SSH

```bash
git remote set-url origin git@github.com:Rounakrishna/swadscan.git
```

## 8. Verify Git Remote

```bash
git remote -v
```

Expected output:

```text
origin  git@github.com:Rounakrishna/swadscan.git (fetch)
origin  git@github.com:Rounakrishna/swadscan.git (push)
```

## 9. Test GitHub SSH Connection

```bash
ssh -T git@github.com
```

Expected:

```text
Hi Rounakrishna! You've successfully authenticated...
```

## 10. Push Code to GitHub

```bash
git push -u origin main
```

## 11. Future Git Operations

Pull latest code:

```bash
git pull origin main
```

Push updated code:

```bash
git add .
git commit -m "Your commit message"
git push origin main
```

---

## Important Security Notes

- `git_shh` = Private key. Never share or upload it.
- `git_shh.pub` = Public key. Add this to GitHub.
- SSH authentication avoids entering GitHub username and password for every Git operation.
- If the server restarts, you may need to start SSH agent and run `ssh-add` again.
