# flow-state

Local, long-term tracker for personal **flow states**, derived from phone + laptop usage.

Flow = waking-hour windows with no phone activity (default ≥ 60 min), each labeled
**deep work** (laptop active during the block) or **offline** (away from screens).

## Data sources (local, read-only)

- **Phone (iPhone):** Biome `App.InFocus/remote` SEGB streams, parsed with [`ccl-segb`](https://pypi.org/project/ccl-segb/);
  device names resolved from `~/Library/Biome/sync/sync.db` (`DevicePeer`).
- **Laptop (Mac):** `~/Library/Application Support/Knowledge/knowledgeC.db`
  (`/app/usage`, `/display/isBacklit`).

Usage is snapshotted into an append-only SQLite store (`store/flow.db`) so history
survives Apple's ~4-week pruning. Everything stays on this machine.

## Requirements

- macOS with **Full Disk Access** granted to the terminal.
- Python 3.11+ (stdlib) and `ccl-segb`.

See the implementation plan for the full design.
