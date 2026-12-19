| **Feature**                   | **x64 (x86-64 / AMD64)**                                | **SPARC (V9, 64-bit)**                                                                 | **AArch64 (ARMv8-A+)**                                       |
| ----------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Origin**                    | AMD in 1999–2003, extending Intel's x86                 | Sun Microsystems in 1987; V9 is from 1993                                              | ARM Holdings in 2011                                         |
| **ISA style**                 | CISC (decoded into RISC-like micro-ops inside the chip) | RISC                                                                                   | RISC                                                         |
| **Instruction length**        | Variable, 1–15 bytes                                    | Fixed, 4 bytes                                                                         | Fixed, 4 bytes                                               |
| **General-purpose registers** | 16 (32 with Intel APX)                                  | 32 visible at a time, taken from a large set of windowed registers                     | 31, plus a zero register or stack pointer                    |
| **Register windows**          | No                                                      | Yes (overlapping in/local/out sets)                                                    | No                                                           |
| **Memory operands**           | ALU instructions can work directly on memory            | Load/store only                                                                        | Load/store only                                              |
| **Endianness**                | Little                                                  | Big (V9 can also use little-endian data)                                               | Bi-endian, almost always run little                          |
| **Memory model**              | TSO, a strong ordering model                            | TSO by default (PSO and RMO also defined)                                              | Weakly ordered; needs explicit barriers or acquire/release   |
| **Delayed branches**          | No                                                      | Yes (branch delay slot)                                                                | No                                                           |
| **Condition codes**           | FLAGS register, set by most ALU instructions            | Condition codes, set only by instructions that ask for it (`cc` variants)              | NZCV flags, set only by `S`-suffixed instructions            |
| **SIMD / vector**             | SSE, AVX, AVX2, AVX-512, AMX                            | VIS 1–4 (small)                                                                        | NEON (128-bit), SVE/SVE2 (128 to 2048-bit)                   |
| **Virtual address space**     | 48-bit (57-bit with 5-level paging)                     | Depends on the implementation (up to 64-bit)                                           | 48-bit (52-bit with LVA)                                     |
| **Licensing**                 | Owned by Intel and AMD; effectively closed              | Open standard from SPARC International                                                 | Licensed by ARM                                              |
| **Main vendors**              | Intel, AMD                                              | Oracle/Sun, Fujitsu                                                                    | Apple, Qualcomm, AWS (Graviton), Ampere, NVIDIA, MediaTek    |
| **Typical uses**              | Desktops, laptops, servers, HPC                         | Legacy Solaris servers, mainframe-class Unix                                           | Phones, tablets, Macs, cloud servers, embedded, HPC (Fugaku) |
| **Main OS support**           | Windows, Linux, macOS (Intel), BSDs                     | Solaris, Linux (limited), OpenBSD/NetBSD                                               | Linux, Android, iOS/macOS, Windows on ARM, BSDs              |
| **Status (2026)**             | Dominant on PCs and servers                             | Legacy; Oracle stopped new SPARC development around 2017, and Fujitsu has moved to ARM | Growing fast in servers and PCs, dominant on mobile          |
| **Power efficiency**          | Moderate                                                | Moderate                                                                               | High (a key reason it is spreading)                          |

**Main differences:**

- **x64** keeps backward compatibility with x86 at the cost of a complicated decoder. It has the largest software ecosystem and a strong memory model that makes concurrent code easier to write.
- **SPARC** is best known for register windows, which made function calls cheap but made context switches costlier. It is now a legacy architecture.
- **AArch64** is a clean redesign, not an extension of 32-bit ARM. Its fixed-length instructions and weak memory model help it scale and save power, but porting concurrent code to it needs care with memory barriers.

Related: [[AArch64 LLVM Backend]], [[Backend]]
