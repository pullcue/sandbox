# sandbox

Test pull requests for developing Pull Cue. Nothing here matters: open, merge and close PRs freely.

`main` needs one approving review and the `required` check to merge.

To make a check fail, add one of these files in a PR:

| File | Fails | Use it to test |
|---|---|---|
| `FAIL_REQUIRED` | The `required` job of `ci` | A required check failing. The PR cannot merge while it exists |
| `FAIL_OPTIONAL` | The `optional` job of `ci` | A check that is not required failing |
| `FAIL_AFTER_MERGE` | The `deploy` job of `post-merge`, which runs only on `main` | A workflow failing after the PR merges |

Remove `FAIL_AFTER_MERGE` again in a later PR, or every later merge fails too.

To approve a PR without a second person, run the `approve` workflow, which approves as `github-actions[bot]`:

```
gh workflow run approve.yml -R pullcue/sandbox -f pr=<number>
```
