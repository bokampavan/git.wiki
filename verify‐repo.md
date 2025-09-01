
---

## 📑 `verify-repo.md`

```markdown
# 🔍 Verifying Repos and Commit User Information

### 1. Check if a Folder is a Repo
cd your-repo-folder  
git status  

- Shows repo info → ✅ It’s a Git repo.  
- Error → ❌ Not a Git repo.  

---

### 2. Check Remote (GitHub vs GitLab)
git remote -v  

Example GitHub:
origin  git@github.com:user/repo.git (fetch)  

Example GitLab:
origin  git@gitlab.com:user/repo.git (fetch)  

---

### 3. Check Current User Config
Global (applies everywhere):  
git config --global user.name  
git config --global user.email  

Local (applies only to this repo):  
git config user.name  
git config user.email  

---

### 4. Fix Wrong User for Future Commits
Inside repo:  
git config user.name "Correct Name"  
git config user.email "correct_email@example.com"  

---

### 5. Fix Last Commit Author
git commit --amend --author="Correct Name <correct_email@example.com>"  

If already pushed:  
git push --force  

---

### 6. Verify Commit History
git log --pretty=format:"%h %an <%ae> %s" -5  

Example:  
a1b2c3d John Doe <john@example.com> Added feature  
f4g5h6i Jane Smith <jane@work.com> Fixed bug  
```