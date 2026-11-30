# qlik.dev tutorial: move apps using third party tooling

This example repository demonstrates using GitHub Actions to version & deploy apps
from a source tenant to a target tenant.

Refer to
the [move apps between tenants with automations and GitHub actions](https://qlik.dev/manage/platform-operations/third-party/move-apps-between-tenants)
tutorial for more information.

## OAuth setup

This example uses two Qlik Cloud tenants in the same organization. Create an
[organization-level OAuth client](https://qlik.dev/authenticate/oauth/create/create-organization-level-oauth-client/)
in that organization. Verify that the client's bot can export the app from the
source tenant and import it into the target space.

In your GitHub repository, go to **Settings > Secrets and variables > Actions**.
Set the `OAUTH_ID` variable to the client ID and the `OAUTH_SECRET` secret to the
client secret. The workflow uses this pair to request a separate access token
from each tenant's `/oauth/token` endpoint. It uses the source token for export
and the target token for import.

If the tenants belong to different organizations, adapt the workflow to use
authorized credentials for each organization and keep the two token exchanges.

## GitHub Actions and Qlik Automate setup

Use the Platform Operations connection on the source tenant in the deployment
automation. Connect its GitHub blocks to the repository where it opens the
deployment pull request. If you're using a fork, enable Actions in the fork and
configure the repository variables and secrets there.

Create a separate return automation using the tutorial's **Triggered Automation**
snippet. In its **Start** block, set **Run Mode** to **Triggered**. Copy the
execution URL and the `X-Execution-Token` from that block. In **Settings >
Secrets and variables > Actions**, set `RETURN_AUTOMATION` as a repository variable
and `RETURN_AUTOMATION_TOKEN` as a repository secret. The execution URL must point
to the return automation. Using the deployment automation's URL can cause each
completed workflow to open another deployment pull request.

After a deployment, check that `newAppId` in the return automation's output
matches the app linked in the pull request comment.

> **Important:**
> It is your responsibility to ensure that your usage of GitHub and GitHub Actions
> adheres to GitHub terms and conditions of service. This is provided as an example
> of how you can leverage Qlik APIs and third-party tooling to build integrated
> CICD and release processes.
