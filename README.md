# Verification Packages (C94a, C89b, C89c)

This repository hosts the pinned verification packages and exact integer certificates accompanying anonymous submissions to `teorth/optimizationproblems`:

- **C94a (online bin packing upper bound `784471/500000 = 1.568942*`)**: `94-source.zip`
- **C89b & C89c (Ramsey multiplicity lower bounds for $K_5$ and $K_6$)**: `89-source.zip`, `cert_n9_89b_int.bin`, `cert_n9_89c_int.bin`

All release assets and SHA-256 checksums are attached to the [v1 release](https://github.com/bound-notes/c94a-c89bc-verification/releases/tag/v1).

## Quick Verification

### C94a
Download `94-source.zip`, extract it, and run from its root:
```bash
shasum -a 256 -c SHA256SUMS
python3 -I -B results/c94a/work/verify_c94a_v2_py.py results/c94a/work/c94a_v2_final.json
```

### C89b and C89c
Download `89-source.zip`, `cert_n9_89b_int.bin`, and `cert_n9_89c_int.bin`. Extract `89-source.zip`, place the two `.bin` files at the paths listed in `docs/materials.md` (`results/c89b/cert_n9_89b_int.bin` and `results/c89c/cert_n9_89c_int.bin`), and run from the extracted root:
```bash
shasum -a 256 -c SHA256SUMS
bash results/c89b/replay.sh
bash results/c89c/replay.sh
```
