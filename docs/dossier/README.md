# spark source dossier

[Source revision](https://github.com/jumpstartscaling/spark/commit/22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6) · GitHub ID 1111992615

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 138 tracked paths at the checked commit. It contains 11 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Wrap the default FastAPI application lifecycle](https://github.com/jumpstartscaling/spark/blob/22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6/src/app/main.py#L18-L18) — Enter the application’s configured lifespan before yielding control to FastAPI.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Wrap the default FastAPI application lifecycle](https://github.com/jumpstartscaling/spark/tree/22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6/src/app) · [line 18](https://github.com/jumpstartscaling/spark/blob/22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6/src/app/main.py#L18-L18)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `8e819547ab8edb59abf0d84f8566823f0f641e7b` and the count with 138 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse 22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6^{tree}
# Count tracked entries
git ls-tree -r -z --name-only 22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6 | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read wrap the default fastapi application lifecycle
git show 22d3be5f7ac2ee6ae6dc8221cae96db90b39d3c6:src/app/main.py | nl -ba | sed -n '16,20p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
