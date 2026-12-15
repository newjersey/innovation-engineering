---
title: Give Agentic Tools read-only AWS access
description:
  Use the AWS MCP server with dedicated read-only roles so tools like Claude Code can work
  in AWS accounts you choose with least-privilege permissions.
sidebar:
  order: 4
---

This guide shows you how to give agentic tools such as Claude Code contained access to the AWS
accounts you choose, using the official `aws-mcp` server (the
[MCP Proxy for AWS](https://github.com/aws/mcp-proxy-for-aws)) and extra AWS
profiles that assume dedicated read-only IAM roles. Using the MCP server make is both easier to restrict access to AWS, and also improves agents' abilities to interact with AWS via skills built in to the MCP plugin. The following guidance is given with Claude Code as an example, but could be applied to other tools as well. Refer to their documentation for specific guidance.

Following the principle of least privilege, these steps provide agents read-only access to
metadata, logs, metrics, and traces in AWS accounts, but not to data stores.

## Before you begin

Confirm:

- You have completed
  [Restrict Claude's access to AWS](/innovation-engineering/guides/development/claude-code-bedrock/#restrict-claudes-access-to-aws).
  Without those restrictions, Claude can bypass the MCP server and use
  your full SSO access through the AWS CLI.
- You have an AWS profile for each account you want to provide Claude access to in `~/.aws/config`. See
  [Set up AWS CLI with SSO](/innovation-engineering/guides/development/aws-sso/).
- You can create IAM roles in each account you want Claude to access.

:::caution[IAM permissions required]

Creating the read-only roles needs `iam:GetRole`, `iam:CreateRole`,
`iam:AttachRolePolicy`, and `iam:PutRolePolicy` in each account. Roles such as
`AWSPowerUserAccess` don't include IAM permissions.

If you don't have them, open a
[cloud account access request](https://github.com/newjersey/internal-ops/issues/new?template=25-access-cloud-account.yaml)
and ask Tech Ops to create the role for you.

:::

---

## Install prerequisites

Install the AWS CLI and `uv` (which provides `uvx`) with Homebrew:

```sh
brew install awscli uv
```

## Install AWS skills and the MCP server

The AWS CLI's Agent Toolkit installs AWS's skills (guidance on
CDK, IAM, Bedrock, etc.) and registers the `aws-mcp` server
in one step. Skills installed this way load automatically when a task matches.

```sh
aws configure agent-toolkit
```

Answer the prompts:

1. **Agents to configure:** select the tool you use, e.g. **Claude Code**
2. **Install default AWS skills:** yes. Skills are installed globally, e.g. to
   `~/.claude/skills`.
3. **Configure AWS MCP server connection:** yes. For Claude Code this adds an `aws-mcp` entry
   to `~/.claude.json`, which we'll edit in Step 4
4. **Keep AWS skills up to date automatically:** yes

:::caution

Some skills describe procedures in AWS CLI syntax. With the deny rules from
[Restrict Claude's access to AWS](/innovation-engineering/guides/development/claude-code-bedrock/#restrict-claudes-access-to-aws)
in place, Claude should run the equivalent through the `aws-mcp` tools, or
give you the command to run yourself.

:::

Expected result: the toolkit lists `Claude Code — ~/.claude/skills` under
**Skills installed to** and `Claude Code` under **AWS MCP server configured
for**.

## Create a read-only role for each account

In order to prevent Agents from making changes to AWS accounts, we must create dedicated IAM roles for them to use with the MCP server. If you have the permissions to manage IAM, you can do this step yourself, else you'll likely need a [Tech Ops ticket](https://github.com/newjersey/internal-ops/issues/new?template=25-access-cloud-account.yaml).

Below are two methods of creating roles: Manually via the console, or using a script that creates the role based on an existing SSO profile. Both create an IAM role with `ReadOnlyAccess` plus an inline `DenyDataReads` policy that denies data reads (S3 objects, DynamoDB items, Athena results, `rds-data`, Redshift Data, Timestream, Lake Formation). Its trust policy only lets the
source profile's SSO role assume it. You can modify these policies if you need different permissions, but it's recommended to start with `ReadOnlyAccess`, and never give it the permission to directly create/modify/destroy resources.

<details>
<summary>Manually create a role in the IAM console</summary>

Replace `<ACCOUNT_ID>` with the account ID and `<SSO_ROLE_ARN>` with the full
ARN of your SSO role in that account (for example,
`arn:aws:iam::<ACCOUNT_ID>:role/aws-reserved/sso.amazonaws.com/AWSReservedSSO_...`).

**Trust policy** (choose **Custom trust policy** when creating the role):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<ACCOUNT_ID>:root" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "ArnEquals": { "aws:PrincipalArn": "<SSO_ROLE_ARN>" }
      }
    }
  ]
}
```

**Managed policy:** attach the AWS managed policy `ReadOnlyAccess`.

**Inline policy** named `DenyDataReads`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Resource": "*",
      "Action": [
        "s3:GetObject",
        "s3:GetObjectVersion",
        "s3:GetObjectTorrent",
        "s3:GetObjectVersionTorrent",
        "s3:GetObjectAttributes",
        "s3:GetObjectVersionAttributes",
        "s3-object-lambda:GetObject",
        "s3express:CreateSession",
        "dynamodb:GetItem",
        "dynamodb:BatchGetItem",
        "dynamodb:Query",
        "dynamodb:Scan",
        "dynamodb:PartiQLSelect",
        "dynamodb:GetRecords",
        "dynamodb:GetShardIterator",
        "athena:GetQueryResults",
        "athena:GetQueryResultsStream",
        "rds-data:*",
        "redshift-data:GetStatementResult",
        "timestream:Select",
        "lakeformation:GetDataAccess"
      ]
    }
  ]
}
```

After creating the role, add a matching profile to `~/.aws/config`, replacing
`<source-profile>` with your SSO profile name and `<ROLE_NAME>` with the role
you created:

```ini
[profile <source-profile>-ro]
role_arn = arn:aws:iam::<ACCOUNT_ID>:role/<ROLE_NAME>
source_profile = <source-profile>
role_session_name = claude-agents
region = us-east-1
```

</details>

<details>
<summary>Create roles for existing profiles using the AWS cli</summary>

The script below creates the role based on an existing AWS profile you specify. It requires you to specify an existing profile and a name to give the role. Save the script as e.g. `create-agent-ro-role.sh` and make it executable
(`chmod +x create-agent-ro-role.sh`):

```sh
#!/usr/bin/env bash
# Usage: ./create-agent-ro-role.sh <source-profile> <role-name>
set -euo pipefail
SRC="${1:?Usage: $0 <source-profile> <role-name>}" # e.g. "eng-dev"
ROLE="${2:?Usage: $0 <source-profile> <role-name>}" # e.g. "YourName-Agents-ReadOnly"
RO="${SRC}-ro"

aws sso login --profile "$SRC"
ACCOUNT=$(aws sts get-caller-identity --profile "$SRC" --query Account --output text)
SSO_ROLE=$(aws sts get-caller-identity --profile "$SRC" --query Arn --output text | cut -d/ -f2)
SSO_ROLE_ARN=$(aws iam get-role --profile "$SRC" --role-name "$SSO_ROLE" --query Role.Arn --output text)

TRUST=$(cat <<EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
  "Principal":{"AWS":"arn:aws:iam::${ACCOUNT}:root"},"Action":"sts:AssumeRole",
  "Condition":{"ArnEquals":{"aws:PrincipalArn":"${SSO_ROLE_ARN}"}}}]}
EOF
)
DENY=$(cat <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Deny","Resource":"*","Action":[
  "s3:GetObject","s3:GetObjectVersion","s3:GetObjectTorrent","s3:GetObjectVersionTorrent",
  "s3:GetObjectAttributes","s3:GetObjectVersionAttributes","s3-object-lambda:GetObject",
  "s3express:CreateSession",
  "dynamodb:GetItem","dynamodb:BatchGetItem","dynamodb:Query","dynamodb:Scan",
  "dynamodb:PartiQLSelect","dynamodb:GetRecords","dynamodb:GetShardIterator",
  "athena:GetQueryResults","athena:GetQueryResultsStream","rds-data:*",
  "redshift-data:GetStatementResult","timestream:Select","lakeformation:GetDataAccess"]}]}
EOF
)

aws iam create-role --profile "$SRC" --role-name "$ROLE" \
  --assume-role-policy-document "$TRUST" --query Role.Arn --output text
aws iam attach-role-policy --profile "$SRC" --role-name "$ROLE" \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam put-role-policy --profile "$SRC" --role-name "$ROLE" \
  --policy-name DenyDataReads --policy-document "$DENY"

if ! grep -q "^\[profile ${RO}\]" ~/.aws/config; then
  cat >> ~/.aws/config <<EOF

[profile ${RO}]
role_arn = arn:aws:iam::${ACCOUNT}:role/${ROLE}
source_profile = ${SRC}
role_session_name = ${ROLE}
region = us-east-1
EOF
fi

sleep 3   # give IAM a moment to propagate
aws sts get-caller-identity --profile "$RO"
```

</details>

Run it once per account. For example, if your name is Boo Ya and you have a
profile named `eng-dev` for the Innov-Engineering-Dev account:

```sh
./create-agent-ro-role.sh eng-dev BooYa-Agents-ReadOnly
```

This creates the `BooYa-Agents-ReadOnly` role and adds an `eng-dev-ro` profile to use for Claude or other agents.

Expected result: the final `aws sts get-caller-identity` prints an ARN for the
new role (`assumed-role/BooYa-Agents-ReadOnly/claude-agents`).

## Restrict the MCP server to your read-only profiles

The toolkit's `aws-mcp` entry in `~/.claude.json` uses your default AWS
credentials:

```json
{
  "mcpServers": {
    "aws-mcp": {
      "command": "uvx",
      "args": [
        "mcp-proxy-for-aws-cli@latest",
        "https://aws-mcp.us-east-1.api.aws/mcp",
        "--metadata",
        "INSTALL_SOURCE=aws-cli"
      ]
    }
  }
}
```

Edit it to run through `env` and list the `-ro` profiles Claude may use. If you
skipped Step 2, add this entry under `mcpServers` yourself:

```json
{
  "mcpServers": {
    "aws-mcp": {
      "command": "env",
      "args": [
        "AWS_MCP_PROXY_PROFILES=eng-dev-ro res-dev-ro tdi-prod-ro",
        "uvx",
        "mcp-proxy-for-aws-cli@latest",
        "https://aws-mcp.us-east-1.api.aws/mcp",
        "--metadata",
        "INSTALL_SOURCE=aws-cli"
      ]
    }
  }
}
```

`AWS_MCP_PROXY_PROFILES` is a space-separated allowlist. The MCP server only
has access to these profiles and rejects any other. It takes precedence over
`AWS_PROFILE` and `--profile`.

:::note

You'll need to keep this list up to date yourself when configuring new profiles that you'd like agents to use.

:::

:::tip[Put a dev account first]

The first profile in `AWS_MCP_PROXY_PROFILES` is the default profile, used
whenever Claude doesn't provide an `aws_profile` argument in MCP calls, so it's recommend you list the profile for a dev account first.

:::

:::note

The proxy adds an `aws_profile` argument to its `run_script`,
`get_presigned_url`, and `get_tasks` tools only when the list has more than one
profile. Else it will use the default (first) profile.

:::

## Add MCP rules to user-wide agent docs

Extend the AWS section in `~/.claude/CLAUDE.md` from
[Restrict Claude's access to AWS](/innovation-engineering/guides/development/claude-code-bedrock/#restrict-claudes-access-to-aws):

```markdown
- ALWAYS use the `aws-mcp` tools for AWS work, NEVER the AWS CLI.
- ALWAYS pass `aws_profile` explicitly, even if the tool schema doesn't show
  it (the proxy still accepts it).
```

## Confirm Claude can reach AWS

1. Fully quit and restart Claude Code. `/mcp` reconnect reuses the config
   loaded at startup, so it doesn't pick up changes to `~/.claude.json` or new
   profiles in `~/.aws/config`.
2. Run `/mcp` and confirm `aws-mcp` is connected.
3. Ask Claude:

   > Use aws-mcp to call sts:GetCallerIdentity with the eng-dev-ro profile.

Expected result: Claude calls the `aws-mcp` tools (not Bash) and reports the
`-ro` role ARN for that account.

---

## Troubleshooting

| Issue                                                        | Likely cause                                                                     | Fix                                                                                                                                                          |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Expired credentials error for a `-ro` profile                | The source profile's SSO session expired                                         | Run `aws sso login --profile <source-profile>` (e.g. `eng-dev` for `eng-dev-ro`)                                                                             |
| Config changes or new profiles have no effect                | `/mcp` reconnect reuses the config loaded at startup                             | Fully quit and restart Claude Code                                                                                                                           |
| MCP calls go to the wrong account or only one profile works  | Profiles were set in the server's `env` block and overridden by project settings | Move `AWS_MCP_PROXY_PROFILES` into `args` after `env`, as in Step 4                                                                                          |
| Tools have no `aws_profile` argument                         | Only one profile is listed in `AWS_MCP_PROXY_PROFILES`                           | Expected with a single profile; list more than one to choose per call                                                                                        |
| `AccessDenied` reading S3 objects, DynamoDB items, and so on | The role's `DenyDataReads` policy blocks data reads as intended                  | Read the data yourself with a cli command, or update the role to adjust the in-line policy to give explicit access if it's safe for agents to read the data. |
| `create-role` fails with `AccessDenied`                      | Your SSO role lacks IAM permissions (e.g. `AWSPowerUserAccess`)                  | Open a [cloud account access request](https://github.com/newjersey/internal-ops/issues/new?template=25-access-cloud-account.yaml)                            |
