# Parameterized Synchronous FIFO

Verilog circular-buffer FIFO with configurable width and depth, full/empty flags and overflow/underflow detection. Verified with directed testbenches, a self-checking reference-model testbench, and JasperGold proofs checked against five mutants.

<p align="center"><img src="assets/fifo_block_diagram1.png" width="800"></p>
<p align="center"><img src="assets/Internal Architecture.png" width="800"></p>

## Interface

| Parameter | Default | |
|---|---|---|
| `DATA_WIDTH` | 8 | bits per entry |
| `DEPTH` | 16 | entries |

| Signal | Dir | |
|---|---|---|
| `clk` | in | clock |
| `rst` | in | synchronous, active-high |
| `wr_en`, `rd_en` | in | write / read enable |
| `din` | in | write data |
| `dout` | out | read data |
| `full`, `empty` | out | status flags |
| `overflow`, `underflow` | out | write when full / read when empty |

## Design

- `wr_ptr` and `rd_ptr` index a circular `memory[]`, so every operation is O(1) with no shifting.
- `count = writes - reads` drives `full` and `empty` without comparing pointers.
- Simultaneous read and write both succeed, both pointers advance, `count` is unchanged.

## Run

Icarus Verilog and GTKWave. Testbenches write waves to `wave/`.

```bash
mkdir -p sim wave
iverilog -g2012 -o sim/fifo_self rtl/fifo.v tb/fifo_tb_self.v && vvp sim/fifo_self   # TEST PASSED / FAILED, non-zero exit on fail
iverilog -o sim/fifo_basic rtl/fifo.v tb/fifo_tb.v && vvp sim/fifo_basic && gtkwave wave/fifo.vcd
```

Windows: `scripts/run_<test>.bat` for `basic`, `overflow`, `underflow`, `simultaneous`, `wraparound`. Waveform screenshots are in `docs/`.

## Verification

| Test | File | Checks |
|---|---|---|
| Basic | `tb/fifo_tb.v` | ordering |
| Overflow | `tb/fifo_tb_overflow.v` | writes to a full FIFO |
| Underflow | `tb/fifo_tb_underflow.v` | reads from an empty FIFO |
| Simultaneous | `tb/fifo_tb_simultaneous.v` | concurrent read and write |
| Wrap-around | `tb/fifo_tb_wraparound.v` | pointer wrap |
| Self-checking | `tb/fifo_tb_self.v` | reference model every cycle, directed + random |

Formal (JasperGold, DEPTH 4): five spec properties (full, empty, overflow, underflow, in-order data) proven unbounded; each of five hand-written mutants gives a counterexample. Two mutants (early write-pointer wrap, dropped data MSB) are caught only by the data-integrity property. Results and caveats: [`formal/RESULTS.md`](formal/RESULTS.md). Method: [`docs/PILOT_A.md`](docs/PILOT_A.md).

## Layout

| Path | Contents |
|---|---|
| `rtl/` | `fifo.v` |
| `tb/` | directed and self-checking testbenches |
| `formal/` | `fifo_formal.sv` properties, `pilotA_fpv.tcl`, `RESULTS.md` |
| `mutants/` | `fifo_m1.v`-`fifo_m5.v`, `make_mutants.py` |
| `ref/` | `fifo_kill_check.v` (mutant non-equivalence), `fifo_ref_cov.sv` (reference covergroup) |
| `scripts/` | `.bat` runners, `run_pilot.sh` (Xcelium pilot), `score.py` |
| `prompts/` | zero-shot and one-shot prompts for the LLM testbench comparison |
| `docs/`, `assets/` | method notes, waveform screenshots, diagrams |

## Not done yet

- LLM-generated UVM testbench comparison: prompts and runner staged, not run (`run_pilot.sh` expects `tbs/`, not in the repo).
- SVA in simulation (properties are formal-only), constrained-random UVM env, async FIFO, CI.

## Author

Arnav Battu, ECE (VLSI Design), CBIT. [github.com/zackkracky](https://github.com/zackkracky). MIT License, see [`LICENSE`](LICENSE).
