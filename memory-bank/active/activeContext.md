# Active Context

## Current Task: niko-parallel-operator
**Phase:** CREATIVE - LOW CONFIDENCE (AWAITING MANAGER CONFIRMATION ON DOD PACKAGING & BUNDLED SKILLS)

## What Was Done
- Locked Path M1 (workers run to natural `REFLECT COMPLETE` / L1 `QA PASS` stop; Polish gate runs there and feeds findings into `/niko rework`), `/nk-operator` entrypoint name, and Default DoD (`Draft PR in Reflect state`).
- Adopted the three-tier role hierarchy (`Manager` → `Operator` [`/nk-operator`] → `Worker` [`/niko`]), preserving the invariant that workers always answer to an "Operator" without ever using the word "human".
- Updated `memory-bank/active/creative/creative-naming-and-plugin-packaging.md` to analyze how the constraint *"plug-ins are Agent Skills without Niko namespacing"* reshapes the landscape:
  - At **Slot 1 (Polish)**, every option is already a real non-Niko-namespaced skill (`/code-review`, `/txrk9-basic-pr-review`, `/slobac-audit`, `/ponytail-review`), and `/nk-operator` provides the `/niko rework` glue.
  - At **Slot 2 (DoD)**, compared **Option D-1** (real standalone skills for PR opening and PR feedback judging + `nk-operator/references/` for the DoD presets + custom `/skill` override) vs. **Option D-2** (shipping every DoD preset as its own top-level skill without `nk-`/`dod-` prefixes).

## Next Step
- Manager confirms: (1) `Manager` role term, (2) **Option D-1** vs. **Option D-2** for DoD packaging, and (3) which existing `rules/` skills (`pr-feedback-judge`, `txrk9-basic-pr-review`, `github-open-a-pull-request-gh`) to symlink into `rulesets/niko/skills/`.
