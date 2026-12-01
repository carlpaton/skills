---
name: secrets
description: Set the repository secrets and variables that the workflows from deploy use, once per environment with a UAT_ or PROD_ prefix (no GitHub Environments, so it works on a private repo on a free plan). Reads the list from the workflows, fills values from read-only Azure lookups or the person's own terminal, and never shows a secret. Use after deploy, or when a secret or variable is missing or has been rotated.
argument-hint: [env]
---

# GitHub Actions: secrets and variables

Make the repo ready to run the workflows. Follow [../_shared/github-actions.md](../_shared/github-actions.md), especially its Rules: a secret value must never appear in a file, in chat, or in a command argument.

The values are repository secrets and variables, not GitHub Environments. Each name is set once per environment with a prefix: `UAT_<NAME>` and `PROD_<NAME>`. Never create environments.

## Steps

1. Check `gh auth status` and find the repo with `gh repo view --json nameWithOwner`. Stop with a clear message if `gh` is missing or not logged in. The `az` CLI is only needed for the lookups in step 4.
2. Build the list from the workflows in `.github/workflows/`: every `NAME` in `secrets[format('{0}_NAME', ...)]` and `vars[format('{0}_NAME', ...)]`. A setting added later by a `/gha:deploy` re-run is picked up here, as missing. Compare it to `docs/github-actions.md` and flag any difference. For each environment (the argument, else `uat` and `prod`, with prefix `UAT` or `PROD`), read what is already set with `gh secret list` and `gh variable list`. Show a table of prefixed name, kind and set or missing. Do not overwrite a name that is set unless the person says it is being rotated.
3. **Confirm** the plan. If `gh secret list` or `gh variable list` fails with 404 or 403, the person's account cannot manage secrets here. On a personal account's repo only the owner can, and collaborators cannot, whatever their role. Do not retry. Tell the person to ask the owner to do it, or to sign in as the owner (for example `gh auth login`), and give them the table of names to set in the repo's Settings, Secrets and variables, Actions page.
4. Fill the missing values, per name, always with the prefix:
   - **Variables** are not secret, so set them directly: `gh variable set UAT_ACR_SERVER --body <registry>.azurecr.io`. Look up the registry with `az acr show` when logged in, else derive it.
   - **ACR credentials** can be read from Azure without changing it, and piped straight in:

     ```
     az acr credential show -n <registry> --query username -o tsv | gh secret set UAT_ACR_USERNAME
     az acr credential show -n <registry> --query "passwords[0].value" -o tsv | gh secret set UAT_ACR_PASSWORD
     ```

     Use the same pipe form so the value never prints. Ask before running these, as they write a secret to GitHub.
   - **`AZURE_CREDENTIALS`** needs a service principal, the only thing this skill creates in Azure. Create exactly one per environment, and only when every check below passes. Stop at the first failure and report it, never work around it:
     1. **Right account.** Take the expected subscription id from the infra Terraform (`subscription_id`) or ask the person. Run `az account show --query id -o tsv` and require an exact match. If it differs, stop. Do not run `az account set`: tell the person which subscription is active and which was expected.
     2. **Resource group exists.** `az group show -n <prefix>-<service>-<env>-rg` must succeed. The skill never creates it.
     3. **Principal does not exist.** `az ad sp list --display-name <prefix>-<service>-<env>-github --query "[].appId" -o tsv` must print nothing. If it prints an id, do not create a second one and do not reset its credentials. Tell the person the principal already exists and that they must rotate it themselves (`az ad sp credential reset`) or delete it.
     4. **Not already set.** The secret `<UAT|PROD>_AZURE_CREDENTIALS` must be missing from step 2.

     Then show the exact command, the subscription and the scope, and ask before running it, as it writes to Azure and to GitHub. Run it with `set -o pipefail` so a failed `az` never sets an empty secret, and never capture or print its output:

     ```
     az ad sp create-for-rbac --name <prefix>-<service>-<env>-github --role contributor \
       --scopes /subscriptions/<subscription-id>/resourceGroups/<prefix>-<service>-<env>-rg \
       --sdk-auth | gh secret set UAT_AZURE_CREDENTIALS --repo <owner>/<repo>
     ```

     Scope it to the one resource group, never the subscription. For prod the secret is `PROD_AZURE_CREDENTIALS`. Afterwards run `az role assignment list --assignee <appId> --scope <resource group id> --query "[].roleDefinitionName" -o tsv` (find the `appId` with the `az ad sp list` from check 3) and report that `Contributor` is present. If the command fails with a permissions error (creating an app registration or assigning a role needs rights in Entra and on the resource group), do not retry: give the person the command to run themselves.
   - **Quoting.** Whether a value is stored with surrounding double quotes depends on how the workflow uses the secret, never on the value alone. Before setting any value that contains or may contain `;` (every connection string), search the workflows in `.github/workflows/` for every use of that name, following the `env:` name it is mapped to:

     | How the workflow uses it | Store the value |
     |--------------------------|-----------------|
     | unquoted in `environmentVariables`, `Key=$NAME` | wrapped in double quotes, `"..."`, so the shell does not cut it at the first `;` |
     | quoted in `environmentVariables`, `Key="$NAME"` | raw, because quoting in both places gives `""value""` and cuts it again |
     | any other way, such as `"$NAME"` in a `run:` step (including `az containerapp secret set` for a `secretref:`) or an action input | raw, because quotes inside the value would become part of it |

     A `Key=secretref:<name>` pair does not itself use the GitHub secret: look for the step that creates the Container App secret. If the uses need different formats, or you cannot tell how it is used, do not set it: show the lines and ask. Keys and passwords without a `;` are stored raw. Quotes that are part of a connection string's own syntax, such as around a password inside it, are kept as they are. Values with spaces are not supported inline in `environmentVariables`, so if an inline value has them, say so and do not set it.

     To store a value from Azure wrapped in quotes, use `printf '"%s"'`, with `set -o pipefail` and a non-empty check so a failed lookup never sets an empty secret, and never print the value:

     ```
     set -o pipefail
     cs=$(az storage account show-connection-string -g <rg> -n <account> --query connectionString -o tsv) && [ -n "$cs" ] \
       && printf '"%s"' "$cs" | gh secret set UAT_<NAME> --repo <owner>/<repo>; unset cs
     ```

     For a raw value use the same command with `printf '%s'`. When the person types the value themselves, tell them whether to include the surrounding double quotes. A secret's value cannot be read back, so for one that is already set, say which format the workflow expects and do not claim it is correct.
   - **App settings** (connection strings, keys): ask where each comes from. If it comes from Azure and the lookup is read-only, offer the pipe form. Otherwise tell the person to run `gh secret set UAT_<NAME> --repo <owner>/<repo>`, which prompts for the value. Never ask them to paste a secret into the chat.
5. Re-list what is set and report: what was set, what the person still has to do themselves, and anything flagged. Remind them that a PR now deploys to UAT and a merge to prod, that the prod secrets are repository level so any workflow in the repo can read them, and that branch protection on `main` is the gate.

## Notes

- Rotating a value is the same command again, with the person's say-so.
- This skill never deletes secrets or service principals, never resets a service principal's credentials, and never creates GitHub Environments. The only Azure resource it creates is the deploy service principal, under the checks above.
