# 🚀 gclone — Multi-Account Git Manager (GitHub + GitLab)

`gclone` is a powerful Bash script that simplifies working with multiple Git accounts across **GitHub** and **GitLab** on the same machine.

It automates cloning, forking, mirroring, identity handling, and project organization — all in one command.

---

## ✨ Features

- 🔐 Multi-account support (GitHub + GitLab)
- 📦 Automatic directory organization per account
- 🍴 Fork repositories (GitHub & GitLab)
- 🔁 Mirror repositories (GitHub → GitLab)
- 👤 Automatic Git identity configuration per project
- 🌐 Choose visibility (public/private) for GitLab projects
- 🧠 Smart branch detection (`main`, `master`, etc.)
- ⏳ Waits for forks to be ready before cloning
- 💻 Opens projects automatically in VSCodium

---

## 📁 Project Structure

Repositories are automatically organized into:

```
/home/gus/Documents/projects/
├── imgustavo   (GitHub personal)
├── gustavo-x   (GitHub secondary)
├── facu        (GitHub academic)
└── gitlab      (GitLab projects)
```

---

## ⚙️ Requirements

Make sure you have:

- `git`
- `curl`
- `jq`
- SSH keys configured for GitHub and GitLab
- VSCodium (optional but recommended)

---

## 🔐 Credentials Setup

Create a file:

```bash
nano ~/.gitcreds
```

Example:

```bash
# GitHub accounts
GITHUB_USER_PERSONAL=imgustavo
GITHUB_TOKEN_PERSONAL=ghp_xxx

GITHUB_USER_WORK=gustavo-x
GITHUB_TOKEN_WORK=ghp_xxx

GITHUB_USER_FACU=facu-user
GITHUB_TOKEN_FACU=ghp_xxx

# GitLab
GITLAB_USER=your_gitlab_user
GITLAB_TOKEN=glpat_xxx
```

---

## 🔑 SSH Config Example

```bash
nano ~/.ssh/config
```

```bash
Host github-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/github_personal

Host github-personal2
  HostName github.com
  User git
  IdentityFile ~/.ssh/github_personal2

Host github-facu
  HostName github.com
  User git
  IdentityFile ~/.ssh/github_facu

Host gitlab
  HostName gitlab.com
  User git
  IdentityFile ~/.ssh/gitlab
```

---

## 🚀 Usage

### 📦 Clone a repository

```bash
gclone personal username/repo
```

Or let it auto-detect:

```bash
gclone username/repo
```

---

### 🍴 Fork a repository

```bash
gclone fork username/repo
```

You will be prompted to choose:

```
1) personal
2) personal2
3) facu
4) gitlab
```

#### GitHub

- Creates a fork using API
- Waits until available
- Clones your fork
- Adds `upstream`

#### GitLab

- Creates fork (always private initially)
- Automatically updates visibility (public/private)
- Clones your fork

---

### 🔁 Mirror GitHub → GitLab

```bash
gclone mirror username/repo
```

What it does:

1. Clones from GitHub
2. Creates a new repo on GitLab
3. Lets you choose visibility
4. Pushes the repository
5. Detects the correct default branch automatically

---

## 🧠 How Identity Works

Each project gets its own Git identity:

```bash
git config user.name
git config user.email
```

This means:

- No account conflicts
- Clean commit history
- Fully isolated environments per repo

---

## 💻 Editor Integration

After cloning, the project opens automatically in:

👉 VSCodium (preferred)
👉 Falls back to VS Code if not available

---

## ⚠️ Notes

- GitLab forks are always created as **private first**, then updated via API
- Mirror mode creates a **new independent repo** (not a fork)
- Requires valid API tokens for automation

---

## 🧪 Examples

```bash
# Clone
gclone personal2 user/project

# Fork (GitHub or GitLab)
gclone fork user/project

# Mirror GitHub repo to GitLab
gclone mirror user/project
```

---

## 🔥 Why Use gclone?

Managing multiple Git identities manually is painful:

- Wrong commits under wrong account ❌
- Mixed SSH keys ❌
- Disorganized projects ❌

`gclone` solves all of that:

✔ clean separation
✔ automation
✔ speed
✔ scalability

---

## 📌 Future Improvements

- Detect existing forks automatically
- Prevent duplicate repositories
- Sync GitHub ↔ GitLab
- Custom repo naming
- Group/namespace support for GitLab

---

## 🧑‍💻 Author

Built for developers who manage multiple identities and want a clean, automated workflow.

---

## ⭐ Contribute

Feel free to fork, improve, and share!
