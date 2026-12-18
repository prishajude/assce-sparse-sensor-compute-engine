# ASSCE: Adaptive Sparse Sensor Compute Engine (RTL-to-GDSII, Nangate45)

ASSCE is an event-driven digital pipeline for sensor data. It extracts temporal features from each sample, scores how much the sample departs from an adaptive baseline, and schedules multiply-accumulate (MAC) work only when an event justifies it. We wrote the design in SystemVerilog, verified each block and the whole pipeline in Icarus Verilog, and took it through an open-source physical-design flow (Yosys + OpenROAD-flow-scripts) on the Nangate45 45 nm library.

| | |
|---|---|
| **Context** | B.Tech project, Electronics Engineering (VLSI Design & Technology), VIT Chennai |
| **Completed** | October–November 2026 |
| **Team** | Team project, 3 students |
| **Contribution** | Joint team effort: all three members worked together across the design, verification and analysis. |
| **Flow** | SystemVerilog → Icarus Verilog (VCD) → Yosys → OpenROAD (floorplan, place, CTS, route) → OpenRCX/SPEF → OpenSTA timing and power → GDSII |

## Source code

The team's shared repository **[asic_project](https://github.com/sanINFj/asic_project)** holds the ORFS configuration, SDC constraints, synthesised and final netlists, logs and the routed GDS/DEF. In its public state, the complete RTL (`rtl/*.sv`) and testbenches are **not committed**. Only four modules are present, under `backups/lint/`. This page documents the design from the project report and the available artifacts.

## Architecture

```mermaid
flowchart LR
    S[LM75-style sensor model<br/>Q8.8 temperature samples] --> F[FIFO<br/>16 x 16-bit, full/empty flags]
    F --> FE[Feature extractor<br/>delta, |delta|, acceleration]
    FE --> R[RAESE adaptive event scorer<br/>baseline update 1/8<br/>S = E + 2A]
    R --> SE[Sparse encoder<br/>forward only on qualifying events]
    SE --> SC[Scheduler<br/>holds pending event if MAC busy]
    SC --> M[4-lane signed MAC<br/>4 x int8 x int8]
    M --> AC[Accumulator<br/>clear / enable]
```

**Event scoring (RAESE).**
- The adaptive baseline B(t) follows the deviation D(t) with an update factor of 1/8.
- Event magnitude: E(t) = |D(t) − B(t−1)|.
- Score: S(t) = E(t) + 2·A(t), where A(t) is an acceleration feature.
- Events are classified as normal, gradual, sudden or reserved. The sparse encoder forwards features only for qualifying events.

## Verification

Directed block-level and integration testbenches covered the FIFO, feature extractor, RAESE, MAC array, accumulator, sparse encoder, scheduler and the integrated compute chain. All recorded tests passed, including 3/3 integrated compute-chain tests.

Bugs found and fixed during verification (from the project report):
- Undefined (X) MAC outputs.
- The scheduler dropped a second event that arrived while the MAC was busy. It was changed to keep that event pending.
- The adaptive-baseline and event-type update behaviour was refined.

![FIFO waveform](assets/waveforms/fifo_waveform.png)
*FIFO write/read, occupancy and full/empty flags.*

![MAC array test log](assets/waveforms/mac_array_test_log.png)
*MAC array self-checking tests: positive, signed, zero and enable-disabled cases.*

![Sparse encoder test log](assets/waveforms/sparse_encoder_test_log.png)
*Sparse encoder: features are forwarded only for GRADUAL and SUDDEN events.*

![System-level waveform](assets/waveforms/system_level_waveform.png)
*End-to-end sensor-to-result waveform.*

**Independent check (December 2026).** The four RTL modules present in the public repository (`accumulator`, `feature_extract`, `scheduler`, `sparse_encoder`) compile in Icarus Verilog 13.0 and synthesise in Yosys 0.72 without errors. The full pipeline testbenches and the physical-design flow could not be re-run here, because the remaining RTL is not public and ORFS was not available in this environment.

## Physical-design results (tool-reported, from the project report)

| Metric | ASSCE |
|---|---|
| Platform / supply / clock | Nangate45, 1.10 V, 20 ns (50 MHz) |
| Standard-cell area / cell count | 9,007 µm² / 5,141 cells |
| Core utilisation / die area | 51.9 % / ~17,980 µm² |
| Worst setup slack | +15.12 ns |
| Hold slack | +0.07 ns |
| Clock skew | ~10 ps |
| Total power (tool estimate) | 1.80 mW |
| DRC / antenna violations | 0 / 0 |
| Setup / hold violations | 0 / 0 |
| Worst-case IR drop | 2.19 mV (≈0.2 % of 1.1 V) |
| Logic equivalence (after CTS and final) | Identical |

A later run recorded in `experiments/baseline/metrics.txt` gives slightly different values: 9,073 µm², 1.86 mW, 15.10 ns slack. These numbers vary from run to run, so each figure should be quoted together with its run directory.

### Baseline MAC experiment, and why there is no power-saving claim

We also took a standalone 4-lane signed MAC through the same flow. It reported:
- 4.697 mW with VCD-annotated activity (10 µs window, 100 pins annotated)
- 1.85 mW vectorless
- 2,305 µm² design area and 5.44 ns critical path

The four ASSCE workload scenarios estimated 2.63–2.76 mW. Simple arithmetic would suggest about 42 % lower power, but we **do not claim** that saving. The two designs differ in design boundary, activity annotation, workload and reporting fields, so a fair comparison needs matched stimulus, constraints and power settings.

## Limitations

- **Tool estimates only.** All power, area and timing figures come from open-source tools on Nangate45. There is no silicon.
- **Incomplete public archive.** The full RTL and testbenches are not public in the team repository, so the results cannot be reproduced from public sources yet.
- **Scenario details missing.** Stimulus, event rates and activity windows for the four power scenarios are not fully documented.
- **Thin hold margin.** Hold slack is +0.07 ns. Only one corner was analysed.
- **Novelty not established.** The literature comparison is preliminary.

## Future work

- Commit the complete RTL, testbenches, stimulus and reports.
- Run a controlled ASSCE vs dense-baseline comparison with identical workloads and SAIF/VCD activity.
- Add SystemVerilog assertions and constrained-random tests.
- Run a multi-corner STA.

## Team and credits

Team project by three students, School of Electronics Engineering, VIT Chennai. Joint team effort: all three members worked together across the design, verification and analysis. Simulation screenshots are from the project demo.

Tools: [Icarus Verilog](https://steveicarus.github.io/iverilog/), [Yosys](https://yosyshq.net/yosys/), [OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts), Nangate Open Cell Library.
