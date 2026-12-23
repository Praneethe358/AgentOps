# Working on AgentOps

Read [the maintenance guide](docs/PROJECT_STATUS.md) before editing.

Preserve the human approval boundary. Never feed untrusted output directly to a local command or print API keys.

Run `make doctor` and `make check` before a PR. Record any skipped integration checks and update the guide when interfaces or setup change. Stage only the intended paths and exclude credentials and local runtime data.
