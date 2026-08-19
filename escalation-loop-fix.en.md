# DeepSeek Harness: sandbox escalation loop fix

## Symptom

Some model endpoints fill every optional tool argument. When they send `sandbox_permissions: danger-full-access` from a session already at `danger-full-access`, the request is rejected as non-widening and the model may repeat the same call indefinitely.

## Root cause

The bash, pwsh, and fs tool schemas advertised escalation fields whenever a confining executor was mounted, even when the deployment could not approve a wider mode.

## Changes

- Add `enableEscalation` to bash, pwsh, and fs tool configuration; default `true`.
- When disabled, omit `sandbox_permissions` and `justification` from schemas and descriptions.
- Reject forced escalation with an explicit omit-and-retry message.
- Add recovery guidance to shared sandbox escalation errors.
- Disable escalation in the shipped full-access Web presets.
- Update focused tests and package documentation.

## Apply

```sh
git apply fix.patch
```

Disabling escalation removes only the wider retry capability; normal sandbox enforcement remains active.
