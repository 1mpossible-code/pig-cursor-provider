# Cursor Provider

Use the official Cursor CLI as a read-only model provider in PiG.

A native Go replacement for [@netandreus/pi-cursor-provider](https://www.npmjs.com/package/@netandreus/pi-cursor-provider). Retains its MIT notice and model metadata. Sign in with `cursor-agent login`, then use `/cursor-models` to refresh the catalog. Requests run in sandboxed ask mode; use another provider for edits. Text only; use `/compact` if a transcript exceeds the 112 KiB prompt limit.

## Install

Requires PiG and Go 1.26 or newer. If you already load a local copy of `cursor-provider`, remove that entry before installing this package to avoid duplicate registrations.

```sh
pig install git:https://github.com/1mpossible-code/pig-cursor-provider.git
```

## Check a checkout

```sh
(cd extensions/cursor-provider && GOWORK=off go test -mod=readonly ./...)
pig install --validate-only .
```
