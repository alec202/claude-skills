---
name: "push-new-skill"
description: Push a new skill (a SKILL.md file or a skill folder) into the alec202 GitHub skills repo using the alec202 SSH identity and author info, regardless of which GitHub account is currently signed in on this Mac. Use when the user types /push-new-skill, or asks to push, upload, publish, or commit a skill to their GitHub repo, and gives a file path or a skill folder.
---

# Push New Skill to GitHub

This skill commits a skill to the user's personal GitHub repo under a fixed identity. The user may run it while checked out into a different account, so the identity is set explicitly on every command. The global git config, the `gh` CLI login, and the default SSH agent identity are never used.

## Configuration

- `REPO_SSH_URL`: `git@github.com:alec202/claude-skills.git` (fixed; always use this URL)
- `SSH_KEY_PATH`: `~/.ssh/personal_account`
- `GIT_USER_NAME`: `alec202`
- `GIT_USER_EMAIL`: `alecmirambeau@gmail.com`
- `TARGET_DIR`: `skills`
- `DEFAULT_BRANCH`: `main`

Never print or store the contents of the private key. Only use its path.

## Input

The user gives either:
- a path to a `SKILL.md` file (the skill name is the `name:` field in its frontmatter), or
- a path to a skill folder containing `SKILL.md` (the folder name is the skill name).

Resolve the path to an absolute path. If it does not exist, say so and ask for the correct path. Do not search the disk for it.

Read the file and confirm the frontmatter has `name` and `description`. If either is missing, report that and stop.

## Steps

1. **Build the git environment for this run only.** Use the personal key explicitly and ignore the SSH agent and any other identities:

   ```bash
   export GIT_SSH_COMMAND="ssh -i ~/.ssh/personal_account -o IdentitiesOnly=yes -o IdentityAgent=none"
   ```

   Pass author info with `-c` on each commit, not with `git config`:

   ```bash
   git -c user.name="alec202" -c user.email="alecmirambeau@gmail.com" commit ...
   ```

   Never run `git config --global`, `git config user.*` in the repo, `gh auth`, or `gh repo` commands. Do not use HTTPS remotes, because a credential helper could supply a different account.

2. **Clone fresh into a temp directory.** Do not reuse an existing checkout, because it may be configured for another account:

   ```bash
   WORK=$(mktemp -d)
   git clone "$REPO_SSH_URL" "$WORK/repo"
   ```

   If the clone fails with a permission error, report the error and ask the user to confirm the key. Do not retry with a different key without asking.

3. **Copy the skill in.** Destination: `$WORK/repo/$TARGET_DIR/<skill-name>/`. If the destination already exists, show the user a diff against the new files and ask whether to overwrite. Do not overwrite silently.

4. **Commit as alec202.** Stage only the new skill folder:

   ```bash
   cd "$WORK/repo"
   git add "$TARGET_DIR/<skill-name>"
   git -c user.name="alec202" -c user.email="alecmirambeau@gmail.com" commit -m "Add <skill-name> skill"
   ```

5. **Check the author before pushing.** Run `git log -1 --format='%an <%ae>'`. It must print `alec202 <alecmirambeau@gmail.com>`. If it does not, stop and do not push.

6. **Push.** Use the same `GIT_SSH_COMMAND`:

   ```bash
   git push origin HEAD:$DEFAULT_BRANCH
   ```

   If the push is rejected because the remote has new commits, run `git pull --rebase` with the same environment and push again. Do not force-push.

7. **Clean up** the temp directory and report back.

## Reporting

Tell the user, in one or two sentences:
- which skill was pushed, and to which repo and branch
- the commit hash and the author shown in the log (`alec202 <alecmirambeau@gmail.com>`)

Include the GitHub URL for the folder: `https://github.com/alec202/claude-skills/tree/<branch>/skills/<skill-name>`.

## Notes

- Only push skills the user asked to publish. Do not push other repo files.
- If the user asks for a branch or pull request instead of a direct push, create a branch named `add-skill/<skill-name>`, push that branch, and tell the user to open the PR. Do not merge.
