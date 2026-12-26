Folded into Every Drum of Finite Perimeter Obeys Pólya's (1954) Conjecture at High Enough Pitch, and Planar Ones at Every Pitch Once Stretched Enough, https://doi.org/10.5281/zenodo.25655098

# Enough Stretching in Any Direction Makes Every Flat Drum of Finite Perimeter Obey Pólya's (1954) Conjecture

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-26)  
**Permanent record:** https://mathpreprints.org/TCVLH.VTKPG  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25661291  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25661290

## Abstract

We prove that every open planar set of finite positive area and finite perimeter satisfies Pólya's conjecture of 1954 with strict inequality at every positive energy after any sufficiently anisotropic invertible linear map. The conjecture says that the number of Dirichlet eigenvalues up to any energy is at most the leading term of Weyl's law. The required ratio of the singular values may depend on the set, but not on the direction of stretching. Blanchi proved this for bounded connected Lipschitz domains with piecewise C¹ boundary, with a sharp asymptotic coefficient that we do not obtain. Our proof rests on a lower bound for the deficit, which is Weyl's term minus the eigenvalue count, for every open set of finite volume in dimension d ≥ 2. At frequency k > 0, that is at energy k², the deficit divided by k^d is at least a positive multiple of the largest volume changed by a translation of length at most 1/k along a chosen axis, minus a multiple of the largest volume changed by such a translation perpendicular to the axis. Both multiples depend only on d. The bound needs no regularity of the set, and it can be negative, so the conjecture itself remains open. The axis may also differ between the pieces of a partition of space, at a cost controlled by the volume that changes its piece under small translations. Together with a companion estimate for sets of finite perimeter this gives the strict inequality at all sufficiently high frequencies for every nonempty bounded open set whose indicator function has finite variation in d − 1 independent directions near each boundary point, for example for bounded planar open sets that are locally given by the subgraph of a continuous function in suitable coordinates. In every dimension, for an open set of finite positive volume whose parallel sections have integrable perimeters, one high-frequency threshold serves all stretches and contractions along the axis perpendicular to the sections. For such a set, sufficiently strong contraction along this axis gives the strict inequality at every positive frequency, even after arbitrary continuous transverse displacements of the sections. Finally, for every open set of finite volume, with no regularity hypothesis, we find the limit of the eigenvalue count divided by the stretch factor, as this factor along an axis tends to infinity at a fixed positive frequency.

## Contents

- `paper/directional_translation_bounds_v1.pdf`: the paper (v1, 27 pages).
- `paper/directional_translation_bounds_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-26 16:30:23 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981705** (`2026-12-26 16:40:57 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
