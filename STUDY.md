# e455r-stopping-rule-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The stopping rule: same budget, more true discoveries, with a parity replication.

| | |
|---|---|
| OMEGA seal | OMEGA-000000724 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T12:44:13Z |
| Merkle root | `792c7eca820e175ec3163ca2ccee9eed47176bf24419f69687c122d3d12a16e5` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **SEQUENTIAL_GOVERNED_RSI_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e455r-stopping-rule-2026-11-28/`.

## Contents

- `E455R_ACCEPTANCE_REGISTRY.json`
- `E455R_DEVIATIONS.json`
- `E455R_EXTERNAL_REVIEW_STATUS.json`
- `E455R_FINAL_REPORT.md`
- `E455R_LIMITATIONS.md`
- `E455R_MANIFEST.json`
- `E455R_NEXT_PLAN.md`
- `E455R_OMEGA_SEAL.json`
- `E455R_PREREGISTRATION.json`
- `E455R_PREREGISTRATION_FREEZE.json`
- `E455R_PUBKEY.pem`
- `E455R_PUBLIC_SUMMARY.md`
- `E455R_RUN_REPORT.json`
- `E455R_SIGNED_BODY.json`
- `E455R_TAMPER_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e455r_offline.py`
