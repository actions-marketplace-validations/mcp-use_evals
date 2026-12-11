<img src="https://manufact.com/branding/app-icon-dark.svg" alt="Manufact" width="64" height="64">

# Manufact Evals

Run your Manufact eval suites against your MCP server in GitHub Actions, and fail the job when a suite fails.

Each eval suite gives a task to one or more AI clients connected to your server, checks the tools they call, and has a judge score the answer. This action starts the suites you pick, waits for the results, and reports them in the job log, the job summary and the pull request.

## Before you start

1. **Create a Manufact account.** [Sign up at manufact.com](https://manufact.com/signup).
2. **Deploy or connect your MCP server.** [Deploy it from GitHub](https://docs.manufact.com/dashboard/quickstart), or [connect a server you host elsewhere](https://docs.manufact.com/dashboard/connect-existing-server). Note its [server ID](#find-your-server-id).
3. **Create eval suites.** Create them in the server's **Testing** tab, or [keep them in the repository](#keep-suites-in-the-repository) as YAML files.
4. **Create an API key or CI token** for the workflow:
   - **Manufact-hosted servers:** in the organization that owns the server, open **API Keys** and click **Create key** ([how to create an API key](https://docs.manufact.com/dashboard/api-keys)).
   - **Servers connected by URL:** open the server's **Overview**, follow **Run evals in CI/CD**, and copy the server's **CI token**.
5. **Store it as a repository secret.** In your GitHub repository, go to **Settings > Secrets and variables > Actions** and add it as `MANUFACT_API_KEY`.

The server's **Overview > Run evals in CI/CD** also gives you a workflow to copy.

## Usage

```yaml
name: Evals

on:
  push:
    branches: [main]
  schedule:
    - cron: "0 6 * * *" # every day at 06:00 UTC
  workflow_dispatch:

concurrency:
  group: manufact-evals
  cancel-in-progress: true

jobs:
  evals:
    runs-on: ubuntu-latest
    steps:
      - uses: mcp-use/evals@v1
        with:
          api-key: ${{ secrets.MANUFACT_API_KEY }}
          server: e3b0c442-98fc-4c14-9afb-f4c8996fb924
```

This runs every enabled suite of the server and fails the job if any suite fails. The `concurrency` group cancels a workflow run still in progress when a newer one starts, and cancelling the job cancels the eval runs it started. A schedule catches regressions from model or client changes even when your code didn't change.

Evals run against your server's **production** deployment, and the action has no branch input. Run the action after production has deployed: if your deploy runs in the same workflow, put this step after it, and if it deploys in another workflow, trigger this one with [`workflow_run`](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#workflow_run) and check that the deploy succeeded. On a pull request, the results describe production, not the pull request's changes.

### Run some suites

List suites in `suites`, one per line, each by its slug or UUID:

```yaml
      - uses: mcp-use/evals@v1
        with:
          api-key: ${{ secrets.MANUFACT_API_KEY }}
          server: e3b0c442-98fc-4c14-9afb-f4c8996fb924
          suites: |
            rome-weather
            4c7a2e19-5b3d-4f80-a6e1-9d2b7c8f0e35
```

A suite's slug is the `id` in its suite file (`npx --yes @mcp-use/cli evals list` shows it too), and its UUID is in its dashboard URL, after `/evals/suites/`. Suite names aren't unique, so the action doesn't take them, and a path to a suite file doesn't select a suite either. Leave `suites` empty to run every enabled suite.

### Keep suites in the repository

You can write suites as YAML files in an `evals/` folder of your repository. Each file defines one suite:

```yaml
# evals/rome-weather.yaml
id: rome-weather             # required; the suite's slug (or UUID)
name: Rome weather           # required; the display name
task: What's the weather in Rome right now?    # required; what the agent is asked
judge: States the current temperature in Rome.  # passing criteria
threshold: 0.7               # 0 to 1 (default: 0.7)
required-tools:              # each needs its own successful call, in any order
  - name: get_weather
    args:
      city: { contains: rome }
disallowed-tools:            # tools the agent must not call
  - delete_city
clients:                     # required; at least one client
  manufact-inspector: { models: [openai/gpt-5] }
  claude-code: { model: anthropic/claude-sonnet-5.5 }
enabled: true                # false leaves the suite out when every suite runs
```

- A slug in `id` updates the suite with that slug, or creates one. A file is the suite's whole definition: pushing it resets every field it leaves out to its default.
- Deleting a file doesn't delete its suite. Delete it with `mcp-use evals rm <suite>`.
- The [CLI reference](https://docs.mcp-use.com/v2/typescript/api-reference/cli-reference#evals-commands) lists every key, the clients and the argument checks.

If you already built suites in the dashboard, export them instead of rewriting them. `evals export` writes a suite as a file that `evals push` accepts, and with a directory as `--out` it writes `<slug>.yaml` there:

```bash
npx --yes @mcp-use/cli evals list                                # find your suites' slugs
npx --yes @mcp-use/cli evals export rome-weather --out evals/    # pass a slug or UUID
```

Both need `MANUFACT_TOKEN` (your API key) and `MANUFACT_SERVER` (your [server ID](#find-your-server-id)) in the environment. A suite in the [old multi-turn format](#old-multi-turn-suites) can't be exported until you migrate it.

The action doesn't read the files. Push them before running the suites, so the suites on Manufact Cloud match the default branch:

```yaml
    steps:
      - uses: actions/checkout@v4
      - name: Push eval suites
        run: npx --yes @mcp-use/cli evals push evals/
        env:
          MANUFACT_TOKEN: ${{ secrets.MANUFACT_API_KEY }}
          MANUFACT_SERVER: e3b0c442-98fc-4c14-9afb-f4c8996fb924
      - uses: mcp-use/evals@v1
        with:
          api-key: ${{ secrets.MANUFACT_API_KEY }}
          server: e3b0c442-98fc-4c14-9afb-f4c8996fb924
```

Push only from your default branch. A push replaces the suite on Manufact Cloud for everyone, so pushing from a pull request would change the suites before the change is reviewed.

### Old multi-turn suites

Older suites could have follow-up turns: extra user messages after the task, each with its own tool checks. That format is deprecated. These suites still run, and the action warns about each one with the command that migrates it:

```bash
npx --yes @mcp-use/cli evals migrate --dry-run         # list the suites that would be migrated
npx --yes @mcp-use/cli evals migrate                   # migrate every suite still in the old format
npx --yes @mcp-use/cli evals migrate rome-weather      # migrate only the suites you name
```

Migrating joins the task and its follow-up turns into one task, and moves every turn's tool checks into the required tools. You can also migrate a suite from its edit page in the dashboard. See [Migrate multi-turn suites](https://docs.manufact.com/dashboard/testing#migrate-multi-turn-suites).

### Run as different accounts

By default the suites sign in with the server's own profile. Set `profile` to sign in with another [profile](https://docs.manufact.com/dashboard/profiles) of the server's organization, for example to run the same suites as a free-tier and a paid-tier test user:

```yaml
jobs:
  evals:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        profile:
          - 6f1c2a7e-0b5d-4e8a-9c3f-2d4b6a8e1f90 # free tier
          - 0b8e4c21-7d3a-4f6e-a1c9-5e2f8d7b3a64 # paid tier
    steps:
      - uses: mcp-use/evals@v1
        with:
          api-key: ${{ secrets.MANUFACT_API_KEY }}
          server: e3b0c442-98fc-4c14-9afb-f4c8996fb924
          profile: ${{ matrix.profile }}
```

- The profile must belong to the server's organization and be usable by the API key's owner: an **Organization** profile, or a **Me** (personal) profile of the member who created the key. Another member's personal profile is refused, so share it with the organization first.
- With a profile, every execution signs in, even when the server accepts anonymous calls.
- Native apps, and chatgpt.com or claude.ai when the suite runs the plugin lifecycle, sign in with the suite's test account, so a profile can't apply to them. Manufact Cloud refuses the run and the step fails.
- If Manufact Cloud doesn't apply the profile, the CLI cancels the run and the step fails, so results never come from the wrong account.

### Use the result in later steps

```yaml
      - id: evals
        uses: mcp-use/evals@v1
        with:
          api-key: ${{ secrets.MANUFACT_API_KEY }}
          server: e3b0c442-98fc-4c14-9afb-f4c8996fb924
          fail-on: none
      - if: steps.evals.outputs.passed == 'false'
        run: echo "${{ steps.evals.outputs.failed-count }} suites failed"
```

## Find your server ID

Open your server in the Manufact dashboard. The server ID is the UUID after `/servers/` in the URL:

```
https://manufact.com/cloud/<org>/servers/e3b0c442-98fc-4c14-9afb-f4c8996fb924/overview
                                         └─────────── server ID ────────────┘
```

`npx --yes @mcp-use/cli servers list` prints it too. The server ID isn't a secret, so you can put it in the workflow file, or in a repository variable such as `vars.MANUFACT_SERVER`.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `api-key` | | Required. Manufact API key, scoped to the server's organization, or the server's CI token. Store it as a secret. See [Before you start](#before-you-start). |
| `server` | | Required. Server ID: the UUID in the server's dashboard URL. See [Find your server ID](#find-your-server-id). |
| `suites` | every enabled suite | Suites to run, one per line, each by its slug or UUID. |
| `profile` | the server's own | ID of a profile of the server's organization to sign in with instead, to run the suites as a different account. Not for native apps or clients running the plugin lifecycle. |
| `timeout` | `1800` | Seconds to wait for the runs. Runs still going at the timeout keep running on Manufact Cloud, and the step fails. |
| `fail-on` | `failed` | `failed` fails the job when a suite fails, is cancelled, times out, or can't start. `none` only fails it when the suites can't run at all (for example, a bad API key). |
| `comment` | `true` | On pull requests, comment the results. Set `false` to turn it off. |
| `github-token` | `github.token` | Token used to post the comment. |

## Outputs

| Output | Description |
| --- | --- |
| `run-ids` | Eval run IDs, one per suite, separated by spaces |
| `passed` | `true` when every suite passed, `false` otherwise; empty when the suites couldn't run |
| `passed-count` | Number of suites that passed |
| `failed-count` | Number of suites that failed, were cancelled, were still running at the timeout, or could not start |
| `not-started-count` | Number of suites that could not start (for example, Cloud rejected the suite, or kept dropping the request), so have no run. They count as failed. |
| `results-file` | Path to the JSON results, with every run and its executions |
| `dashboard-url` | Link to the server's eval suites in the Manufact dashboard |

## Pull request comment

On `pull_request` events, the action comments on the pull request as soon as the suites start: a short "⏳ Eval suites running" note with a link to the workflow run. When they finish, the results replace it: a table of suites with their result and score, then a section per suite with a row per client and model showing its score, duration and tool calls. Suites that didn't pass start expanded. Each failed execution lists why it failed (a missing or disallowed tool call, an error, or the judge's main problems), the judge's assessment, a link to its report in the dashboard, and a collapsed conversation: the user's messages, the tool calls and the final answer.

While the suites run, the job log shows each suite's dashboard link, then a line as each client and model finishes, with why it failed and a link to its report.

A suite that can't start (Cloud rejects it, or the request keeps failing) doesn't stop the others: the report lists it under "did not start" with the reason, and it counts as failed. If no suite starts, the report still lists each one.

A suite in the [old multi-turn format](#old-multi-turn-suites) still runs, but it is deprecated: the job gets a warning annotation with the `mcp-use evals migrate` command that migrates it, and the comment and job summary end with a warning listing those commands. Both link to [Migrate multi-turn suites](https://docs.manufact.com/dashboard/testing#migrate-multi-turn-suites).

There's one comment per server, `profile` and `suites` selection, so jobs that run as different profiles each get their own, labelled with the profile. Later runs update it, first to the running note and then to their results, rather than adding a new comment. If the job is cancelled, the note says so. If the suites can't run at all (for example, the API key is wrong or no suite has a given slug or UUID), the comment shows the error instead.

Commenting needs the job to have `pull-requests: write`. Without it, the action logs one warning and carries on; the eval result is unaffected. Pull requests from forks get a read-only token, so there's no comment for those.

The full report also goes to the job log, and the same summary is added to the job summary page.

## Costs and timeouts

- Every suite the action starts is an eval run and uses your organization's eval credits, like a run started from the dashboard. Pick a trigger that matches your budget: a schedule or pushes to `main` cost less than every pull request.
- Cancelling the job cancels the eval runs it started that haven't finished.
- Runs still going when `timeout` runs out keep going on Manufact Cloud, and the step fails. Open the dashboard to see their results.

## Requirements

- Evals enabled on your Manufact plan.
- A runner with `jq`. GitHub-hosted runners have it. The action installs Node.js 22 itself.

Each release of this action pins the `@mcp-use/cli` version it was tested with, currently 5.5.0.

## Run evals on another CI provider

The action wraps `mcp-use evals run --wait`. Elsewhere, run the CLI directly with `MANUFACT_TOKEN` and `MANUFACT_SERVER` set:

```bash
npx --yes @mcp-use/cli evals run --all --wait \
  --json-file evals-results.json \
  --markdown-file evals-report.md
```

Pass suite slugs or UUIDs instead of `--all` to run some suites, and `--profile <id>` to sign in with a profile. The command exits `1` unless every run passes. It also takes `--branch <name>` to run the suites against a branch deployment instead of production, which the action doesn't offer.

## Development

`test/run.sh` runs the action script against a mock Manufact Cloud (`test/mock-cloud.mjs`) in each scenario, with a stand-in `gh`, so it spends no credits. It uses the CLI version `action.yml` pins; set `EVALS_CLI_BIN` to a locally built `@mcp-use/cli` `dist/bin.js` to test CLI changes.
