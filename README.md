# omni-build-3a8e

A build-output copy of the OmniCommander Python agent-orchestration scripts (see `OMNICOMMANDER-IDRAE-CORE` for the full set). This copy includes `omni.py`, the delegation/swarm/webhook/bot variants, and `swarm_run.py`, but not `launch_omni.sh`, `omni_deploy_self.py`, or `omni_test.py`.

## What's inside

- `omni.py` — `OmniCommander` class with Discord notifications and git automation (empty webhook/remote placeholders).
- `omni_delegate.py`, `swarm_run.py`, `omni_unfiltered.py` — Ollama-based specialist dispatch and multi-model swarm runs against `localhost:11434`.
- `omni_bot.py`, `omni_final.py`, `omni_tool.py`, `omni_webhook.py`, `generated_tool.py` — companion scripts.
- `build_history.csv` — a one-row log of a past build task; `indexed_folders.txt` — a list of indexed folders.

**Status:** Archived build snapshot; superseded by `OMNICOMMANDER-IDRAE-CORE`. Configuration is unfilled placeholders.
