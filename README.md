由AI生成，请谨慎使用

# DeepSeek Harness Sandbox Escalation Loop Fix

This repository publishes the standalone patch for a tool-call loop observed with models that fill every optional tool argument, including GPT-5.6 Sol endpoints.

## Problem

`tool-bash`, `tool-pwsh`, and `tool-fs` advertised `sandbox_permissions` and `justification` even when the current deployment could never grant a strictly wider sandbox mode. A full-access session or a deployment with approvals disabled could therefore receive repeated identical escalation failures.

## Fix

The patch adds a validated `enableEscalation` option to the three tool families. When set to `false`, escalation fields and their description are removed from the tool schema. Forced undeclared escalation arguments fail closed with an explicit omit-and-retry message. Shared sandbox errors also include recovery guidance.

The shipped Web presets disable escalation for `tool-pwsh` and `tool-fs`, matching their full-access, approval-disabled deployment.

## Contents

- `fix.patch`: applies the implementation, tests, preset changes, package documentation, and shared Agent Note to the DeepSeek Harness checkout.
- `escalation-loop-fix.md`: Chinese modification guide.
- `escalation-loop-fix.en.md`: English modification guide.

## Apply

This patch was produced from the DeepSeek Harness checkout at the implementation revision used for the fix. Apply it from the repository root:

```sh
git apply fix.patch
```

The package-level default remains `true`, so deployments that need escalation retain the previous behavior. Disable it only where escalation cannot succeed.

## License

The patch follows the licensing terms of the upstream DeepSeek Harness repository.
