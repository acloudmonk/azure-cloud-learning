# Git and GitHub workflow

Clone the repository into a parent directory on a new machine, then open that checkout in your editor. For a private repository, sign in with an account that has access. Grant collaborators access through GitHub settings and give each person the permissions they need. [GitHub cloning guide](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

```powershell
git clone https://github.com/acloudmonk/azure-cloud-learning.git
Set-Location azure-cloud-learning
```

## Make one small change at a time

1. Run `git switch main` and `git pull --ff-only`, then create a descriptive branch with `git switch -c lab/week-01-cloud-concepts`.
2. If you want to share your study notes, save them to `notes/week-01-cloud-concepts.md`. Use fictional examples and keep raw output in the ignored `artifacts/` directory.
3. Run `git status --short`, stage the intended file with `git add -- notes/week-01-cloud-concepts.md`, then review `git diff --cached` and `git diff --cached --check`. Confirm the content and filenames are safe to share.
4. Run `git commit -m "Document week 1 Azure cloud concepts"` and `git push -u origin lab/week-01-cloud-concepts`.
5. Open a pull request into `main`. Describe what you learned, what you verified, and any cleanup you completed. Review the diff before merging, then delete the feature branch. [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)

## Keep sensitive data out of Git

- Keep passwords, tokens, Azure storage keys, SAS URLs, connection strings, private keys, and Terraform state out of commits, PRs, and screenshots. Remove real tenant and subscription IDs, personal details, and internal resource names from examples and notes. Use placeholders or synthetic data.
- Keep local settings and real deployment parameters in ignored files. Use `git check-ignore -v -- <path>` when adding an ignore rule. `.gitignore` applies to untracked files. Review staged contents before every commit, including documentation and screenshots.
- Enable secret scanning and push protection where the repository plan supports them. Keep `main` protected with a PR requirement and disable force pushes where GitHub rulesets are available. [Push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection) · [GitHub rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
- If you stage a secret, unstage the file with `git restore --staged -- <path>` and move the sensitive content to an ignored location. If a secret reaches a commit, revoke or rotate it immediately and remove it from all affected history before pushing again. If it was already pushed, coordinate history cleanup with collaborators. [GitHub sensitive-data removal guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
