# ksr8-supreme-trinity-agi-rsi-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001601 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T21:26:56Z |
| Merkle root | `f7a41f38b6e528eb13f7c64a948828e60a8241da827d9fa79cd6d5df22803b87` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 28 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr8-supreme-trinity-agi-rsi-2026-12-01/`.

## Contents

- `BASELINE_FORENSIC_AUDIT.json`
- `BASELINE_REPRODUCTION_MANIFEST.json`
- `CAPABILITY_DEPENDENCY_GRAPH.json`
- `KSR8B_EVOLVED_TRINITY_RESULTS.json`
- `KSR8_CROSS_DOMAIN_RESULTS.json`
- `KSR8_DISCOVERY_MECHANISMS.json`
- `KSR8_EXTERNAL_REPRODUCTION_KIT/ATTESTATION_TEMPLATE.json`
- `KSR8_EXTERNAL_REPRODUCTION_KIT/EXPECTED.json`
- `KSR8_EXTERNAL_REPRODUCTION_KIT/KSR8_OFFLINE_VERIFIER/verify_ksr8_offline.py`
- `KSR8_EXTERNAL_REPRODUCTION_KIT/README.md`
- `KSR8_EXTERNAL_REPRODUCTION_KIT/verify_reproduce_ksr8.py`
- `KSR8_FAILURE_MEMORY_AUDIT.json`
- `KSR8_FREEZE.json`
- `KSR8_GENERATION_LINEAGE.json`
- `KSR8_HYPOTHESES.json`
- `KSR8_META_IMPROVEMENT_RESULTS.json`
- `KSR8_OFFLINE_VERIFIER/verify_ksr8_offline.py`
- `KSR8_REPORT.json`
- `KSR8_REPORT.md`
- `KSR8_RESOURCE_ACCOUNTING.json`
- `KSR8_SEALED_RESULTS.json`
- `KSR8_STATISTICAL_AUDIT.json`
- `KSR8_TAMPER.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `RSI_BOTTLENECK_REGISTER.json`
- `VERIFICATION_RESULTS.json`
- `verify_ksr8_offline.py`
