# Version Control Guidelines

**Liminal Arcane — Technical Standards**

> This document defines the branching strategy, commit standards, and pull request workflow for all Liminal Arcane repositories.

---

## First Time Setup

After cloning any Liminal Arcane repository, run this **one command** in your terminal before doing anything else:

```bash
git config core.hooksPath hooks
```

**Using GitHub Desktop?**
1. Open the repository in GitHub Desktop
2. Click **Repository** in the top menu → **Open in Terminal**
3. Paste the command above and press Enter

This installs the project's git hooks, which protect the repository from common Unity mistakes that can be painful to undo. If you skip this step, the hooks won't run.

---

## Branching Strategy

We use a `main` + feature branch model.

```
main  ←  always stable, always deployable
  └── feature/inventory-system
  └── bugfix/resolve-null-reference
  └── refactor/player-controller-cleanup
  └── chore/update-packages
```

**Main branch rules:**
- No direct commits to `main`
- All changes come in through pull requests
- `main` should always build and run without errors

**Creating a branch:**

```bash
git checkout main
git pull
git checkout -b feature/your-branch-name
```

**In GitHub Desktop:**
1. Make sure you are on `main` and click **Fetch origin**
2. Click **Current Branch** → **New Branch**
3. Name it with the appropriate prefix and create from `main`

---

## Commit Messages

Use the Conventional Commits format. Keep messages short and specific — describe what changed and why if it isn't obvious.

| Prefix | Use for |
|---|---|
| `feat:` | New feature or mechanic |
| `fix:` | Bug fix |
| `refactor:` | Code restructure with no behavior change |
| `chore:` | Package updates, file cleanup, tooling |
| `docs:` | README, comments, documentation only |
| `test:` | Adding or updating tests |
| `art:` | Art asset additions or updates |
| `audio:` | Audio asset additions or updates |

**Examples:**
```
feat: add inventory system with drag and drop
fix: resolve null reference on scene reload
chore: update Unity version to 6.1
art: add idle and walk animations for goblin enemy
refactor: split PlayerController into movement and combat classes
```

---

## Pull Requests

Before opening a PR:
- Make sure your branch is up to date with `main`
- Test your changes locally — project should build and run
- Keep PRs focused — one feature or fix per PR when possible

**Opening a PR:**

```bash
git push origin feature/your-branch-name
```

Then open GitHub and create a pull request targeting `main`. In GitHub Desktop, click **Publish Branch**, then **Create Pull Request**.

**PR description should include:**
- What was changed and why
- Any known issues or edge cases
- Screenshots or GIFs for visual changes where relevant

---

## Syncing With Main

Pull updates from `main` regularly to avoid large merge conflicts later.

```bash
git fetch origin
git rebase origin/main
```

**In GitHub Desktop:**
1. Switch to your feature branch
2. Click **Branch** → **Update from main**
3. Resolve any conflicts if they appear

---

## Unity-Specific Rules

### Meta files — critical

Every asset in Unity has a `.meta` file that stores its GUID and import settings. These must always be committed alongside their asset.

- **Never delete assets directly in Windows Explorer or Finder.** Always delete through Unity's Project window. Deleting outside Unity orphans the `.meta` file and breaks all references to that asset in scenes and scripts.
- If you see untracked `.meta` files with no corresponding asset, do not ignore them — investigate before committing.

### Merge conflicts in Unity files

Unity's `.unity` scene files and `.prefab` files are YAML and merge poorly. To minimize conflicts:
- Avoid multiple people working in the same scene simultaneously
- Use prefabs as the unit of collaboration — work in prefabs, not directly in shared scenes
- If a merge conflict occurs in a scene file, use Unity's Smart Merge tool rather than resolving it manually in a text editor

### .gitignore

The project `.gitignore` excludes `Library/`, `Temp/`, `Logs/`, `obj/`, and build output folders. Never force-add files from these directories — they are machine-generated and should not be in version control.

### Unity version

Always match the Unity version listed in `ProjectSettings/ProjectVersion.txt`. Opening a project in a different version can silently upgrade assets and cause unexpected changes. Check before opening a project you've just cloned.

### Testing

- Test your feature in Play Mode before pushing
- If you're working on a system that affects other systems (inventory, save/load, audio), test those interactions too
- Use `Scenes/Testing/` for scratch scenes — do not use main level scenes for testing

---

*Liminal Arcane — Internal Documentation — v1.0*
