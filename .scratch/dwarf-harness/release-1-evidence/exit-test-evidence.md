# Release 1 exit test: evidence

The owner ran the test on 2026-12-23, 21:07 to 22:40 Eastern, with the Desktop script `Start-DwarfHarness.ps1`, and declared the pass on 2026-12-26 (D204).

- **Program:** built from `c15c035ee3e1`, not an overlay build, with real OpenAI calls.
- **Repository:** a clone of Athena, with a small standard-library unittest check (`dwarf_starter`) added. Athena itself was not changed.
- **Result:** all ten items (1 to 7, 8a, 8b and 9) passed; see `exit-test-result.md`.
- **Landings:** request `01a2a614-71ca-73d5-aa7c-7a0383a6e47d` accepted, `main` 60f1bec3 to 23555974; request `01a2a616-1a95-73c9-9fe9-fab6a4c72300` rejected, `required_check_failed`. On 2026-12-26 Git showed the clone's `main` still at 23555974.
- **Spend:** $0.005053 over 17 model calls. $0.473288 stays held for the two calls that were cut off.
- **First attempt:** setup stopped at change 18 of 58 with `credential_invalid`. The owner stored the key again and the same run continued.

## Limits

- The pass covers the starter check only. The owner's Python projects use pytest, which Release 1 can't run (D194).
- For item 6, the script offered `/output` with the `stderr` artifact in diagnostic mode, because the `diagnostic` and `events` views can't show a Python check. That was seen on 2026-12-23 in rehearsals with a stand-in provider; the script's log doesn't record what the owner typed in his own window. A fix ticket is drafted for his approval.
- The provider profile expired on 2026-12-24, so a new run needs a fresh one.

## Files

`exit-test-result.md` and `refused-landing-224024.jsonl` are copied here. The rest stay in the run's folder, `C:/Users/darius.jones/AppData/Local/DwarfHarness/runs/261223-210745`.

| File in the run's folder | SHA-256 |
|---|---|
| `Exit test result.md` | `653e755b6b002c29d8d082c8127b141155fb01ad7149cd9aff6ef1fc24524488` |
| `exports/refused-landing-224024.jsonl` | `be8d21ead16f741f217556abc4053545fab4c15841bf4ff1a1837f0d16fc81b1` |
| `exports/Scout-224024.jsonl` | `8983ea2d2f11c46d360aa386c41f1b06bd488e2fc47583db4beb4c22e6ccdcfc` |
| `exports/Builder-224025.jsonl` | `8dbdf5eb7f098a0558a4fbc07f264cb3decc3abad3e55d4239d8231d6960a5a6` |
| `run.log` | `c7bf18217b040bfa1c6b293bc3528f247e4d045c77ae3e03b09d77bcd8689ef3` |
