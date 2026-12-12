# Cursor Provider

Use the official Cursor CLI as a read-only model provider in PiG.

**What it replaces:** The JavaScript [@netandreus/pi-cursor-provider](https://www.npmjs.com/package/@netandreus/pi-cursor-provider) extension, not Cursor itself. This is a native Go alternative that retains the upstream MIT notice and model metadata.

## Install

Requires PiG, Go 1.26 or newer, and the official Cursor CLI (`cursor-agent`). If you already have the upstream package or a local `cursor-provider` enabled, remove it first to avoid duplicate provider registrations.

```sh
pig install git:https://github.com/1mpossible-code/pig-cursor-provider.git
```

Restart PiG. Sign in with `cursor-agent login` in your terminal, then use `/cursor-models` in PiG to refresh the catalog. Requests are text-only and run in Cursor’s sandboxed ask mode. Use another provider for edits, and `/compact` when the transcript exceeds the 112 KiB prompt limit. To uninstall, use `pig remove` with the same Git URL.

## Check a checkout

```sh
(cd extensions/cursor-provider && GOWORK=off go test -mod=readonly ./...)
pig install --validate-only .
```
