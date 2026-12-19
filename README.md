# Thin-Film Optical Characterization using a Free-Space Optical Setup
**Internship · DRDO-DIARCoE, IISc Bengaluru · May 2025 – Jul 2025**
Guide: Prof. Shankar Kumar Selvaraja

> Summary only. Internal data and reports are not published.

## What I did
- Built a **free-space spectroscopy setup** for **200–1200 nm** transmission and reflection measurements
- Measured **5 thin-film samples**
- Identified **absorption bands near 600–700 nm**
- Studied **transfer-matrix modelling** of multilayer **anti-reflection (AR)** and **distributed Bragg reflector (DBR)** coatings

## Setup
```mermaid
flowchart LR
    L[Broadband<br/>light source] --> M[Monochromator]
    M --> S[Thin-film sample]
    S -- transmitted --> T[Ocean Optics HR4000<br/>spectrometer]
    S -- reflected --> R[Ocean Optics HR4000<br/>spectrometer]
    T --> A["T(λ), R(λ) → absorption<br/>A = 1 − T − R"]
    R --> A
```

## Transfer-matrix idea
Each layer *j* (index *nⱼ*, thickness *dⱼ*) gets a 2×2 characteristic matrix. Multiplying the matrices of all layers gives the whole stack's reflectance and transmittance:

```
M_j = | cos δj           (i/ηj) sin δj |      δj = 2π nj dj / λ
      | i ηj sin δj       cos δj        |

M_stack = M_1 · M_2 · … · M_N   →   R(λ), T(λ)
```
- **AR coating:** a quarter-wave layer (n·d = λ/4) cancels the reflection
- **DBR:** alternating high/low-index quarter-wave layers build up a high-reflectance stop band
