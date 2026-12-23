# Git Commands for Member 4 – Database & Reporting Developer

**Your branch:** `database-reporting`  |  **Your folder:** `database/`

> **Note:** the folder is `database/`, but the branch is `database-reporting`. They are different names.

All four members follow the same steps. Only the branch, folder and test command change. Run the commands from the main folder of the repository, `EH27-WebSec-Auditor`.

## Golden rules

1. Never push directly to `main`. Use a Pull Request.
2. Work on your own branch, in your own folder.
3. Commit your work before you switch branches or merge.
4. Never commit `.env`, passwords, API keys or tokens.
5. Do not use `git push --force`, `git reset --hard` or `git clean`. They can permanently remove work.
6. If a command gives an error you do not understand, stop and ask the team.

## Branches

| Branch | Owner | Contains |
|---|---|---|
| `main` | All four members, protected | Approved and tested work only |
| `frontend` | Member 1 | `frontend/` |
| `backend` | Member 2 | `backend/` |
| `security-scanner` | Member 3 | `security-scanner/` |
| `database-reporting` | Member 4 | `database/` |

## Five words to know

| Command | What it does | Changes your files? | Changes GitHub? |
|---|---|---|---|
| `git fetch` | Downloads news about remote changes, but does not apply them | No | No |
| `git pull` | Fetches, then applies the changes to your current branch | Yes | No |
| `git merge` | Joins another branch into your current branch | Yes | No |
| `git commit` | Saves staged changes in your local history | No | No |
| `git push` | Sends your local commits to GitHub | No | Yes |

## First time only

Copy the repository to your computer. Replace `<repository-url>` with the address from the green **Code** button on GitHub.

```bash
git clone <repository-url>
cd EH27-WebSec-Auditor
git config user.name "Your Name"
git config user.email "your-github-email@example.com"
git fetch origin
git branch -r
```

`git branch -r` lists the branches on GitHub. Then use **one** of these options.

**If `origin/database-reporting` is in the list:**

```bash
git switch database-reporting
```

**If it is not in the list,** create it from `main` and send it to GitHub:

```bash
git switch main
git pull --ff-only origin main
git switch -c database-reporting
git push -u origin database-reporting
```

`-c` creates a branch. `-u` connects your local branch to the one on GitHub, so later you can type only `git push`.

## A. Before starting work

**1. Check your branch and files.**

```bash
git branch --show-current
git status
```

The first command prints the branch you are on. The second shows unfinished changes. If it does not say "nothing to commit, working tree clean", commit your work first (Section C).

**2. Get the latest news from GitHub.**

```bash
git fetch origin
```

**3. Update your local `main`.**

```bash
git switch main
git pull --ff-only origin main
```

`--ff-only` updates `main` only when it is safe and simple. If it fails, you may have committed to `main` by mistake. Stop and ask the team.

**4. Switch to your branch and update it.**

```bash
git switch database-reporting
git pull --ff-only origin database-reporting
git merge main
```

The second command gets your own branch from GitHub, which matters if you use two computers. The third brings approved work from `main` into your branch. If Git opens a text editor for a merge message, save and close it. If there is a conflict, go to Section D.

**5. Send the updated branch to GitHub.**

```bash
git push
```

## B. During development

**See which files changed:**

```bash
git status
```

**See the exact changes that are not staged:**

```bash
git diff
```

Press `q` to leave a long view.

**Stage only the files that belong to this task:**

```bash
git add database/README.md
```

Staging means choosing what goes into the next commit. Name each file. Avoid `git add .`, because it can include secrets and unwanted files.

**Review what is staged:**

```bash
git diff --staged
```

**Unstage a file without losing its changes:**

```bash
git restore --staged database/README.md
```

Do not leave out `--staged`. Without it, the command throws away your unsaved changes in that file.

Commit small, finished pieces of work. Do not wait until the end of the week.

## C. After completing work

**1. Run your tests.** Run the database and report tests. The test command will be written in `database/README.md` when tests exist. Use a development database that contains no real personal data.

**2. Check for secrets.**

```bash
git status
git ls-files "*.env"
git check-ignore -v .env
```

- `git ls-files "*.env"` must print nothing. If it prints a file, that secret file is being tracked.
- `git check-ignore -v .env` should print the ignore rule. If it prints nothing, `.env` is not protected yet. Tell Member 2.

