# Git Setup Troubleshooting & Multiple Accounts Guide

This wiki provides guidance on common Git issues and setting up multiple accounts for GitHub/GitLab.

---

## 📌 Section 1: Permission Denied when Cloning

### ✅ Why You Got "Permission Denied"
1. SSH keys – GitHub is trying to use the wrong SSH key (likely GitLab’s or the default one).  
2. HTTPS cloning – GitHub requires Personal Access Tokens (PAT), not passwords.  
3. Multiple accounts conflict – Git can’t figure out which credentials to use.  

---

## 📌 Section 2: Generate a Separate SSH Key for Each Account

For GitHub account B (if GitLab already works with another key):

Run:
    ssh-keygen -t ed25519 -C "your_email_for_githubB@example.com"

When asked for a filename, give it something like:
    ~/.ssh/id_ed25519_githubB

---

## 📌 Section 3: Add the Key to GitHub

1. Copy your key:
       cat ~/.ssh/id_ed25519_githubB.pub

2. Go to **GitHub → Settings → SSH and GPG keys → New SSH key**.  
3. Paste the public key.

---

## 📌 Section 4: Configure SSH for Multiple Accounts

Edit SSH config:
    nano ~/.ssh/config

Add:
```text
    # GitHub account B
    Host github.com-githubB
        HostName github.com
        User git
        IdentityFile ~/.ssh/id_ed25519_githubB
```
    # GitLab
    Host gitlab.com
        HostName gitlab.com
        User git
        IdentityFile ~/.ssh/id_ed25519_gitlab
---

## 📌 Section 5: Clone Using Custom Host

Instead of:
    git clone git@github.com:OWNER/REPO.git

Use:
    git clone git@github.com-githubB:OWNER/REPO.git

---

## 📌 Section 6: Verify If a Repo Exists (SSH Test)

Run:
    ssh -T git@github.com-githubB

Expected output:
    Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.

If you get "Permission denied":
- Check if you used the correct SSH key.  
- Ensure the key is added to GitHub under the right account.  

---

## 📌 Section 7: Resources

1. GitHub Docs – Cloning a repo  
   https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository  
2. GitHub Docs – Managing multiple SSH keys/accounts  
   https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-ssh-key-passphrases  
3. FreeCodeCamp – Manage Multiple GitHub Accounts  
   https://www.freecodecamp.org/news/manage-multiple-github-accounts-the-right-way/  
4. Atlassian Git Tutorials  
   https://www.atlassian.com/git/tutorials  

---
