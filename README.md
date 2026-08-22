# gravitar
The Gravity Wells of Creation

---

## What this is

Canonical home for the duplicate-value economy conceived in hodie's
`redundancy_entity/` (Dec 2025, "Phase 1: Compression & Inventory (Seed)")
and moved here 2026-08-22 as part of a hodie↔custos comparison pass that
turned up the concept and confirmed this repo — empty until now, but
already correctly named — as its intended destination.

**Core idea, in one line:** duplicates aren't waste, they're evidence of
value — the more copies of something exist, the higher its "gravity." A
master copy stays canonical; its duplicate count becomes a measurable,
inheritable signal (a "gravity token") rather than clutter to delete.

This is philosophically the *opposite* of `eaprime1/duplicatus`, which
takes the conventional approach (keep one copy, discard the rest, preserve
provenance in a carrier file). Both now exist; they haven't been
reconciled into one policy, and don't need to be yet — see Open Questions.

## What's here

`redundancy_entity/` — copied (not moved) from `eaprime1/hodie`. hodie's
copy is untouched; a pointer note was added there instead of deleting
anything, matching this system's own "conservation bias — nothing
deleted" principle.

- `redundancy_entity_analyzer.py`, `redundancy_ranger_custody.py`,
  `prime_collapse.py`, `prime_search.py` — the working tooling (1,854
  lines total). Built and run once, against a real corpus, Dec 2025.
- `GRAVITY_CORE_MISSION.md` — the full design doc: Master Versions /
  Duplicate Core / Gravity Tokens / Entanglement System, a five-phase
  roadmap (Seed → Research → Framework → Operational → Ecosystem), and a
  set of still-open naming proposals (Genesis Masters vs. Archival Primes,
  etc. — never finalized).
- `CUSTODY_OPERATIONS_REPORT.md`, `REDUNDANCY_REPORT.md`,
  `SESSION_COMPLETE_20251220.md` — the one real run's results: 12,071 file
  families processed, 42,606 duplicates moved to custody, 3.2GB organized,
  0 errors, nothing deleted.
- `chain_of_custody.json`, `CONSORTIUM_MANIFEST.json`,
  `GRAVITY_METADATA_v1.0.json` — small manifests from that run.

**Not copied:** `beasis_catalog.json` (25MB) — the Dec 2025 run's actual
scan-result data, tied to that specific corpus
(`/storage/emulated/0/unexusi_beasis/` on the Pixel 8a, 42,397 duplicate
files, 3.0GB). Data, not code — stayed in hodie, still there and still
gitignored from tracking.

## Status

**Dormant since Dec 2025.** Phase 1 (Seed) completed against a real
42K-file corpus. Phases 2-5 (Entanglement Protocol, Token Economy,
Operational, Ecosystem) were designed but never built. This move doesn't
revive the project — it just gives it one clear address instead of living
inside a different repo's "redundancy" subfolder.

## Open Questions

- Does this framework ever get built out, or does duplicatus's simpler
  keep-one-copy approach just... win by default? Nothing forces a
  reconciliation.
- If it does get built, does duplicatus become a special case of this
  (gravity token = 1, single-instance) or do they stay genuinely separate
  tools for different situations?
- The corpus this was built against (3GB, 42K files, on the Pixel 8a) is
  device-local and not in any git repo. Reviving this would mean deciding
  whether/how to bring that corpus somewhere version-controlled, or
  whether it's meant to stay device-local by design.
