# cruxbitlabs/scoop-bucket

Scoop manifests from Cruxbit Labs.

```
scoop bucket add cruxbitlabs https://github.com/cruxbitlabs/scoop-bucket
scoop install agent-bridge
agent-bridge setup
```

[agent-bridge](https://github.com/cruxbitlabs/agent-bridge) links coding agents across your machines over SSH:
offload builds and tests, sync code, message agents. It needs PowerShell 7.4 or later
(`winget install Microsoft.PowerShell`) and git. The install guide:
https://cruxbitlabs.github.io/agent-bridge/docs/install.html

Each manifest is written by agent-bridge's `tools/release.sh` for a release, and pins the checksum of that release's
archive, built from its signed tag. Don't edit it here: change the script.
Scoop updates it (`scoop update agent-bridge`).
