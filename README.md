# conversation-monitor

A research prototype that uses a transcription provider and a decision model to assess conversation. It stores topic scores, target-speaker behavior scores, and action recommendations in SQLite. An `intervene` recommendation automatically creates an intervention record. Clients retrieve and mark interventions delivered through the API. The system sends no external notification.

## Run

From the repository root, install dependencies with `uv sync --locked`. Set the [provider credentials](docs/deployment_guide.md#configuration) in `.env`. Start the app:

```bash
uv run uvicorn conversation_monitor.main:app --reload
```

Open [capture](http://127.0.0.1:8000/capture), [API docs](http://127.0.0.1:8000/docs), or [readiness](http://127.0.0.1:8000/health/ready). Use fresh storage for this disposable prototype schema and one server process per database.

## Documentation

- [User guide](docs/user_guide.md): capture, replay, and results.
- [API reference](docs/api.md): endpoints and streaming protocol.
- [Developer guide](docs/developer_guide.md): assessment flow and storage.
- [Deployment](docs/deployment_guide.md): configuration and diagnostics.
- [Commands](docs/commands.md): development checks.
- [Known limitations](docs/known_issues.md).
