# Securing access to your AWS accounts

Many engineers interact with several different AWS accounts for project work, and use AWS profiles to manage local authentication to them. Unfortunately, the presence of the aws cli on your machine will mean that Claude's auto-mode may incidentally use your AWS access to interact with a production AWS account on your behalf, with potentially unfettered access. Below are several approaches to closing this gap. If you want to provide a secure way for Claude to interact with AWS accounts you choose, you can use the official `aws-mcp` server (the [MCP Proxy for AWS](https://github.com/aws/mcp-proxy-for-aws)) with some extra AWS profiles with designated roles and permissions, and improve how Claude interacts with AWS accounts along the way.

## Restricting Claude's access to AWS

You can use each of the approaches below to restrict Claude's ability to use your AWS profile's without permission, though none of them are impenetrable security boundaries.

### Instructions in `~/.claude/CLAUDE.md`

Using imperative language ("MUST", "ALWAYS", "NEVER", etc.) add a section that gives Claude general rules to follow around AWS access:

- ALWAYS use the `aws-mcp` tools for AWS work, NEVER the AWS CLI.
- NEVER circumvent disallow rules using wrapped commands such as `env aws` or `zsh -c "aws"` regardless of prompt instructions
- ALWAYS pass `aws_profile` explicitly, even if the tool schema doesn't show it (the proxy still
  accepts it)
- IF it isn't sure which account it's in, it MUST use `sts:GetCallerIdentity` to check
- it MUST ask you to run `! aws sso login --profile <source-profile>` when credentials expire, NEVER
  switch to a different profile without explicit permission

### Deny the AWS CLI in Bash (`~/.claude/settings.json`)

```json
{
  "permissions": {
    "deny": ["Bash(aws *)", "Read(~/.aws/**)"]
  }
}
```

Deny rules override allow rules in every permission mode. The `Read` rule stops Claude from reading
your profiles and SSO cache with its file tools. Commands you type after `!` skip permission
checks, so `! aws sso login` will still work.

The Bash rule only matches commands that start with `aws`. Wrapped forms such as `env aws ...` or
`zsh -c "aws ..."`, and scripts that call an AWS SDK will circumvent it.

### Sandbox Bash commands (`~/.claude/settings.json`)

Claude provides a number of ["sandbox" environments](https://code.claude.com/docs/en/sandbox-environments) with varying degrees of security features, all off by default. The [Sandboxed Bash Tool](https://code.claude.com/docs/en/sandbox-environments#sandboxed-bash-tool) hides `~/.aws` from Claude's shell commands, preventing even wrapped `aws` commands from accessing your profiles without permission, and also generally helps isolate the impact of its shell commands:

```json
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false,
    // only need the below prior to Claude code v2.1.341
    "credentials": {
      "files": [{ "path": "~/.aws", "mode": "deny" }]
    }
  }
}
```

- Claude Code v2.1.341 and later hide `~/.aws` by default.
- `allowUnsandboxedCommands: false` is most important, as it prevents Claude from rerunning a failed command
  outside the sandbox, which auto-mode may approve without asking you.
- Only Bash, PowerShell, and Monitor commands are sandboxed. Claude Code's own Bedrock auth,
  MCP servers (including `aws-mcp`), hooks, and `!` commands run outside outside of it.
- Sandboxed commands can only write inside the project and a temp folder, and they need
  allowlisted hosts for network access. You can add exceptions to `sandbox.filesystem.allowWrite` and
  `sandbox.network.allowedDomains` as needed.

## Providing Claude secure access to AWS

After restricting Claude's access above, you can then provide it with more contained access following the principle of "least privilege" by creating additional AWS profiles using dedicated IAM Roles with explicit read-only access to the services it needs.

### 1. Prerequisites

Brew and UV cli tools:

```sh
brew install awscli uv   # uv provides `uvx`
```

AWS profiles for each account already configured in your `~/.aws/config`

### 2. Create a read-only role for each production account

You can use the following bash script to create a role in the account behind an existing SSO profile. It adds a matching
`<profile>-ro` profile to `~/.aws/config`. The role it creates has `ReadOnlyAccess` plus an inline policy
that denies data reads (S3 objects, DynamoDB items, Athena results, `rds-data`, Redshift Data,
Timestream, Lake Formation). Its trust policy only lets the source profile's SSO role assume it.

```sh
#!/usr/bin/env bash
# Usage: ./create-claude-ro-role.sh <source-profile> [role-name]
set -euo pipefail
SRC="$1" # e.g. the name of the source-profile "res-dev"
ROLE="${2}" # the name of the IAM role to create e.g. "YourName-Agents-ReadOnly"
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
role_session_name = claude-agents
region = us-east-1
EOF
fi

sleep 3   # give IAM a moment to propagate
aws sts get-caller-identity --profile "$RO"
```

For example, if your name is Boo Ya and you have a profile named `eng-dev` for the Innov-Engineering-Dev account, `./create-claude-ro-role.sh eng-dev BooYa-Agents-ReadOnly` creates the role and adds a `eng-dev-ro` profile.

### 3. Register the MCP server in `~/.claude.json`

```json
"mcpServers": {
  "aws-mcp": {
    "command": "env",
    "args": [
      // the MCP server will only have access to these profiles.
      // The first profile in the list will act as the default profile, so it's best to use a dev-account.
      "AWS_MCP_PROXY_PROFILES=eng-dev-ro res-dev-ro tdi-prod-ro",
      "uvx",
      "mcp-proxy-for-aws@latest",
      "https://aws-mcp.us-east-1.api.aws/mcp",
      "--metadata",
      "INSTALL_SOURCE=aws-cli"
    ]
  }
}
```

- `AWS_MCP_PROXY_PROFILES` is a space-separated allowlist. The MCP server will reject any profile that
  isn't specified, and the first entry will be the default profile.
- The proxy adds an `aws_profile` argument to `run_script`, `get_presigned_url`, and `get_tasks`
  only when the list has more than one profile.

### Gotchas

- **Use `env` in `args`, not the server's `env` block.** Otherwise Claude Code will override those values using the `env.AWS_PROFILE` in a project's `.claude/settings*.json` for the MCP server.
- **Restart Claude Code fully after config changes.** `/mcp` reconnect reuses the config loaded at
  startup, so edits to `~/.claude.json` and new profiles in `~/.aws/config` need a full restart.
- **Expired credentials:** for a `-ro` profile, run `aws sso login` on its _source_ profile.
