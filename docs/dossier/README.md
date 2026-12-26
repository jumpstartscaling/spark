# spark source dossier

[Source revision](https://github.com/jumpstartscaling/spark/commit/22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6) · GitHub ID 1111992615

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 138 tracked paths at the checked commit. It contains 11 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Wrap the default FastAPI application lifecycle](https://github.com/jumpstartscaling/spark/blob/22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6/src/app/main.py#L18-L18) — Enter the application’s configured lifespan before yielding control to FastAPI.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.
