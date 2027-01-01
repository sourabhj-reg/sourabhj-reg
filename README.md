<div align="center">

# Sourabh

**Digital design　 /　 SystemC　 /　 Hardware verification**

I’m designing an HEVC All-Intra video decoder for FPGA.

[Architecture](#decoder-architecture)　 · 　[Verification](#verification-results)　 · 　[Design notes](#design-notes)　 · 　[FPGA roadmap](#fpga-roadmap)

</div>

---

## HEVC All-Intra Decoder

![SystemC](https://img.shields.io/badge/SystemC-2.3.4-5EEAD4?style=flat-square&labelColor=142333)
![UVM-SystemC](https://img.shields.io/badge/UVM--SystemC-1.0--beta6-93C5FD?style=flat-square&labelColor=142333)
![Progress](https://img.shields.io/badge/Standalone_blocks-5_of_7-5EEAD4?style=flat-square&labelColor=142333)
![FPGA](https://img.shields.io/badge/FPGA-Planned-FCD080?style=flat-square&labelColor=142333)

**Can I decode a Full HD picture in five million clock cycles?**

That’s the design budget I’m working toward. At 150 MHz and 30 frames per second, those cycles have to cover everything from accepting the decode command to receiving the final AXI write response.

| Design target | Video format | Frame budget |
|:---:|:---:|:---:|
| **1920 × 1080 at 30 fps** | **8-bit YUV 4:2:0** | **5,000,000 cycles** |
| H.265 Main · I slices | 3,110,400 visible samples per frame | 33.33 ms at 150 MHz |

I’m developing the decoder one hardware block at a time. I use the HEVC Test Model (HM) and a C++ decoder to check the SystemC design before connecting the blocks.

## Decoder architecture

```mermaid
flowchart LR
    A["NAL<br/>Frontend"] --> B["CABAC"]
    B -->|Coefficients| C["Residual<br/>Reconstruction"]
    B -->|Intra modes| D["Intra<br/>Prediction"]
    C -->|Residuals| E["Picture<br/>Reconstruction"]
    D -->|Prediction| E
    E -->|Reference pixels| D
    E --> F["Deblocking"]
    F --> G["SAO"]

    classDef built fill:#0C3034,stroke:#46D9BB,color:#E0FFF8,stroke-width:2px
    classDef latest fill:#163360,stroke:#91BFFF,color:#FFFFFF,stroke-width:3px
    classDef future fill:#30271C,stroke:#FFC477,color:#FFE2AE,stroke-dasharray:5 4
    class A,B,C,D built
    class E latest
    class F,G future
```

<div align="center">

🟢 Implemented　 · 　🔵 Latest milestone　 · 　🟠 Planned

</div>

The feedback arrow is the part I find most interesting. The next block can need a reconstructed pixel immediately, while the loop filters still need to modify that same pixel for display. I send the original value back to the predictor and give the filters separate access to the stored copy.

## Verification results

### Picture Reconstruction · 23 of 23 positive tests passed

| Samples checked | Coding tree units | Scoreboard checks | UVM errors / fatals |
|---:|---:|---:|---:|
| **1,059,552** | **200** | **7,330,152** | **0 / 0** |

Native UVM-SystemC · Seed 1 · December 2026

I checked each sample on the predictor feedback path and again through the loop-filter memory interface. The scoreboard compared the pixel values, component, coordinates and transaction order. The suite also exercised backpressure and alternating memory banks.

<details>
<summary><b>Open the verification dashboard for all seven blocks</b></summary>

| Block | Tests passed | Seeds | Status |
|---|---:|---:|---|
| NAL Frontend | 25 / 34 per seed | 3 | 🟠 9 cases open |
| CABAC | 132 / 132 | 3 | 🟢 Passed |
| Residual Reconstruction | 120 / 120 | 3 | 🟢 Passed |
| Intra Prediction | 111 / 111 | 3 | 🟢 Passed |
| Picture Reconstruction | 23 / 23 | 1 | 🔵 Positive suite passed |
| Deblocking Filter | — | — | Next |
| Sample Adaptive Offset | — | — | Planned |

The counts cover standalone simulations. Nine NAL Frontend scenarios remain open per seed. Full-picture HM comparison and coverage closure are pending.

</details>

<details>
<summary><b>How I check a reconstructed picture before filtering</b></summary>

1. Replay saved bitstream-derived packets or supply directed block inputs.
2. Compare HM and C++ arithmetic outputs before simulation.
3. Drive prediction words, signed residuals and PCM through independent agents.
4. Check the feedback stream against the agreed pre-filter samples.
5. Read every valid stored pixel and side record before releasing the bank.

The 23 scenarios cover clipping, signed addition, zero residuals, PCM precision, transform skip, transquant bypass, chroma addressing, partial CTUs, tiles, wavefront processing, slice segments and filter access.

</details>

## Design notes

### Four samples per word

The reconstruction datapath pairs a 32-bit prediction word with a 128-bit residual word. Each lane adds an unsigned 8-bit prediction to a signed 32-bit residual. I widen the sum to 33 bits before clipping it to the 8-bit output range. Raw PCM samples take a separate path.

| Per lane | Prediction | Residual | Wide sum | Stored pixel |
|---|---:|---:|---:|---:|
| Lower clipping | 12 | −20 | −8 | **0** |
| In range | 90 | +17 | 107 | **107** |
| Upper clipping | 247 | +25 | 272 | **255** |
| Zero residual | 128 | 0 | 128 | **128** |

### How much memory does one CTU need?

A 64 × 64 coding tree unit contains **4,096 luma samples** and **1,024 samples per chroma plane**. At four samples per word, that’s **1,536 active words** per full CTU.

I use two alternating CTU banks. Each bank has two 1,024-word sub-banks. Adjacent word columns and adjacent rows select opposite sub-banks, giving the filter paired access in either direction.

| Pixel storage | Capacity |
|---|---:|
| Active 64 × 64 CTU payload | 6 KiB |
| Allocated pixel storage per bank | 8 KiB |
| Two banks, excluding metadata and validity bits | 16 KiB |

The filter retains ownership until it releases a bank. When both banks fill, reconstruction stalls at the next CTU boundary.

<details>
<summary><b>Debug diary · Why all 23 tests failed at the same clock edge</b></summary>

Every scenario stopped at the first CTU boundary. The scoreboard reported that a busy bank was available for writing.

The decoder could signal CTU completion and advertise the next free bank on the same edge. My scoreboard checked availability while it still counted the completed transaction as active.

I changed the scoreboard to account for completion before checking availability. It still rejects premature grants while reconstruction is active or both banks are occupied.

I reran the smoke test first, then the remaining 22 scenarios. All passed, including the test that deliberately holds the first bank until the second fills.

</details>

## FPGA roadmap

| Milestone | Progress |
|---|---|
| C++ decoder model and hardware architecture | Complete |
| Standalone SystemC development | **5 / 7 blocks implemented** |
| Deblocking and Sample Adaptive Offset | Next |
| Verification closure and full-picture HM comparison | Planned |
| Cadence Xcelium simulation and Stratus HLS | Planned |
| RTL verification, place and route, FPGA bring-up | Planned |

**What I’ll measure on hardware**

- **Timing** · Achieved clock frequency, worst slack and cycles per frame
- **Area** · LUTs, registers, block RAM and DSP usage by block
- **Video** · Sustained 1080p frame rate and pixel agreement with HM

---

**Next design milestone** · Deblocking Filter design

The next design problem is how to filter a CTU boundary when its two sides arrive at different times, while preserving the samples still needed by intra prediction.

*I publish architecture decisions and verification results here. The implementation is maintained privately.*
