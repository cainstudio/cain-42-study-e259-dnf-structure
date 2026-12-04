# e259-dnf-structure-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000210 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T12:05:05Z |
| Merkle root | `7df7e56368d0da7661b485c8224a446985171ad7f36168d6984cb96b3728cce3` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **DNF_STRUCTURE_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e259-dnf-structure-2026-11-25/`.

## Contents

- `E259_ACCEPTANCE_REGISTRY.json`
- `E259_EXTERNAL_REVIEW_STATUS.json`
- `E259_FINAL_REPORT.md`
- `E259_LIMITATIONS.md`
- `E259_MANIFEST.json`
- `E259_NEXT_RESEARCH_PLAN.md`
- `E259_OMEGA_SEAL.json`
- `E259_PREREGISTRATION.json`
- `E259_PREREGISTRATION_FREEZE.json`
- `E259_PUBLIC_SUMMARY.md`
- `E259_RUN_REPORT.json`
- `E259_SALT_REVEALED.json`
- `E259_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e259_offline.py`
