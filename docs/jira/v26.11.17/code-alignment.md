# code-alignment — zoeapp v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/zoeapp`
- Branch at generation: chore/dx-qol-testing
- HEAD: 44fd1925d74c478f2ef254650a8c656e6499bb87
- Tracked files: 1847
- Tracked docs markdown: 89

## Build manifests (tracked at the commit above)
- `package.json`
- `Justfile`
- `ggen.toml`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 96
- `.ggen`: 7
- `.husky`: 1
- `.maestro`: 12
- `_templates`: 33
- `android`: 43
- `artifacts`: 1
- `assets`: 5
- `context`: 1
- `docs`: 108
- `examples`: 17
- `intel`: 2
- `ios`: 18
- `lib`: 1
- `maestro`: 8
- `ontology`: 1
- `process-intelligence`: 24
- `replays`: 529
- `scripts`: 26
- `src`: 866
- `supabase`: 24
- `tmp_compat`: 4
- `zoeapp-research-program`: 20

## Prior doc waves
- `docs/jira/v26.9.17`
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/zoeapp
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
