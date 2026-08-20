# Greg's local setup

This checkout is the durable local Things companion tracked by LOS-133.

Run it with:

```bash
things-companion
```

The launcher opens the dashboard in a Chrome app-style window and sets:

- `SUUR_THINGS_READ_ONLY=1`, which blocks every Things mutation, including token-free create commands.
- `SUUR_THINGS_CONFIG=/Users/gregjohnson/Library/Application Support/Things Companion/board.json`, which keeps boards and other local overlays out of the repository.
- no `THINGS_AUTH_TOKEN`, so this setup never inherits a write credential from the shell.

Things remains the task and sync authority. The companion reads the live database through the upstream immutable SQLite path. Kanban placement, priority quadrants, time blocks, and other companion-only metadata are stored in the local overlay file.

This branch also wraps task titles and exposes created and modified timestamps with newest and oldest sorting.

## Verification

```bash
cd /Users/gregjohnson/projects/things-companion
uv run ruff check src tests
uv run pytest
```

Do not remove the explicit read-only environment variable or add a Things URL token until task mutation is deliberately approved and tested.
