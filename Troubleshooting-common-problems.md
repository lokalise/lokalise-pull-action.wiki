# Authorization/Authentication

## "Forbidden" when downloading translations

**Typical symptom:**

```
Starting download from Lokalise
Error: download failed: fetch bundle: request (attempt 1): Forbidden
Error: lokalise_download script failed with exit code 1
```

**Most likely cause:**

Your Lokalise `project_id` input is empty, malformed, or passed incorrectly (for example, a wrong secret/reference, missing quotes, or an unintended newline).

**How to fix:**

- Verify that your Lokalise project ID is correct and contains no typos, spaces, or hidden characters. You can find the ID in the [project settings](https://docs.lokalise.com/en/articles/2136085-project-settings#general).
- Make sure you’re passing the project ID through secrets/variables correctly.
- If you're using [Lokalise branching](https://docs.lokalise.com/en/articles/3391861-project-branching), the branch name must be appended using the `PROJECT_ID:BRANCH` format:

```yaml
project_id: "123.abc:develop"
```

## "Invalid X-Api-Token header" when downloading translations

**Typical symptom:**

```
Starting download from Lokalise
Error: download failed: fetch bundle: request (attempt 1): Invalid `X-Api-Token` header
Error: lokalise_download script failed with exit code 1
```

**Most likely cause:**

Your [Lokalise API token](https://docs.lokalise.com/en/articles/1929556-api-and-ota-tokens#h_53740da0eb) passed via the `api_token` input is either:

- missing required permissions,
- passed incorrectly from your secrets,
- expired or revoked.

**How to fix:**

- Make sure your Lokalise API token has at least **read** permissions.
- API tokens are **per-user**, so verify that the user who generated this token has the required [project permissions](https://docs.lokalise.com/en/articles/1400623-contributors#h_afc74009aa). They must have at least **Download files** permission.
- Store the token in repo/org secrets and pass it like this:

```yaml
api_token: ${{ secrets.LOKALISE_API_TOKEN }}
```

- Double-check that:
  + The token belongs to a contributor that has access to the target Lokalise project.
  + The token is not revoked.
  + You're not passing an OTA token by mistake. OTA token are used for a different feature and they're created in the Lokalise project settings. API tokens are created under the personal profile.
  + You didn’t accidentally paste extra spaces or quotes into the secret value.

## "Bad credentials" when creating/updating PR

**Typical symptom:**

```
Failed to create or update pull request: Bad credentials
Commit created but no PR exists (unexpected).
Error: Process completed with exit code 1.
```

**Most likely cause:**

You’re using a custom personal access token (`custom_github_token` input) that is either:

- missing required permissions,
- passed incorrectly from your secrets,
- expired or has been revoked

**How to fix:**

- Make sure your PAT is configured with read and write access to: Contents and Pull requests within your repo.
  + _For fine-grained tokens, these are separate resources in the repo permissions UI. For classic tokens, this usually means the repo scope._
- Store the token in your repo or org secrets, and pass it like this:

```yaml
custom_github_token: ${{ secrets.PAT }}
```

- Double-check that:
  + The PAT belongs to a user that has access to the target repo.
  + The PAT is not expired or revoked.
  + You didn’t accidentally paste extra spaces or quotes into the secret value.