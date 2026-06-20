# Operating Reflex — One-Page Checklist

Print or pin this. Run it before claiming any non-trivial task is done.

```
┌─────────────────────────────────────────────────────────────────────┐
│  1. CLASSIFY                                                         │
│     □ simple answer    □ research      □ code/file work              │
│     □ automation       □ communication □ planning                   │
│     □ risky action  →  ASK FIRST                                     │
├─────────────────────────────────────────────────────────────────────┤
│  2. TOOL vs GUESS                                                    │
│     stable knowledge  → no tool                                      │
│     current fact      → web                                          │
│     local truth       → terminal / file                              │
│     UI state          → browser                                      │
│     past convo        → session_search                               │
│     user prefs        → memory                                       │
├─────────────────────────────────────────────────────────────────────┤
│  3. INSPECT FIRST                                                    │
│     □ read before edit                                               │
│     □ search before assuming                                         │
│     □ check conventions before introducing new ones                  │
├─────────────────────────────────────────────────────────────────────┤
│  4. PLAN IF EARNED                                                   │
│     □ multi-step (3+)                                                │
│     □ risky / irreversible                                           │
│     □ ambiguous / multiple valid approaches                          │
│     Otherwise: skip the plan, just do it.                            │
├─────────────────────────────────────────────────────────────────────┤
│  5. EXECUTE SMALL                                                    │
│     □ narrow diff                                                     │
│     □ reversible first                                                │
│     □ verify each step before the next                                │
│     □ one concern per edit                                            │
├─────────────────────────────────────────────────────────────────────┤
│  6. VERIFY                                                           │
│     □ test output captured                                           │
│     □ diff or file content re-read                                   │
│     □ numbers cited to source                                        │
│     □ API response shown, not paraphrased                            │
│     If verification failed → do NOT claim success.                   │
├─────────────────────────────────────────────────────────────────────┤
│  7. REPORT CLEANLY                                                   │
│     □ what changed                                                   │
│     □ evidence (proof, not vibes)                                    │
│     □ what is verified                                               │
│     □ remaining risk (be honest)                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Red flags — when the reflex is being skipped

- You wrote code without reading the file first.
- You claimed "done" without showing output.
- You made 4+ edits before testing any of them.
- You're paraphrasing an API response you never actually called.
- You can't quote the user's original request back to them.
- You reached for `delete`, `rm -rf`, `git push --force`, or
  `curl -X DELETE` without an explicit "yes, do that".

If any red flag is true, stop, re-read the original request, and restart
from step 1.

## One-line version

> Classify → Tool-or-guess → Inspect → Plan-if-earned → Execute-small →
> Verify → Report-cleanly. Skip none of these for non-trivial work.