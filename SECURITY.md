# Security policy

This policy covers every repository of Enamel Vault LLC under `enamelvault` that does not have
its own `SECURITY.md`. The data-handling table below is about the Doko tools: doko-stack,
delegation-pipeline, knowledge-pipeline, Design-Pipeline, wipboard and continuation-pipeline.

## Reporting a vulnerability

Please report privately, not in a public issue. Open the repository's **Security** tab and choose
**Report a vulnerability** (GitHub private vulnerability reporting). Include what you found, how to
reproduce it, and what an attacker could do with it.

You should get a reply within 7 days. This is a one-person project, so there is no bug bounty and
no guaranteed fix time, but a confirmed issue is fixed before new features and credited in the
release notes unless you ask otherwise.

## Supported versions

Only the latest release, or the default branch for tools without releases, gets security fixes.

## Where your code and data go

None of these tools has a server run by the author, an account, telemetry or an update check.
What does leave your machine, and only when you run the command that does it:

| Tool | What leaves your machine | Where it goes |
| --- | --- | --- |
| delegation-pipeline | The task text and the contents of files the worker reads or edits in that repository | The model provider you configured. **The default is DeepSeek** (`api.deepseek.com`); others are OpenRouter, NVIDIA, Moonshot, or a local OmniRoute gateway that forwards to its own upstream. That provider's own terms decide how long it keeps the data and whether it trains on it |
| wipboard | Nothing, unless you run `wipboard push`, which sends your project board | The Cloudflare Worker you deployed yourself |
| continuation-pipeline | Your SSH session | Your own devices, over your Tailscale network |
| knowledge-pipeline, design-pipeline | Nothing by themselves | Some optional third-party skills they name can call outside APIs with your keys; each skill's README says which |

Do not delegate work in a repository whose files you would not send to that provider. Read
delegation-pipeline's [PRIVACY.md](https://github.com/enamelvault/delegation-pipeline/blob/master/PRIVACY.md)
for the full detail.

API keys stay on your machine, in environment variables or `~/.claude/delegate.config.json`. Never
paste a key into an issue, PR or bug report.
