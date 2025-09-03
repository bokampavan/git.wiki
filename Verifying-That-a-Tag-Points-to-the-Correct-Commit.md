# 🔖 Verifying That a Tag Points to the Correct Commit

Here’s how you can check that the tag you created really points to the commit you intended:

---

## 1. List All Tags
Run the command:

    git tag

This will show all existing tags (e.g., `v1.0`).

---

## 2. Show the Commit a Tag Points To
Run:

    git show v1.0

- If it’s a **lightweight tag**, you’ll see:
  - Commit hash
  - Author
  - Date
  - Commit message

- If it’s an **annotated tag**, you’ll also see:
  - Tagger info
  - Tag message  

---

## 3. Cross-check With Commit History
Run:

    git log --oneline | grep <commit_hash>

Make sure the commit hash from `git show v1.0` matches the commit you wanted to tag.

---

## 4. Push the Tag (Only After Verifying)
Once you’ve confirmed the tag is correct, push it:

    git push origin v1.0

---

## ⚡ Pro Tip: Moving a Tag if Needed
If you ever tag the wrong commit, you can move the tag by deleting and re-creating it:

    git tag -d v1.0
    git tag v1.0 <correct_commit_hash>
    git push origin --delete v1.0   # remove old tag from remote
    git push origin v1.0            # push corrected tag

---

✅ This way, no new commits are created — you’re only attaching or reattaching tags to existing commits.
