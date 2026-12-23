# AgentOps

## Architecture and current behavior

app/api/routes.py exposes /api/v1/tasks. The graph in app/agents coordinates state, approvals and sandbox work. streamlit_app.py is the review interface.

## Interfaces, data and deployment

Use a dedicated POSTGRES_URI for graph checkpoints. The task flow starts at /submit and continues through the thread stream, state and approval endpoints. Use Compose service names inside containers.

## Troubleshooting

If state disappears, verify the database port and thread identifier. Run test_phase1.py against a disposable checkpoint database before debugging provider calls.

## Next validation

Add a mocked approval and resume scenario that verifies thread isolation.

## Local workflow

Run `make help` at the repository root for the available commands. Use `make doctor` to check prerequisites and `make check` for local validation. A source backup made with `make backup` includes committed Git history only. Keep separate copies of uncommitted files and private runtime data.
