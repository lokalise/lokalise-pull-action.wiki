# Authorization/Authentication

## Bad credentials when creating/updating PR

**Typical symptom:**

```
Failed to create or update pull request: Bad credentials
Commit created but no PR exists (unexpected).
Error: Process completed with exit code 1.
```

**Most likely cause:**

You’re using a custom personal access token (`custom_github_token` input) that is either:

- missing required permissions, or
- passed incorrectly from your secrets.

**How to fix:**

- Make sure your PAT is configured with read and write access to:
  + Contents
  + Pull requests
  + _For fine-grained tokens, these are separate resources in the repo permissions UI. For classic tokens, this usually means the repo scope._
- Store the token in your repo or org secrets, and pass it like this:

```yaml
custom_github_token: ${{ secrets.PAT }}
```

- Double-check that:
  + The PAT belongs to a user that has access to the target repo.
  + The PAT is not expired or revoked.
  + You didn’t accidentally paste extra spaces or quotes into the secret value.