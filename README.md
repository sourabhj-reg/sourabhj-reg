# Hi, I’m Sourabh

I design digital hardware for video decoding. Right now I’m building
an H.265 All-Intra decoder in SystemC, with FPGA implementation planned.

![HEVC All-Intra Decoder](assets/decoder.png)

## Inside the decoder

I’ve implemented **5 of 7 processing blocks** in SystemC.
Next up is the deblocking filter.

![Decoder pipeline and reconstruction feedback](assets/pipeline.png)

## Latest results · Picture Reconstruction

![23 of 23 positive tests passed across 200 CTUs](assets/results.png)

I checked every reconstructed sample on the feedback path and again
in memory against agreed HM and C++ reference values.

**Native UVM-SystemC** · 23 positive tests · Seed 1 · December 2026

| Processing block | Standalone verification |
|---|---|
| NAL Frontend | 25/34 passed per seed · 9 open cases |
| CABAC | 132/132 passed across 3 seeds |
| Residual Reconstruction | 120/120 passed across 3 seeds |
| Intra Prediction | 111/111 passed across 3 seeds |
| Picture Reconstruction | 23/23 passed on 1 seed |
| Deblocking Filter | Next |
| Sample Adaptive Offset | Planned |

## Road to FPGA

- [x] Build the C++ reference model
- [x] Develop five standalone SystemC blocks
- [ ] Complete both loop filters
- [ ] Integrate the decoder and compare pictures with HM
- [ ] Verify in Xcelium and generate RTL with Stratus HLS
- [ ] Measure FPGA clock speed, resource use and frame rate
