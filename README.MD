# t32signage-arduinochip
T32 Chip based on MOS 6502 with cadance of an equivalent arduino
# TAMA-T32 R7.18 — Technical README Encyclopedia

**Project:** Reduction ROM and Chip / TAMA-T32  
**Edition:** R7.18 with Arduino real-board transport extension  
**Status:** Experimental RTL and software reference, not fabricated silicon.

## License — CC BY-NC-ND 4.0 International

This README is offered under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International license, subject to the rights holder's authorization. Suggested attribution: TAMA-T32 project, Reduction ROM and Chip, R7.18 Technical README Encyclopedia. Preserve any creator and copyright notices supplied by the rights holder.

You may copy and redistribute the unadapted licensed material for noncommercial purposes with appropriate attribution and a link to the license. You may not distribute adapted material under this permission. Do not impose additional legal or technological restrictions on permitted uses. Applicable copyright exceptions remain unaffected. No warranty is provided. The definitive license is the [legal code](https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode.en); the [official deed](https://creativecommons.org/licenses/by-nc-nd/4.0/) provides a summary. This notice covers this README, not automatically third-party material, software, HDL, patents, trademarks or physical hardware. Separate permission may be necessary for commercial use or distribution of modifications. Confirm ownership and licensing of each source file before publication.

## 1. Architecture overview

T32 combines a native NMOS 6502-compatible instruction engine with autonomous graphics, arithmetic and memory accelerators. Its objective is ESP32-style programming convenience, not binary compatibility with ESP32 or incorporation of proprietary ESP32 IP.

```text
6502 CPU -> FastBoot / Reduction ROM -> command fabric
                                      |-- ClockMax cadence control
                                      |-- CoROM graphics scheduling
                                      |-- G64 rasterization
                                      |-- MR138 arithmetic / modulation
                                      |-- external-memory DMA
                                      +-- framebuffer -> display timing
```

## 2. Clock profiles

| Profile | Effective cadence | Period | Proposed 480 MHz divider |
|---|---:|---:|---:|
| Legacy | 1 MHz | 1000 ns | 480 |
| Economy | 80 MHz | 12.5 ns | 6 |
| Standard | 160 MHz | 6.25 ns | 3 |
| Signage | 240 MHz | 4.167 ns | 2 |

The reference crystal target is 40 MHz; the proposed master PLL is 480 MHz. Peripheral cadence is 80 MHz; display pixel timing is independent. Earlier 250 MHz and 240 MHz accelerator targets are historical, superseded by these profiles. Clock enables do not themselves establish physical timing closure. A board-specific PLL, clock network, qualified profile flags and safe transition protocol are required. ESP32-style frequency selection is an interface design inspiration, not a claim of identical throughput.

## 3. Processor and opcode reduction

The 256 opcode values comprise 151 documented, 85 other reduced undocumented, eight unstable and twelve JAM/KIL encodings. The CPU uses A, X, Y, SP, PC and status flags. Native address space is 16 bit; external memory is accessed through expansion interfaces. Documented instruction functionality is distinct from original bus-cycle accuracy. Reduced composite operations include SLO (ASL/ORA), RLA (ROL/AND), SRE (LSR/EOR), RRA (ROR/ADC), DCP (DEC/CMP), ISC (INC/SBC), LAX and SAX. Decimal ARR applies NMOS-model decimal adjustment after AND and rotate. Unstable instructions use a deterministic model, not a guarantee of matching every original chip.

## 4. MR138 and Zero Circle

Proposed 138 banks of 64 x 64 weights yield 565,248 positions (552 KiB at eight bits). Proposed 256 MAC lanes per bank yield 35,328 lanes. At 240 MHz the ideal ceiling is 8.47872 TMAC/s or 16.95744 TOPS counting multiply and add separately; this is not achieved or measured throughput. A 24-bit signed accumulator can hold a 64-term signed eight-bit dot product. Local operand reuse is required. A single digital MAC reference does not establish a physical 138-bank array.

Zero Circle is the project name for integer reduction and calibrated modulation. A proposed conductance model is G(n)=G0+n*Gstep, I=V*G, n=round((I-I0)/Istep). ADC/DAC noise, settling, drift and quantization must be characterized. ECO energy is E=integral(V*I dt); compare energy per correct operation including calibration and conversion. No nuclear process is required and no new physical law is demonstrated. ROM stores control instructions; the analog circuit must physically perform measurement. Digital fallback preserves correctness when recovery is unreliable.

## 5. Graphics and memory

CoROM schedules graphics commands; G64 provides basic triangle rasterization. Full projection, clipping, depth, textures and lighting remain incomplete. DMA is an autonomous 32-bit transfer engine with alignment, error and backpressure checks. Standalone verification is not full memory-controller integration. A 640 x 480 RGB565 frame occupies 614,400 bytes (600 KiB); double buffering requires 1,200 KiB. VGA timing uses 800 x 525 total clocks, 25.175 MHz pixel clock and approximately 59.94 Hz refresh. This is progressive, not 480i. Scanout at 60 Hz requires approximately 36.9 MB/s active pixel data, excluding other traffic. Larger signage resolutions require separate bandwidth and display-interface qualification.

## 6. Simulation and benchmarking

Open `simulation_assumption.html` locally in a browser. Six comparison boxes represent original 6502, ESP32 reference, signage reference and the three T32 profiles. Increase scene complexity from wireframe to dense signage and compare modeled FPS, cadence and resolution. Browser animation rate is not chip performance. Analytical throughput is limited by compute cycles, memory bandwidth and display refresh. Report assumptions alongside each result; do not publish modeled FPS as measured silicon performance.

## 7. Integration and release gates

1. Verify CPU bus traces against NMOS reference traces: dummy accesses, page crossing, interrupt timing and read-modify-write behavior.
2. Connect clock profiles, ROM, DMA, CoROM, G64 and MR138 to the unified fabric; establish arbitration and error recovery.
3. Verify MMIO and FIFO protocol end to end with the actual board mapping.
4. Characterize analog MR138 transfer curves, settling, temperature drift and calibration residuals.
5. Complete renderer and check framebuffer output against golden images.
6. Select FPGA/device and actual clock primitives; synthesize, place and route. Check setup/hold, CDC and reset crossings.
7. Measure physical video timing and memory throughput; validate power, thermal behavior and all frequency profiles.
8. For ASIC, select foundry PDK, implement layout, run DRC/LVS, extraction and signoff before tapeout. No fabrication qualification is claimed.

## 8. Glossary

- RTL: register-transfer level hardware description.
- MMIO: memory-mapped input/output.
- CDC: clock-domain crossing.
- MAC: multiply-accumulate.
- DMA: direct memory access.
- ROM: read-only memory.
- G64: project rasterizer subsystem.
- CoROM: project graphics scheduling subsystem.
- ClockMax: project cadence/profile controller.
- MR138: proposed MicroResistor arithmetic architecture.
- FastBoot: native 6502 startup firmware.
- RGB565: 16-bit color, 5 red, 6 green and 5 blue bits.
- DRC/LVS: design rule checking/layout versus schematic.

## 9. Repository technical reference annexes

The following sections preserve project-local engineering documentation. Historical clock targets and experimental register maps may differ; the R7.18 profile and real-board transport documentation take precedence for their respective interfaces. Archived reports describe their original test scope, not new testing performed for this README.

### Archive: README.md

# TAMA-T32 R7.3
Read QUALIFICATION.txt for actual results and scope. Slang compile script and Verilator runner included, plus original Windows Icarus scripts (not executed). FABRICATION_REVIEW.md remains applicable. Not production qualified. Full processor integration outstanding.


### Archive: R74_ROM_INTEGRATION.md

# TAMA-T32 R7.4 FastBoot
Native NMOS 6502 ROM, 8 KiB at E000-FFFF, reset vector E000. Built with py65 1.2.0 assembler and executed using its 6502 emulator with a modeled status/command port. Boot submits four static commands, then idles. Diagnostic zero-page F0: A5 means accepted by ingress in the model (not rendered); E1 means timeout or sticky error. IRQ/NMI stub RTI; no complete interrupt driver. No clock register touched.
## Speed
Prior indexed copy loop: 32*(4+5+2+2+3)-1 = 511 cycles assuming no indexed load page crossing. New static descriptor: 32 absolute stores (128 cycles) plus 2 cycles per distinct byte value (3 to 6 distinct values in these descriptors). This is 134-140 cycles for writes, not total boot; modeled end-to-end boot 982 cycles. Bounded polling timeout about 1.502475 seconds at 1 MHz when stuck. No physical speed claim.
## Integration
Opcode 50 scene clear/list load, 02 clear framebuffer, 10 pixel, 52 replay. Pixel index is little-endian bytes 8-11 and RGB565 color bytes 12-13; clear color also bytes 12-13. G64 reference only supports CLEAR/PIXEL; other commands fault. RTL test replays descriptors exported by native emulator through bus and scheduler into actual pixel write logic and a testbench 16384-pixel RAM, two frames. Not simultaneous CPU/RTL co-simulation. No full G64 triangle engine, MR138, DMA controller, scanout or native HDL CPU core. Physical CDC and timing still outstanding. At 240 MHz ideal clear of 307200 pixels at one accepted write per clock takes 1.28 ms excluding overhead; actual bandwidth and timing unverified.
## Build
python -m pip install py65==1.2.0
python build_rom.py
python test_rom.py
RUN_VERILATOR.sh uses Verilator 5.54 and C++20. No Icarus result. Existing manufacturing review remains applicable. Not a fabrication release.


### Archive: R75_NATIVE_INTEGRATION.md

# R7.5 native boot integration
Verilator build and simulation passed without disabling HDL warnings. Original 8 KiB R7.4 ROM runs on original RTL boot-subset core at simulated 1 MHz; actual G64 CLEAR/PIXEL engine accepts commands via asynchronous FIFO and CoROM replay. Two 16384-pixel frames, 32770 writes, red pixel 12345, black first and last pixels verified. Frame buffer is a testbench sink, not integrated DMA. 923 us simulation time is not a hardware benchmark or cycle-accurate NMOS timing.
CPU subset: SEI CLD TXS DEX DEY SEC CLC RTS LDA immediate/absolute/zero page LDX LDY immediate AND CMP immediate BNE BEQ BCC BCS STA absolute/zero page JSR JMP absolute. No IRQ/NMI, RTI, arithmetic completeness or cycle accuracy. Unsupported opcodes halt. ROM E000-FFFF; RAM 0000-01FF; graphics D300-D3FF. Stop and VSYNC are already GPU-domain inputs. Physical CPU, full G64, physical MR138, DMA/display, timing and fabrication remain outstanding.


### Archive: R76_STATUS.md

# R7.6 extension status
Preserves R7.5 native boot RTL and ROM; adds 14 opcode encodings (NOP, INX, INY, TAX, TAY, TXA, TYA, TSX, CLI, SED, ORA/EOR/CPX/CPY immediate). Native boot regression passes; added opcodes not individually tested. No full 6502 claim: indexed/indirect addressing, ADC/SBC including decimal, shifts, stack/interrupt completeness, read-modify-write and cycle accuracy still missing.
New triangle engine uses signed 16-bit screen coordinates and inclusive edge tests. It scans the entire viewport for each triangle; no depth, texture, projection, top-left rule or 3D pipeline. Single-lane digital signed MAC is not physical MR138 nor 138 banks. Framebuffer double-bank sink and ready/valid scanout share one clock; no external DMA bus, display timing or full initialization guarantee. Test writes six covered pixels and checks first output only. Before swap, clear all pixels when using a fresh buffer. These new blocks are not wired into native SoC. No physical PDK/FPGA/CDC/timing/fabrication claims. Existing FABRICATION_REVIEW.md applies.


### Archive: R77_STATUS.md

# R7.7 documented NMOS 6502
151 official encodings, 56 mnemonics, 13 modes. Verilator differential test against py65 1.2.0: 9664 randomized opcode cases, 262144 decimal ADC/SBC cases, 128 IRQ/NMI cases. All 271936 passed. Checks instruction state and architectural writes, not cycle timing or undocumented instructions. Native ROM regression passed two frames and 32770 pixel writes. IRQ/NMI are tied inactive in SoC pending peripheral interrupt controller. The original boot core is retained for history only. Run TEST_6502.cmd (Icarus not tested here) or RUN_VERILATOR.sh (Verilator). Vector file is included; regenerate via generate_vectors.py with py65 installed. External DMA, physical display timing, complete accelerator integration, physical CDC, timing closure and fabrication remain open. Prior logs and documents are retained as historical evidence, not claims of R7.7 physical qualification.


### Archive: R79_STATUS.md

R7.9: Eight unstable encodings added as a deterministic T32 profile, not analog NMOS reproduction. Magic byte parameter defaults to EE. Masked stores use original base high byte plus one; on crossing replace effective high byte with stored data. LAS updates A/X/SP. 12 JAM encodings retain unsupported-opcode reset-only halt. ARR decimal mode still traps. Prior DMA simulation logs retained. New unstable instruction behavioral verification outstanding unless separately logged. Current FastBoot ROM retained unchanged. Source references: https://www.nesdev.org/wiki/Visual6502wiki/6502_Unsupported_Opcodes and https://www.nesdev.org/wiki/CPU_unofficial_opcodes .


### Archive: R710_STATUS.md

Decimal ARR implemented using AND, rotate, pre-adjust N/Z/V, separate low/high decimal corrections. Testbench covers every A, immediate and carry combination; see actual arr logs. Reference: https://6502.org/users/andre/petindex/local/64doc.txt . Other unstable behavior, physical timing and fabrication remain open.


### Archive: R711_STATUS.md

Added VGA timing generator and directed unstable opcode verification. See current logs. Physical pixel clock 25.175 MHz target, totals 800x525. Remaining: framebuffer clock-domain bridge, full renderer depth/texture/projection, full SoC, MR138 physical array, target FPGA constraints and board, CDC physical analysis, PDK layout DRC LVS and fabrication. Original NMOS bus cycle accuracy not implemented.


### Archive: R712_PHYSICAL_QUALIFICATION.md

# R7.12 physical qualification gates (not signoff)
Display: fixed testbench sampling at reset release; verified all 420000 pixel clocks, 307200 active pixel addresses, 50400 HSYNC low clocks, 1600 VSYNC low clocks and one frame tick. Original RTL unchanged. Actual board test still requires clock source, RGB565 DAC or digital transmitter, blanking, pixel-data latency alignment and framebuffer CDC. At 25.175 MHz the nominal refresh is 59.940476 Hz.
MR138: current digital reference is a single MAC, not a physical resistor array. Proposed 138 banks x 64 x 64 = 565248 positions. Define conductance range, signed-weight representation, programming mechanism, resistance variation, temperature/voltage corners, ADC/DAC ENOB and settling, calibration, read disturb, and error tolerance before selecting physical macros. No physical MR138 parameters have been measured.
CDC: inventory CPU/GPU FIFO Gray pointers, resets, stop, VSYNC, DMA and future MR138/display interfaces. Check synchronizer release and placement, bus skew and max delay on Gray paths, handshake coherency, and reset-domain crossings. Do not apply blanket asynchronous exceptions that mask bus delay constraints. No routed netlist or physical CDC report exists.
FPGA: choose device and board, memory interface/IO standards, pin assignments and PLL clocks, synthesize, place, route, then run PHYSICAL_REPORTS.tcl on the routed DCP. Acceptance: nonnegative setup and hold slack at required corners, no unexplained unconstrained paths or unsafe CDC, route complete. 240/250 MHz targets remain unqualified. Vivado, Quartus, Yosys, nextpnr, OpenROAD and KLayout were not available on PATH in this run.
ASIC: select foundry PDK and package, characterize MR138 analog macro and SRAM/ROM, integrate complete SoC, floorplan, power grid, clock tree, routing, extraction, STA, IR/EM, DRC, LVS, antenna and density checks, production test, then release GDS/OASIS only after foundry signoff. SKY130/OpenROAD is a candidate digital prototype flow, not a guarantee of frequency or analog compatibility.
Remaining architecture: full G64 depth/texture/projection, full SoC, original NMOS bus cycles, exhaustive unstable opcode qualification. No fabrication or board-level tests performed.
References: AMD UG949 Report CDC and Defining Clock Groups and CDC Constraints; AMD UG906 Report Timing Summary; OpenROAD Flow Scripts FlowTutorial and KLayoutPythonDecks.


### Archive: R716_STATUS.md

Shared 250 MHz target master, CPU enable every 250 ticks, accelerator enable every tick. 4 KiB ROM sequencer, synchronous prefetch and backpressure. ce is a transaction enable: downstream must use cmd_valid and cmd_ready; when ce low no transaction occurs. Demo ROM only dispatches operations, does not implement analog processing. FastBoot unchanged, CPU core not yet adapted to CE, SoC not integrated. No physical timing claims. Logs document actual simulation.


### Archive: R717_STATUS.md

Replaces fixed 250 MHz proposal with 240 MHz master, default 80 MHz enable (every third tick), signage 240 enable every tick, legacy 1 MHz every 240 ticks. Peripheral enable fixed at 80 MHz. Existing 250 MHz cadence files retained as historical only. New profile RTL standalone; connect CE to every stateful accelerator, CPU and ROM before using in SoC. Do not gate clocks with CE; memory and handshake side effects must also be qualified. API header/example declarations only, no board HAL. Physical qualification input must be tied low until verified. ESP32 classic CPU commonly defaults to 240 MHz, 80 MHz is a chosen T32 economy base, not universal ESP32 default. Native 8-bit execution does not equal ESP32 throughput. Analog measurement ready and pixel clock independent.


### Archive: R718_STATUS.md

Current clock profile RTL uses 480 MHz master target; default 160, economy 80, unlocked 240, legacy 1 and peripheral 80. Verilator profile test passed. No physical timing or full SoC CE integration. HTML uses explicit synthetic modeling assumptions and illustrative Canvas demos, not measured hardware. Older clock profiles are historical.


### Archive: PINOUT_MEMORY.md

# Logical interface and memory map
CPU clock, GPU clock, global reset_n; CPU bus select/write/address[7:0]/data[7:0]; GPU ready/valid/command[255:0]; engine ready/valid/done/error; VSYNC, swap, fault, frame counter. Physical pin numbers TBD.
D320-D33F command bytes; D340 commit; D341 status; D342 discard/clear. D100 MR138, D200 CoROM, D300 G64, D400 pulse, D500 reduction, D600 DMA proposed blocks.


### Archive: CDC_TIMING.md

# Timing and CDC
CPU period 1000 ns, proposed GPU period 4.167 ns, MR138 period 4 ns. Synchronize reset deassertion independently; global reset flushes FIFO. Preserve Gray pointer synchronizers. Bind max datapath delay and bus skew constraints to source Gray registers and first-stage synchronizers; use <=4.167 ns as conservative target for CPU/GPU crossings; verify actual tool constraints and do not mask with blanket clock groups. Verify dual-clock RAM inference, synchronizer placement, MTBF, and reset recovery/removal. Stop and VSYNC must be synchronized before scheduler. No physical constraints signed off.


### Archive: FABRICATION_REVIEW.md

# TAMA-T32 R7.2 fabrication review
Status: engineering prototype, not fabrication release.

| Area | Known requirement | Missing specification / acceptance evidence |
|---|---|---|
| CPU | Native 6502 at 1 MHz | Complete core RTL, opcode and interrupt verification |
| Clock | GPU 240 MHz, MR138 250 MHz targets | PLL, jitter, clock tree, PVT timing reports |
| Process | ASIC or FPGA | Foundry PDK, node, standard-cell libraries, qualified macros |
| Power | Separate domain concept | Rail voltages, current budgets, sequencing, IR drop, EM, decoupling |
| I/O | Logical memory-mapped interface | Pin numbers, package, IO levels, drive strength, ESD, pad ring |
| Memory | FIFO 8 KiB, scene 8 KiB | SRAM macro selection, capacity, timing, byte enables, BIST |
| Video | RGB565 640x480 target | Scanout, pixel clock, blanking, physical output, DMA arbitration |
| Graphics | Command scheduler and address resizer | Actual G64 rasterizer, framebuffer, MR138 integration |
| Analog | MR138 design concept | Resistor tolerance, transistor models, ADC/DAC, calibration, noise, PVT |
| Mechanical | No package selected | Die size, package outline, pitch, land pattern, tolerances, thermal path |
| Test | Three testbenches | Simulation logs, DFT, scan, ATPG, production test limits |
| Physical | No layout | Floorplan, routing, GDSII/OASIS, DRC/LVS, extracted STA |
| Reliability | Protection intended | Temperature ratings, ESD/latchup, aging and qualification plan |

## Derived requirements
CPU period 1000 ns; CoROM/G64 4.1667 ns; MR138 4 ns. Target values, not timing results.
640x480 RGB565 single framebuffer 614400 bytes; double framebuffer 1228800 bytes.
Minimum full-frame write and scanout read at 60 fps: 73728000 B/s. Textures, depth, resizer reads and arbitration add traffic.
FIFO and retained scene RAM each 8192 bytes; staging plus prefetched output 64 bytes; validity mask 4 bytes. Does not include core or graphics storage.

## Release gates
1. Complete RTL integration and behavioral regression including errors, resets, stop and backpressure.
2. Select FPGA device and speed grade; synthesize and map memories.
3. Verify CDC and static timing after placement and routing. No blanket exceptions that mask Gray pointer delay constraints.
4. Demonstrate actual video, compute and pulse engine operation before performance claims.
5. Select ASIC PDK and package; complete power, timing, DFT and physical verification.
6. Generate manufacturer-approved fabrication drawings and production test plan. Do not order masks from this package alone.


### Archive: MACHINING.md

# TAMA-T32 R7.1 engineering traveler (preliminary)
Not a fabrication release. Native 6502 at 1 MHz; CoROM/G64 240 MHz and MR138 250 MHz are unqualified targets.
## Architecture
CPU bus -> byte staging -> asynchronous FIFO -> retained scheduler -> external G64/MR138 execution interface -> framebuffer / display. Resizer is a separate address generator, not yet integrated.
## Hardware requirements
256 x 256-bit FIFO RAM and 256 x 256-bit scene RAM; 32-byte staging and prefetch registers. RGB565 640x480 double buffer requires 1,228,800 bytes. At 60 FPS minimum combined write/read traffic is 73.728 MB/s excluding texture/depth.
## Fabrication traveler
1. Choose FPGA and board; record part, speed grade, voltage and package.
2. Compile and simulate each module; integrate CPU, MR138, G64, DMA and display controller.
3. Synthesize and review RAM inference and constraints.
4. Place/route; verify setup, hold, reset recovery and CDC.
5. Characterize electrical, thermal and memory behavior.
6. For ASIC, select foundry PDK, standard cells, SRAM macros, IO/ESD, DFT, power grid, physical verification DRC/LVS and signoff STA.
## Mechanical fields (manufacturer to define)
Package type, pin count, pitch, die dimensions, substrate, pad coordinates, mounting dimensions, tolerances, thermal resistance: TBD. No machine-ready drawing or GDSII exists.
## Release gates
HDL compile/simulation, integration, CDC, timing, thermal tests, package drawings, physical verification and production qualification must pass before release.


### Arduino reference: README.md

# TamaT32 Arduino library template
R7.18 profiles: economy 80 MHz, standard 160 MHz, signage 240 MHz, legacy 1 MHz. Sketches use a mock backend by default; selecting a profile does not change the host board's real clock. The namespaced API avoids collision with ESP32's own clock functions. This is a library scaffold, not a complete Arduino board core or compiler toolchain. BoardTransport callbacks must implement the verified T32 register/handshake protocol; never assert physical qualification before timing closure. Graphics command encoding follows R7.x G64 CLEAR/PIXEL descriptor convention; check integration register map against the final RTL. No Wi-Fi/Bluetooth implementation included.
Install: extract TamaT32 into Arduino sketchbook libraries directory, then open examples/SyntaxTemplate or examples/CadenceTest. Select an installed Arduino-compatible board to run the mock and use Serial Monitor at 115200 baud. Actual T32 board support requires a compiler, startup code, upload tool and HAL. Host test command: g++ -std=c++11 -Isrc src/TamaT32.cpp tests/host_test.cpp -o host_test && ./host_test.


### Arduino reference: BOARD_INTEGRATION.md

ClockMax proposed $D500-$D505: ID 54, active MHz, target MHz, key A5 for signage, commit 1, status bit0 busy bit1 accepted bit2 rejected (sticky). Graphics uses existing $D320-$D33F, $D340-$D342. Pixel index is byte offset 8, color offset 12, corrected to match existing G64 RTL. Submit success means FIFO acceptance, not scanout completion. Poll budget is iterations, not wall time. Timeout after commit is indeterminate: do not blindly retry. Single writer only; no ISR reentry. BoardTransport callbacks remain available for external adapters. NativeByteBus only on actual mapped T32; Arduino example guarded by T32_NATIVE_MMIO. RTL bridge expects synchronous master-clock bus transactions; CPU bus CDC/adaptation, quiescent detection and qualification input must be implemented at SoC top. Tie qualified_240 low until physical qualification. Bridge lint only, no physical tests or full RTL integration. Host fake-bus tests are not actual board access.


### Arduino reference: src/TamaT32.h

```cpp
#pragma once
#include <stdint.h>
#include <stdbool.h>
namespace tama {
struct Command { uint8_t bytes[32]; };
class Transport { public: virtual ~Transport() {};
 virtual bool clockRequest(uint32_t mhz,bool unlock)=0;
 virtual uint32_t frequency()=0;
 virtual bool submit(const Command& cmd)=0;
};
class MockTransport : public Transport { uint32_t mhz_=160; bool qualified_; public:
 uint32_t accepted=0; Command last={};
 explicit MockTransport(bool qualified=true):qualified_(qualified){}
 bool clockRequest(uint32_t mhz,bool unlock) override;
 uint32_t frequency() override {return mhz_;}
 bool submit(const Command& cmd) override {last=cmd;accepted++;return true;}
};
// Hardware transport is deliberately unbound until MMIO and CDC integration are verified.
class BoardTransport : public Transport { public:
 typedef bool (*ClockFn)(uint32_t,bool); typedef uint32_t (*ReadFn)(); typedef bool (*SubmitFn)(const Command&);
 BoardTransport(ClockFn c,ReadFn r,SubmitFn s):clock_(c),read_(r),submit_(s){}
 bool clockRequest(uint32_t m,bool u) override {return clock_ && clock_(m,u);}
 uint32_t frequency() override {return read_?read_():0;}
 bool submit(const Command& c) override {return submit_ && submit_(c);}
 private: ClockFn clock_;ReadFn read_;SubmitFn submit_;
};
class Driver {Transport* io_=nullptr; public:
 void begin(Transport& t){io_=&t;}
 bool setCpuFrequencyMhz(uint32_t mhz);
 uint32_t getCpuFrequencyMhz(){return io_?io_->frequency():0;}
 bool unlockSignage(){return io_&&io_->clockRequest(240,true);}
 bool legacy(){return setCpuFrequencyMhz(1);}
 bool clear(uint16_t rgb565);
 bool pixel(uint32_t index,uint16_t rgb565);
 bool submit(const Command& c){return io_&&io_->submit(c);}
};
extern Driver T32;
inline bool setCpuFrequencyMhz(uint32_t m){return T32.setCpuFrequencyMhz(m);}
inline uint32_t getCpuFrequencyMhz(){return T32.getCpuFrequencyMhz();}
inline bool t32UnlockSignage(){return T32.unlockSignage();}
inline bool t32SetLegacyMode(){return T32.legacy();}
}

```

### Arduino reference: src/T32Mmio.h

```cpp
#pragma once
#include "TamaT32.h"
namespace tama {
struct ByteBus {
 virtual ~ByteBus(){}; virtual uint8_t read(uint16_t)=0; virtual void write(uint16_t,uint8_t)=0;
};
// Native mapped bus only. Do not instantiate on an ordinary Arduino/ESP32.
class NativeByteBus:public ByteBus { public:
 uint8_t read(uint16_t a) override {return *reinterpret_cast<volatile uint8_t*>(static_cast<uintptr_t>(a));}
 void write(uint16_t a,uint8_t v) override {*reinterpret_cast<volatile uint8_t*>(static_cast<uintptr_t>(a))=v;}
};
class MmioTransport:public Transport { public:
 enum class Error:uint8_t {None,NotReady,Timeout,Rejected,Invalid,GraphicsError,Indeterminate};
 enum :uint16_t {ClockId=0xd500,ClockActive=0xd501,ClockTarget=0xd502,ClockKey=0xd503,ClockCommit=0xd504,ClockStatus=0xd505,GraphicsData=0xd320,GraphicsCommit=0xd340,GraphicsStatus=0xd341,GraphicsClear=0xd342};
 explicit MmioTransport(ByteBus& b,uint32_t polls=100000):bus(b),limit(polls){}
 Error lastError()const{return err;}
 bool clockRequest(uint32_t,bool) override;
 uint32_t frequency() override;
 bool submit(const Command&) override;
 private: ByteBus& bus;uint32_t limit;Error err=Error::None;bool fail(Error e){err=e;return false;}
};
}

```

### Arduino reference: examples/SyntaxTemplate/SyntaxTemplate.ino

```cpp
#include <TamaT32.h>
tama::MockTransport backend; // Replace with a verified BoardTransport on T32 hardware.
void setup(){
 Serial.begin(115200); tama::T32.begin(backend);
 tama::setCpuFrequencyMhz(80); // Economy
 tama::setCpuFrequencyMhz(160); // Standard
 if(tama::t32UnlockSignage()) { // Qualified 240 MHz request
   Serial.println("Mock signage profile selected");
   tama::T32.clear(0x001f);
 }
 Serial.println(tama::getCpuFrequencyMhz());
}
void loop(){ delay(1000); }

```

### Arduino reference: examples/CadenceTest/CadenceTest.ino

```cpp
#include <TamaT32.h>
tama::MockTransport backend(true), unqualified(false);
unsigned failures=0;
void check(bool pass,const char* name){Serial.print(pass?"PASS ":"FAIL ");Serial.println(name);if(!pass)failures++;}
void setup(){Serial.begin(115200);tama::T32.begin(backend);
 check(tama::getCpuFrequencyMhz()==160,"default 160");
 check(tama::setCpuFrequencyMhz(80)&&tama::getCpuFrequencyMhz()==80,"80 MHz");
 check(tama::setCpuFrequencyMhz(160)&&tama::getCpuFrequencyMhz()==160,"160 MHz");
 check(tama::t32UnlockSignage()&&tama::getCpuFrequencyMhz()==240,"240 MHz unlock");
 check(!tama::setCpuFrequencyMhz(250),"reject 250");
 check(tama::T32.clear(0xf800)&&tama::T32.pixel(123,0x07e0)&&backend.accepted==2&&backend.last.bytes[0]==0x10,"graphics commands");
 check(tama::t32SetLegacyMode()&&tama::getCpuFrequencyMhz()==1,"legacy 1");
 tama::T32.begin(unqualified);check(!tama::t32UnlockSignage()&&tama::getCpuFrequencyMhz()==160,"qualification rejection");
 Serial.print("Failures: ");Serial.println(failures);
}
void loop(){}

```

### Arduino reference: examples/BoardTransportTemplate/BoardTransportTemplate.ino

```cpp
#include <T32Mmio.h>
// Define T32_NATIVE_MMIO only in a verified T32 board core, never on an ESP32.
#ifdef T32_NATIVE_MMIO
tama::NativeByteBus bus;
tama::MmioTransport hardware(bus);
#endif
void setup(){Serial.begin(115200);
#ifdef T32_NATIVE_MMIO
 tama::T32.begin(hardware);if(tama::getCpuFrequencyMhz()==0){Serial.println("ClockMax absent");return;}
 if(tama::t32UnlockSignage()){Serial.println("240 MHz request acknowledged");tama::T32.clear(0x001f);tama::T32.pixel(123,0x07e0);}else Serial.println("Clock request rejected or timed out");
#else
 Serial.println("Hardware transport disabled; native T32 board core required");
#endif
}
void loop(){}

```

### Arduino reference: HOST_TEST.log

```text
PASS host driver mock tests
PASS MMIO clock, unlock, pixel packing, reject, timeout

```

## 10. Artifact inventory

| File | Bytes |
|---|---:|
| `T32_Arduino_Driver_Template.zip` | 4,142 |
| `T32_Arduino_Real_Board_Transport.zip` | 9,357 |
| `T32_R6_command_queue.zip` | 7,374 |
| `T32_R7_10_decimal_ARR.zip` | 1,450,136 |
| `T32_R7_11_qualification.zip` | 1,454,219 |
| `T32_R7_12_display_qualification.zip` | 1,457,750 |
| `T32_R7_16_cadence_ROM.zip` | 1,460,978 |
| `T32_R7_17_ESP32_cadence.zip` | 1,464,508 |
| `T32_R7_18_graphics_cadence.zip` | 1,469,614 |
| `T32_R7_1_compile_review.zip` | 12,679 |
| `T32_R7_1_machining_test_package.zip` | 16,531 |
| `T32_R7_2_fabrication_review.zip` | 22,548 |
| `T32_R7_3_verified_subsystem.zip` | 27,039 |
| `T32_R7_4_FastBoot_integration.zip` | 37,483 |
| `T32_R7_5_native_core_integration.zip` | 43,560 |
| `T32_R7_6_graphics_compute_extension.zip` | 50,364 |
| `T32_R7_7_full_6502.zip` | 1,452,385 |
| `T32_R7_9_unstable_opcodes.zip` | 1,448,022 |
| `T32_R7_autonomous.zip` | 11,327 |
| `T32_R8_clock_profile.zip` | 1,661 |
| `T32_graphics_benchmark_package.zip` | 3,740 |
| `T32_revision_sources.zip` | 7,490 |

## 11. Verification log excerpts

These are retained simulation records, not physical measurements.

### cpu_sim.log

```text
PASS 271936 independent py65 differential cases
- tb_6502_vectors.sv:35: Verilog $finish
- S i m u l a t i o n   R e p o r t: Verilator 5.54
- Verilator: $finish at 60ms; walltime 6.981 s; speed 8.591 ms/s
- Verilator: cpu 4.152 s on 1 threads; allocated 2 MB

```

### native_r77_sim.log

```text
PASS native ROM boot, two frames, 32770 pixel writes
- tb_t32_native_soc.sv:9: Verilog $finish
- S i m u l a t i o n   R e p o r t: Verilator 5.54
- Verilator: $finish at 942us; walltime 0.230 s; speed 4.090 ms/s
- Verilator: cpu 0.151 s on 1 threads; allocated 2 MB

```

### arr_sim.log

```text
PASS decimal ARR 131072 cases
- tb_arr.sv:12: Verilog $finish
- S i m u l a t i o n   R e p o r t: Verilator 5.54
- Verilator: $finish at 16ms; walltime 1.312 s; speed 11.989 ms/s
- Verilator: cpu 0.800 s on 1 threads; allocated 2 MB

```

### tb_unstable_sim.log

```text
PASS eight unstable opcode directed cases
- tb_unstable.sv:8: Verilog $finish
- S i m u l a t i o n   R e p o r t: Verilator 5.54
- Verilator: $finish at 1us; walltime 0.000 s; speed 12.812 ms/s
- Verilator: cpu 0.000 s on 1 threads; allocated 2 MB

```

### dma_sim.log

```text
PASS DMA copy stalls overlap alignment overflow zero response error
- tb_external_dma.sv:10: Verilog $finish
- S i m u l a t i o n   R e p o r t: Verilator 5.54
- Verilator: $finish at 1us; walltime 0.000 s; speed 11.596 ms/s
- Verilator: cpu 0.000 s on 1 threads; allocated 2 MB

```

### display_r712_sim.log

```text
PASS VGA 640x480 timing 420000 clocks
- tb_display_timing.sv:4: Verilog $finish
- S i m u l a t i o n   R e p o r t: Verilator 5.54
- Verilator: $finish at 4ms; walltime 0.389 s; speed 10.786 ms/s
- Verilator: cpu 0.229 s on 1 threads; allocated 2 MB

```

### r718_sim.log

```text
PASS default 160, economy 80, signage 240, legacy 1, fixed peripheral 80, unlock and qualification
- tb_clock_profiles.sv:7: Verilog $finish
- S i m u l a t i o n   R e p o r t: Verilator 5.54
- Verilator: $finish at 15us; walltime 0.004 s; speed 3.653 ms/s
- Verilator: cpu 0.004 s on 1 threads; allocated 2 MB

```

## 12. License reminder

CC BY-NC-ND 4.0 International — https://creativecommons.org/licenses/by-nc-nd/4.0/ . The official legal code governs; archival excerpts retain any applicable original notices and rights.
