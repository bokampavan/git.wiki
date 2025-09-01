Welcome to the git wiki!
```markdown
# 🚫 Fixing Permission Denied When Cloning from GitHub with Multiple Accounts

### Why This Happens
- GitHub is using the wrong SSH key (maybe your GitLab one).
- If using HTTPS, GitHub now requires a **Personal Access Token (PAT)** instead of a password.
- Multiple accounts can confuse Git into picking the wrong credentials.

---

### ✅ Steps to Fix

#### 1. Generate a New SSH Key for the Account
ssh-keygen -t ed25519 -C "your_email_for_github@example.com"

Save as:
~/.ssh/id_ed25519_github

---

#### 2. Add Key to GitHub
cat ~/.ssh/id_ed25519_github.pub

Go to **GitHub → Settings → SSH and GPG keys → New SSH key** and paste.

---

#### 3. Configure SSH
nano ~/.ssh/config

Add:
Host github.com-github  
    HostName github.com  
    User git  
    IdentityFile ~/.ssh/id_ed25519_github  

---

#### 4. Clone Using Alias
git clone git@github.com-github:OWNER/REPO.git

---

#### 5. Verify
ssh -T git@github.com-github

Output:
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.

---

### 📚 Resources
- https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository
- https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-ssh-key-passphrases
- https://www.freecodecamp.org/news/manage-multiple-github-accounts-the-right-way/
```