**3. Check for unnecessary files.** Do not stage `node_modules/`, `.venv/`, `__pycache__/`, `dist/`, database files, ZAP session files or personal documents.

**4. Review your changes.**

```bash
git diff
```

**5. Stage the relevant files.**

```bash
git add database/README.md
git diff --staged
git grep --cached -n -i -E "password|secret|token|api_key" -- database
```

The last command searches tracked and staged files in your folder. Field names and documentation are normal results. A real password or key is not. If you find one, remove it before you commit.

**6. Commit with a clear message.**

```bash
git commit -m "Add findings table model"
```

| Good messages | Poor messages |
|---|---|
| Add findings table model | update |
| Save findings in one transaction | changes done |
| Fix risk order in PDF report | final final |

**7. Push to your branch.**

```bash
git branch --show-current
git push
```

The first command must print `database-reporting`. If GitHub rejects the push because it has newer work, run `git pull --no-rebase origin database-reporting`, test again and push again.

> **If a secret was pushed:** tell the team at once and change that password or key. Deleting it in a new commit is not enough, because the old version stays in the history.

## D. Before merging

**1. Update your branch with the latest `main`, then test.**

```bash
git fetch origin
git switch main
git pull --ff-only origin main
git switch database-reporting
git merge main
```

Run your tests again, then push:

```bash
git push
```

**2. Create a Pull Request on GitHub.**

1. Open the repository and choose **Pull requests > New pull request**.
2. Set **base** to `main` and **compare** to `database-reporting`.
3. Check the changed files and choose **Create pull request**.

**3. Write a useful description.** Copy this:

```text
What changed:
Why:
Phase and handover ID:
How I tested it:
Contract changed (Yes / No):
Effect on other modules:
Screenshots (secrets hidden):
```

**4. Request a review.** At least one other member must review every change. If the shared contract changes, all four members must approve.

**5. Respond to feedback.** Make the change on `database-reporting`, then commit and push. The Pull Request updates automatically.

```bash
git add database/README.md
git commit -m "Address review comments"
git push
```

**6. Resolve merge conflicts.** A conflict means that two people changed the same lines. Git marks them like this:

```text
<<<<<<< HEAD
your version
=======
version from main
>>>>>>> main
```

1. Run `git status` to see the files with conflicts.
2. Open each file. Discuss it with the member who wrote the other version.
3. Keep the correct text and delete the three marker lines.
4. Test the result.
5. Stage the fixed files, then finish the merge:

```bash
git add database/README.md
git commit -m "Merge main into database-reporting"
git push
```

To cancel the merge and return to the state before it started:

```bash
git merge --abort
```

**7. Merge only after approval and checks.**

- [ ] Another member approved it. All four approved it if the contract changed.
- [ ] Tests pass.
- [ ] There are no conflicts or secrets.
- [ ] Documentation and status are updated.

On GitHub, choose **Create a merge commit**. Do not choose **Squash and merge** or **Rebase and merge**. We keep using the same branches, and those two options can cause the same conflicts to return. Do not delete the branch after merging.

**Recommended repository setting:** **Proposed – Team Approval Required**. Protect `main` on GitHub, so that it requires a Pull Request and one approval.

## E. After another member merges changes

**1. Update `main` and your branch.** Commit your own work first.

```bash
git fetch origin
git switch main
git pull --ff-only origin main
git switch database-reporting
git merge main
```

**2. See what changed recently.**

```bash
git log --oneline -10 main
```

This lists the last ten commits on `main`. Press `q` to leave.

**3. Check whether it affects you.** Look for: changes to finding fields, status values, storage function names or report data. Also check whether Section 5 of `RESPONSIBILITIES.md` changed.

**4. Test again and push.** Run the tests from Section C.

```bash
git push
```

A merge without conflicts does not prove that the modules work together. Always test.

## Quick daily version

```bash
git status
git fetch origin
git switch main
git pull --ff-only origin main
git switch database-reporting
git pull --ff-only origin database-reporting
git merge main
```

Work, test and check for secrets. Then:

```bash
git add database/README.md
git diff --staged
git commit -m "Save findings in one transaction"
git push
```
