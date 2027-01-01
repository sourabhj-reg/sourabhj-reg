<div align="center">

# Sourabh · Digital Hardware Design

### I’m building an H.265 video decoder for FPGA.

![SystemC](https://img.shields.io/badge/SystemC-2.3.4-56F3CE?style=for-the-badge&labelColor=101B2D)
![UVM SystemC](https://img.shields.io/badge/UVM--SystemC-1.0--beta6-98B9FF?style=for-the-badge&labelColor=101B2D)
![FPGA](https://img.shields.io/badge/FPGA-Planned-FFC477?style=for-the-badge&labelColor=101B2D)

</div>

---

## HEVC All-Intra Decoder

**H.265 Main profile**　/　**8-bit YUV 4:2:0**　/　**SystemC**

I’m turning a software video decoder into a clocked hardware pipeline.
One of the trickiest parts is getting pixels back to the predictor
in time. The next block can need them before the loop filters finish.

```mermaid
flowchart LR
    A[NAL Frontend] --> B[CABAC]
    B --> C[Residual<br/>Reconstruction]
    B --> D[Intra<br/>Prediction]
    C --> E[Picture<br/>Reconstruction]
    D --> E
    E -->|Pre-filter pixels| D
    E --> F[Deblocking]
    F --> G[SAO]

    classDef built fill:#102C34,stroke:#56F3CE,color:#DBFFF7,stroke-width:2px
    classDef current fill:#16335F,stroke:#90B9FF,color:#FFFFFF,stroke-width:3px
    classDef planned fill:#30261B,stroke:#FFC477,color:#FFE0AC,stroke-dasharray:5 4
    class A,B,C,D built
    class E current
    class F,G planned
```

🟢 Implemented　 🔵 Latest block verified　 🟠 Planned

## On the bench · Picture Reconstruction

<div align="center">

### 1,059,552 samples checked

![Tests](https://img.shields.io/badge/Positive_tests-23%2F23_passed-56F3CE?style=flat-square&labelColor=101B2D)
![CTUs](https://img.shields.io/badge/CTUs-200-98B9FF?style=flat-square&labelColor=101B2D)
![Errors](https://img.shields.io/badge/UVM_errors-0-56F3CE?style=flat-square&labelColor=101B2D)

Native UVM-SystemC · Seed 1 · December 2026

</div>

I checked every reconstructed sample twice, once as it returned to
the predictor and again as it left the pixel store. Both paths had
to match the pre-filter values calculated by HM and the C++ model.

<details>
<summary><b>What broke on the first run?</b></summary>

All 23 tests stopped at the first coding tree unit. The scoreboard
flagged a busy memory bank as available for writing.

The decoder had completed one CTU and offered the next free bank
on the same clock edge. My scoreboard checked availability before
recording completion. I corrected the event order and reran the suite.
All 23 tests passed, including the cases that deliberately stalled
the filter until both banks filled.

</details>

<details>
<summary><b>View results for all seven processing blocks</b></summary>

| Processing block | Standalone SystemC results |
|---|---|
| NAL Frontend | 25/34 passed per seed · 9 cases open |
| CABAC | 44/44 passed × 3 seeds |
| Residual Reconstruction | 40/40 passed × 3 seeds |
| Intra Prediction | 37/37 passed × 3 seeds |
| Picture Reconstruction | 23/23 positive tests passed × 1 seed |
| Deblocking Filter | Next in development |
| Sample Adaptive Offset | Planned |

The suites vary by block. Full-picture comparison against the
HEVC reference decoder follows SystemC integration.

</details>

## From SystemC to silicon

**5 of 7 processing blocks implemented**　`██████████░░░░`

| Milestone | Progress |
|---|---|
| C++ reference model and decoder architecture | ✅ Complete |
| Standalone SystemC blocks and positive tests | 🟢 In progress |
| Decoder integration and full-picture HM comparison | Planned |
| Xcelium simulation and Stratus HLS | Planned |
| RTL verification and FPGA bring-up | Planned |

Once the decoder is running on FPGA, I’ll publish the board,
clock frequency, LUT and BRAM usage, and measured frame rate
at a stated resolution.

---

<div align="center">

**Next up · Deblocking Filter**

*Which block boundaries need filtering, and which pixels must stay intact?*

</div>
