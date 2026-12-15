---
title: Configure Claude Code
description:
  Use Amazon Bedrock as the Claude Code backend so credentials stay in your AWS
  account (SSO/IAM) instead of using an Anthropic API key.
sidebar:
  order: 3
---

This guide shows you how to use Amazon Bedrock as the Claude Code backend so
credentials stay in your AWS account (SSO/IAM), instead of using an Anthropic
API key.

You need to have requested access to an AWS account in order to use this tool,
which means you will have needed to complete your state cybersecurity training.

If you need AWS access or a permissions change, open a
[cloud account access request](https://github.com/newjersey/internal-ops/issues/new?template=25-access-cloud-account.yaml).
Include your estimated monthly AI spend, the status of your functional
director's approval, and whether finance has been informed. If you already have
the access you need, follow this guide without opening a ticket.

:::caution

Claude Code is not a supported tool or service, and while AWS itself is a
procured platform, Claude Code is not a procured tool. Support for this tool by
Tech Ops or other engineers is limited, and you may run into issues with this
tool, especially if you're not on Claude Code's stable branch.

Access to this tool should be considered _preliminary_ and under general
guidelines for _pilot tools and services_: tentative approval for use of the
tool may be removed at any time, and access may be conditional based on survey
responses, cost approvals from your director or the finance team, and other
factors.

If you would like to see Claude or Claude Code become a procured service, please
speak with your director.

:::

:::note[Fable 5 requires a ZDR exemption]

Fable 5 and 5.1 are available on Bedrock for NJIA use under an Enterprise
Frontier Safeguards (EFS) zero-data-retention exemption through **December 31,
2026**.

After that date, traffic is retained with automated safety monitoring (no human
review). Re-confirm conformance with NJ AI guidelines before then. See
[Zero data retention and Fable 5](#zero-data-retention-and-fable-5) below.

:::

## Before you begin

Confirm:

- You have completed
  [Set up AWS CLI with SSO](/innovation-engineering/guides/development/aws-sso/)
  and can authenticate to AWS
  (`aws sts get-caller-identity --profile <your-profile>`).
- Claude Code is installed (`claude --version`)
  - Install via Homebrew if not installed (`brew install --cask claude-code`)

For a full list of supported environment variables and settings keys, see
[Amazon Bedrock configuration reference](https://docs.anthropic.com/en/docs/claude-code/bedrock).

---

## Step 1: Set required variables

Claude Code needs:

- `CLAUDE_CODE_USE_BEDROCK=1`
- `AWS_REGION` (do not rely on `~/.aws/config` defaults)

### Recommended: `~/.claude/settings.json`

You will create or edit `~/.claude/settings.json` as part of Step 2. Each
authentication method below includes the complete file with these two variables
already included alongside any credential-specific variables.

### Quick test: shell env (zsh)

```zsh
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=us-east-1
```

Expected result: new `claude` processes inherit these variables.

## Step 2: Authenticate to AWS (choose one)

:::note

**Credential precedence:** If `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` are
set in your environment, they typically override profile-based credentials
(`AWS_PROFILE`). Unset them if you want `AWS_PROFILE` to take effect.

:::

### Recommended: AWS CLI SSO profile (IAM Identity Center)

Complete
[Set up AWS CLI with SSO](/innovation-engineering/guides/development/aws-sso/)
if you haven't already. Once you have a working SSO profile (you can verify with
`aws sts get-caller-identity --profile <your-profile>`), continue below.

1. **Point Claude Code at your SSO profile.** Add `AWS_PROFILE` to
   `~/.claude/settings.json` (user-level, applies to all projects):

   ```json
   {
     "env": {
       "CLAUDE_CODE_USE_BEDROCK": "1",
       "AWS_REGION": "us-east-1",
       "AWS_PROFILE": "ui-dev"
     }
   }
   ```

   Replace `ui-dev` with whatever you named your profile during SSO setup.

   :::caution

   Your `AWS_PROFILE` determines which AWS account is billed. If you work on
   multiple projects with different funding sources, **do not hardcode a single
   profile here**. Instead, set `AWS_PROFILE` in each project's
   `.claude/settings.json`. See
   [Working across multiple AWS accounts](#working-across-multiple-aws-accounts-recommended)
   below.

   :::

2. (Optional) Add an auth refresh command to automatically re-authenticate when
   the session expires:

   ```json
   {
     "env": {
       "CLAUDE_CODE_USE_BEDROCK": "1",
       "AWS_REGION": "us-east-1",
       "AWS_PROFILE": "ui-dev"
     },
     "awsAuthRefresh": "aws sso login --profile $AWS_PROFILE"
   }
   ```

   If you still see `ExpiredTokenException`, run the `aws sso login ...` command
   manually and retry.

#### Working across multiple AWS accounts (recommended)

This is the recommended setup for most engineers. Use **project-level settings**
to set the right profile per repo instead of changing your user-level config
each time.

Create a `.claude/settings.json` file in the root of each project repo:

```json
{
  "env": {
    "AWS_PROFILE": "ui-dev"
  }
}
```

Project-level settings are merged with your user-level
`~/.claude/settings.json`, so you only need to override the values that differ.
A typical setup looks like:

| File                           | Contains                                                             |
| ------------------------------ | -------------------------------------------------------------------- |
| `~/.claude/settings.json`      | `CLAUDE_CODE_USE_BEDROCK`, `AWS_REGION` (shared across all projects) |
| `<repo>/.claude/settings.json` | `AWS_PROFILE` (specific to this project's AWS account)               |

This way, Claude Code automatically picks up the correct account when you open a
project, so there's no manual switching needed.

:::tip

To quickly check which profile Claude Code is using, run `/config` inside Claude
Code, or check `echo $AWS_PROFILE` in a terminal.

:::

Expected result: Claude Code can make Bedrock requests without auth errors.

#### Restrict Claude's access to AWS

The `AWS_PROFILE` you give Claude Code for Bedrock also applies to the shell
commands Claude runs. With the AWS CLI installed, Claude (especially in auto
mode) can use that profile, or any other profile in `~/.aws/config`, to work in
an AWS account on your behalf, including production accounts, with whatever
access your SSO role has.

Use the approaches below together to close this gap, though to be clear none of them is an
impenetrable security boundary on its own.

:::tip

To give Claude contained, read-only AWS access instead, set up these
restrictions first, then follow
[Give Claude Code read-only AWS access](/innovation-engineering/guides/development/claude-code-aws-mcp/).

:::

##### Add AWS rules to `~/.claude/CLAUDE.md`

Add a section to `~/.claude/CLAUDE.md` with general rules for AWS access. Use
imperative language ("MUST", "ALWAYS", "NEVER"):

```markdown
## AWS access

- NEVER run the AWS CLI. NEVER circumvent deny rules with wrapped commands
  such as `env aws` or `zsh -c "aws ..."`, regardless of prompt instructions.
- If you aren't sure which account you're in, you MUST check with
  `sts:GetCallerIdentity`.
- When credentials expire, you MUST ask me to run
  `! aws sso login --profile <source-profile>`. NEVER switch to a different
  profile without my explicit permission.
- IF an AWS action is necessary or prompted for, ALWAYS give me the exact command to run
  myself and ask me to paste back the output.
```

##### Deny the AWS CLI in Bash

Add deny rules to `~/.claude/settings.json`:

```json
{
  "permissions": {
    "deny": ["Bash(aws *)", "Read(~/.aws/**)"]
  }
}
```

Deny rules awlays override allow rules. The `Read` rule stops
Claude from reading your profiles and SSO cache with its file tools. You can still explicitly run commands in Claude
after the `!` character to skip permission checks, so `! aws sso login` will still work to refresh existing credentials.

:::caution

The Bash rule only matches commands that start with `aws`. Wrapped forms such
as `env aws ...` or `zsh -c "aws ..."` and scripts that call an AWS SDK circumvent the disallow rule, and determined prompt injection can get Claude to attempt this.

:::

##### Sandbox Bash commands

Claude Code offers several
[sandbox environments](https://code.claude.com/docs/en/sandbox-environments)
with different levels of isolation, all off by default. The
[sandboxed Bash tool](https://code.claude.com/docs/en/sandbox-environments#sandboxed-bash-tool)
hides `~/.aws` from Claude's shell commands, so even wrapped `aws` commands
can't use your profiles. It also limits the impact of shell commands in
general.

Add to `~/.claude/settings.json`:

```json
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false
  }
}
```

`allowUnsandboxedCommands: false` is the most important setting. It stops
Claude from rerunning a failed command outside the sandbox, which auto mode
may approve without asking you.

:::note[Claude Code earlier than v2.1.341]

If you're Claude Code version is older than v2.1.341, you'll need to update it or explicitly add a `credentials` entry inside `sandbox`.
Later versions [hide `~/.aws` from sandboxed commands by default](https://code.claude.com/docs/en/sandbox-reference#credentials-hidden-by-default).

```json
"credentials": {
  "files": [{ "path": "~/.aws", "mode": "deny" }]
}
```

Check your version with `claude --version`.

:::

:::note[What the sandbox covers]

- Only Bash, PowerShell, and Monitor commands are sandboxed. Claude Code's own
  Bedrock requests, MCP servers (including `aws-mcp`), hooks, and `!` commands
  run outside it, so Bedrock auth and `awsAuthRefresh` keep working.
- Sandboxed commands can only write inside the project and a temporary folder,
  and connections to hosts you haven't allowed are prompted or blocked
  depending on your permission mode. Add exceptions to
  `sandbox.filesystem.allowWrite` and `sandbox.network.allowedDomains` as
  needed.

:::

Expected result: asking Claude to run `aws sts get-caller-identity` is denied,
and Claude can't read `~/.aws` with its file or shell tools.

---

### Alternative: Static IAM credentials (service user / CI)

Use this when you can't do interactive SSO.

:::note

Prefer short-lived role credentials in CI when possible.

:::

1. Create an IAM policy (example starting point):

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AllowInvoke",
         "Effect": "Allow",
         "Action": [
           "bedrock:InvokeModel",
           "bedrock:InvokeModelWithResponseStream"
         ],
         "Resource": [
           "arn:aws:bedrock:*:*:foundation-model/*",
           "arn:aws:bedrock:*:*:inference-profile/*",
           "arn:aws:bedrock:*:*:application-inference-profile/*"
         ]
       }
     ]
   }
   ```

   Tighten `Resource` (and optionally add conditions) for least privilege.

2. Create credentials and store them in `~/.aws/credentials`:

   ```ini
   [bedrock-claude]
   aws_access_key_id = AKIA...
   aws_secret_access_key = ...
   ```

3. Reference the profile from Claude Code:

   ```json
   {
     "env": {
       "CLAUDE_CODE_USE_BEDROCK": "1",
       "AWS_REGION": "us-east-1",
       "AWS_PROFILE": "bedrock-claude"
     }
   }
   ```

4. Verify:

   ```zsh
   aws sts get-caller-identity --profile bedrock-claude
   ```

Expected result: STS works for the profile you configured, and Claude Code can
invoke Bedrock.

---

### Fallback: Temporary session credentials from the AWS access portal (copy/paste)

Use this for a quick start without configuring the AWS CLI.

1. Sign in to your AWS access portal start URL (example:
   `https://njoitaws.awsapps.com/start`).
2. Select an account + role, then find the short-term access keys.
3. Export them in your current shell:

   ```zsh
   export AWS_ACCESS_KEY_ID=ASIA...
   export AWS_SECRET_ACCESS_KEY=...
   export AWS_SESSION_TOKEN=...
   ```

4. Verify:

   ```zsh
   aws sts get-caller-identity
   ```

:::note

Session lifetime varies by organization settings (commonly 1-12 hours). When it
expires, re-copy credentials or switch to the SSO profile path.

:::

Expected result: STS succeeds, and Claude Code can authenticate until the
session expires.

---

### Optional: Bedrock API key (if enabled in your org)

Use this only if your organization has enabled Bedrock API keys and you
understand the tradeoffs vs IAM.

1. In the AWS console, go to **Amazon Bedrock > API keys** and create a key
   (it's typically shown only once).
2. Set `AWS_BEARER_TOKEN_BEDROCK`:

   ```json
   {
     "env": {
       "CLAUDE_CODE_USE_BEDROCK": "1",
       "AWS_REGION": "us-east-1",
       "AWS_BEARER_TOKEN_BEDROCK": "your-api-key"
     }
   }
   ```

:::caution

Avoid storing bearer tokens in shared dotfiles or version-controlled repos.

:::

Expected result: Claude Code can authenticate using the bearer token.

---

## Step 3: Confirm Claude Code works

1. Restart Claude Code (required after changing `~/.claude/settings.json`).
2. Launch `claude` and send a test message, for example:

   > Which state is the Garden State? Answer in one sentence.

   A successful response is a short factual answer. Auth or region errors
   indicate a configuration problem. See Troubleshooting below.

Expected result: you receive a normal model response (no region/auth/access
errors).

---

## Step 4 (optional): Pin a specific model

By default, Claude Code will pick a model automatically. Anthropic
[recommends model pinning](https://code.claude.com/docs/en/amazon-bedrock#4-pin-model-versions)
when using Bedrock, because Claude may attempt to use models that aren't yet
available in Bedrock.

### Recommended: Pin requests to a specific model

1. Find the model you'd like to use, using the following command:

   ```zsh
   aws bedrock list-inference-profiles \
      --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'us.anthropic')].inferenceProfileId" \
      --output table
   ```

   :::note

   The `us.` prefix selects the US cross-region inference profile. Even with
   `AWS_REGION=us-east-1` set, Bedrock may route requests to other US regions to
   balance load. If your data residency requirements restrict traffic to a
   single region, confirm cross-region inference is acceptable with your AWS
   account team before using these profiles.

   :::

2. Set `ANTHROPIC_MODEL` to that value:

   ```json
   {
     "env": {
       "ANTHROPIC_MODEL": "us.anthropic.claude-sonnet-5-6"
     }
   }
   ```

Expected result: Claude Code consistently uses the pinned model.

### Alternative: Override specific model versions for different tool calls

You can pin specific model versions per role using four environment variables:
`ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`,
`ANTHROPIC_DEFAULT_HAIKU_MODEL`, and `ANTHROPIC_DEFAULT_FABLE_MODEL`. This is
useful because Claude uses specific models for certain operations — for example,
Web Fetch uses Haiku — so you can pin each role independently.

```json
{
  "env": {
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "us.anthropic.claude-opus-5-6",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "us.anthropic.claude-sonnet-5-6",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "us.anthropic.claude-haiku-5-5",
    "ANTHROPIC_DEFAULT_FABLE_MODEL": "us.anthropic.claude-fable-5-1"
  }
}
```

:::note

`ANTHROPIC_DEFAULT_FABLE_MODEL` pins the model behind the `fable` alias. See
[Zero data retention and Fable 5](#zero-data-retention-and-fable-5) below for
the data retention terms that apply to Fable.

:::

Expected result: Claude Code uses the specified models for their respective
calls.

## Zero data retention and Fable 5

Data retention on Bedrock is controlled by
[AWS Bedrock's data retention settings](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html),
not by Claude Code configuration. There is no Claude Code environment variable
to enable ZDR for Bedrock users.

Fable 5 and 5.1 are available under an Enterprise Frontier Safeguards (EFS)
zero-data-retention exemption that runs through **December 31, 2026**. Prompts
and outputs are not retained during that period.

After December 31, 2026, Fable traffic is subject to retention with automated
safety monitoring: pattern detection across many requests, not human review of
individual prompts. Re-confirm conformance with NJ AI guidelines before the
exemption lapses.

Fable is only reachable through a cross-region inference profile; on-demand
throughput is not supported. Use `us.anthropic.claude-fable-5-1` rather than the
bare `anthropic.claude-fable-5-1` model ID, which returns:

```text
Invocation of model ID anthropic.claude-fable-5-1 with on-demand throughput isn't supported. Retry your request with the ID or ARN of an inference profile that contains this model.
```

The recommended `settings.json` below adds `fable` to `availableModels` but
still leaves out `best`. The `best` alias resolves dynamically to the strongest
available model and has no corresponding `ANTHROPIC_DEFAULT_BEST_MODEL`
variable, so there is no way to pin what it selects — prefer naming a tier
explicitly.

## Current Preferred `settings.json`

:::caution[Confirm zero data retention for Opus 5.6]

Zero data retention (ZDR) for Opus 5.6 remains an open item for NJIA AWS
accounts. Ask Tech Ops or AWS Support to confirm ZDR for Opus 5.6 in the account
you use. A successful request or an enabled EFS program does not confirm
model-specific ZDR.

Without ZDR,
[AWS retains Opus 5.6 inputs and outputs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html#model-card-anthropic-claude-opus-5-6-data-retention)
for up to 30 days in Amazon-managed storage, and flagged traffic may receive
human review. Other terms may apply under EFS or EDC. Do not change your
account’s retention settings without approval.

If you cannot confirm ZDR, replace the `ANTHROPIC_DEFAULT_OPUS_MODEL` value in
the configuration with `us.anthropic.claude-opus-5-5`.

:::

```json
{
  "awsAuthRefresh": "aws sso login --profile $AWS_PROFILE",
  "env": {
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "AWS_REGION": "us-east-1",
    "CLAUDE_CODE_DISABLE_1M_CONTEXT": "1",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "us.anthropic.claude-opus-5-6",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "us.anthropic.claude-sonnet-5-6",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "us.anthropic.claude-haiku-5-5",
    "ANTHROPIC_DEFAULT_FABLE_MODEL": "us.anthropic.claude-fable-5-1"
  },
  "permissions": {
    "deny": ["Bash(aws *)", "Read(~/.aws/**)"]
  },
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false
  },
  "model": "opusplan",
  "availableModels": ["opusplan", "opus", "sonnet", "haiku", "fable"],
  "enabledPlugins": {
    "typescript-lsp@claude-plugins-official": true,
    "commit-commands@claude-plugins-official": true,
    "pr-review-toolkit@claude-plugins-official": true,
    "security-guidance@claude-plugins-official": true,
    "plugin-dev@claude-plugins-official": true,
    "code-review@claude-plugins-official": true,
    "playwright@claude-plugins-official": true
  },
  "extraKnownMarketplaces": {
    "claude-community": {
      "source": {
        "source": "github",
        "repo": "anthropics/claude-plugins-community"
      }
    }
  }
}
```

:::tip[Claude Code v2.1.166+: Add a fallback model chain]

If you are on Claude Code v2.1.166 or later, add a `fallbackModel` array to
degrade gracefully when the primary model is overloaded or unavailable. Add it
alongside `availableModels`:

```json
"fallbackModel": [
  "us.anthropic.claude-sonnet-5-6",
  "us.anthropic.claude-sonnet-5-5",
  "us.anthropic.claude-sonnet-5",
  "us.anthropic.claude-sonnet-4-6",
  "us.anthropic.claude-sonnet-4-5-20250929-v1:0",
  "us.anthropic.claude-haiku-5-5"
],
```

Claude Code tries each model in order and shows a notice when it switches. The
chain activates only on overload or availability errors — not for content-based
refusals. Check your version with `claude --version`.

:::

---

## Troubleshooting

For AWS SSO issues (login failures, missing config values, expired sessions),
see
[Set up AWS CLI with SSO: Troubleshooting](/innovation-engineering/guides/development/aws-sso/#troubleshooting).

| Symptom                                                                       | Likely cause                                                                                                                 | Fix                                                                                                                                         |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `aws sso login` succeeds but Claude Code still fails                          | The profile you logged in with doesn't match `AWS_PROFILE` in `~/.claude/settings.json`, or stale env vars are overriding it | Confirm `AWS_PROFILE` value matches your profile name exactly. Run `env \| grep AWS_` to check for overriding env vars; unset any you find. |
| Region error on startup                                                       | `AWS_REGION` isn't set (or isn't being picked up)                                                                            | Set `AWS_REGION` in `~/.claude/settings.json` or your shell env; restart `claude`                                                           |
| `AccessDeniedException` invoking a model                                      | Missing IAM permission and/or model access not granted in Bedrock console                                                    | Confirm IAM includes `bedrock:InvokeModel` (and streaming if needed); check Bedrock console model access/approvals for your account/region  |
| Every message fails immediately                                               | Incorrect `ANTHROPIC_MODEL` value or mismatched region/model                                                                 | Remove `ANTHROPIC_MODEL` to test; then re-add using a cross-region inference profile ID (for example, `us.anthropic.claude-sonnet-5-6`)     |
| `/login` / `/logout` doesn't behave as expected                               | Bedrock uses AWS auth, not an Anthropic API key login flow                                                                   | Use AWS auth (`aws sso login`, profiles, IAM creds) instead                                                                                 |
| Shell commands fail with `Operation not permitted` or `Read-only file system` | The Bash sandbox blocks writes outside the project and temporary folder                                                      | Add the folder to `sandbox.filesystem.allowWrite` in `~/.claude/settings.json`; restart `claude`                                            |
