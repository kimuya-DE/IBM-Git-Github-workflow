# 🔧 Git & GitHub Workflow — IBM Certified

![IBM](https://img.shields.io/badge/IBM-Data%20Engineering-054ADA?style=for-the-badge&logo=ibm&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-28a745?style=for-the-badge)
[![IBM Certificate](https://img.shields.io/badge/View%20Certificate-Coursera-0056D2?style=for-the-badge&logo=coursera&logoColor=white)](https://coursera.org/share/86954a4764ac7e9e229499899517431e)
---

## 📌 Overview

This repository documents a **production-style Git & GitHub workflow** completed as part of the **Applied Software Engineering Fundamentals** on Coursera. It demonstrates hands-on proficiency in version control — forking an upstream IBM repository, working on isolated feature branches, committing precise changes, reverting safely without rewriting history, and opening a Pull Request back to the original upstream.

Every command was executed in the terminal on a local Ubuntu environment — no GUI shortcuts.

---

## 🎓 Certification

| Detail | Info |
|---|---|
| **Course** | Getting Started with Git and GitHub |
| **Issuer** | IBM via Coursera |
| **Upstream Repo** | ibm-developer-skills-network/mcino-Introduction-to-Git-and-GitHub |
| **Certificate** | [View Certificate](https://coursera.org/share/86954a4764ac7e9e229499899517431e)|
| **Badge** | [![IBM Badge](CREDLY_BADGE_IMAGE_URL)](https://www.credly.com/badges/c35c7239-de8e-4974-b50c-8fa82e1a607b/public_url)|

---

## ⚙️ Workflow Executed

### 1️⃣ Fork & Clone

Forked IBM's upstream repository to my GitHub account, cloned it locally, and configured the upstream remote for future synchronization.

```bash
git clone https://github.com/kimuya-DE/mcino-Introduction-to-Git-and-GitHub.git
cd mcino-Introduction-to-Git-and-GitHub
git remote add upstream https://api.github.com/repos/ibm-developer-skills-network/mcino-Introduction-to-Git-and-GitHub.git
```

---

### 2️⃣ Bug Fix Branch → Change → Commit

Created a dedicated `bug-fix-typo` branch, updated the footer year from **2023 → 2024**, staged and committed with a descriptive message.

```bash
git checkout bug-fix-typo

# Made change — updated footer year from 2023 to 2024
git add .
git commit -m "Changed footer from 2023 to 2024"
```

> 📝 **Why a dedicated branch?** Isolating changes to feature/bug-fix branches protects the `main` branch from untested code — standard practice in professional data engineering teams managing pipeline and DAG code.

---

### 3️⃣ Merge to Main → Push

Merged the bug fix into `main` and pushed to the remote repository.

```bash
git checkout main
git merge bug-fix-typo
git push origin main
```

---

### 4️⃣ Safe Revert → New Branch → Merge → Push

Demonstrated a **production-safe rollback** using `git revert` on a dedicated `bug-fix-revert` branch — undoing the previous commit without rewriting shared history.

```bash
git checkout bug-fix-revert
git revert HEAD --no-edit

git checkout main
git merge bug-fix-revert
git push --set-upstream origin bug-fix-revert
git push origin main
```

> ⚠️ **`git revert` vs `git reset`** — `revert` creates a new undo commit, preserving the full history. This is the correct approach on shared branches in team environments. `reset` rewrites history and is unsafe on pushed branches.

---

### 5️⃣ Pull Request to Upstream IBM Repository

Opened a Pull Request from my fork back to the original IBM upstream repository via the GitHub UI — simulating a real open-source or team contribution workflow.

```
IBM Upstream Repo
      ↑
  Pull Request
      ↑
  My Fork (kimuya-DE)
      ↑
  Local Clone → feature branch → commit → push
```

---

## 🌿 Final Branch State

```bash
$ git branch -vv
  bug-fix-revert  439294b [origin/bug-fix-revert] Revert "Changed from 23 to 24"
  bug-fix-typo    d569866 [origin/bug-fix-typo]   Changed from 23 to 24
* main            439294b [origin/main]            Revert "Changed from 23 to 24"
```

| Branch | Purpose | Status |
|---|---|---|
| `bug-fix-typo` | Applied footer year fix | ✅ Merged to main |
| `bug-fix-revert` | Safely reverted the fix | ✅ Merged to main |
| `main` | Production branch | ✅ Clean + up to date |

---

## 🧠 Concepts Demonstrated

| Concept | What Was Done |
|---|---|
| **Forking** | Forked IBM's official course repository |
| **Cloning** | Pulled fork to local Ubuntu environment |
| **Remote configuration** | Configured both `origin` (fork) and `upstream` (IBM) |
| **Feature branching** | Used `bug-fix-typo` and `bug-fix-revert` branches |
| **Staging & committing** | Precise commits with descriptive messages |
| **Merging** | Merged both feature branches into `main` |
| **Safe reverting** | `git revert HEAD --no-edit` — history preserved |
| **Upstream tracking** | `git push --set-upstream origin bug-fix-revert` |
| **Pull Requests** | PR from fork to IBM upstream repository |

---

## 🔑 Key Takeaway

> Version control is not just about saving code — it's about **communicating intent, enabling safe collaboration, and protecting production systems from uncontrolled change.**
>
> This workflow mirrors how professional data engineering teams manage pipeline code, Apache Airflow DAG files, dbt models, and infrastructure-as-code across distributed remote teams.

---

## 🗂️ Repository Structure

```
IBM-Git-Github-workflow/
│
├── README.md            ← Project overview and workflow documentation
└── git-workflow.md      ← Raw command reference from the terminal session
```

---

## 🚀 Part of a Larger Journey

This project is **Step 1** of the **KData Data Engineering Portfolio** — a 12-week, project-driven learning path targeting production-grade data engineering across Python, SQL, PostgreSQL, Apache Airflow, Kafka, Apache Spark, dbt, Azure, AWS, Databricks, and Snowflake.

Follow the journey: [LinkedIn](https://www.linkedin.com/in//collins-kimuya)

---

## 📬 Contact

**Kyalo Kimuya**
Data Engineering Student | Data-Holic
📧 kyalokimuya@gmail.com
🐙 [github.com/kimuya-DE](https://github.com/kimuya-DE)

---

*Forked from IBM. Built by hand on Ubuntu. Documented for production.*
