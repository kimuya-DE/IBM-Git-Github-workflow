# Git Workflow — IBM GitHub Project

## 1. Fork & Clone
```bash
git clone https://github.com/kimuya-DE/mcino-Introduction-to-Git-and-GitHub.git
cd mcino-Introduction-to-Git-and-GitHub
git remote add upstream https://api.github.com/repos/ibm-developer-skills-network/mcino-Introduction-to-Git-and-GitHub.git
```

## 2. Feature Branch + Changes + Commit
```bash
git checkout bug-fix-typo
# made changes to files
git add .
git commit -m "Changed footer from 2023 to 2024"
```

## 3. Merge Feature Branch to Main + Push
```bash
git checkout main
git merge bug-fix-typo
git push origin main
```

## 4. Revert Changes in New Branch
```bash
git checkout bug-fix-revert
git revert HEAD --no-edit
git checkout main
git merge bug-fix-revert
git push --set-upstream origin bug-fix-revert
git push origin main
```

## 5. Pull Request
Opened PR from fork to upstream via GitHub UI.


#branches in the repo
kimuya@kimuya-HP-EliteBook-8470p:~/mcino-Introduction-to-Git-and-GitHub$ git branch -vv
  bug-fix-revert 439294b [origin/bug-fix-revert] Revert "Changed from 23 to 24"
  bug-fix-typo   d569866 [origin/bug-fix-typo] Changed from 23 to 24
* main           439294b [origin/main] Revert "Changed from 23 to 24"