# Feinix OS — Kernel Architecture & Bootloader Research

> **Project**: Feinix — An AI-first operating system
> **Date**: 2026-03-14

---

## Table of Contents

1. [Rust Microkernel Design](#1-rust-microkernel-design)
2. [Bootloader & Boot Process](#2-bootloader--boot-process)
3. [Memory Management](#3-memory-management)
4. [Tiered IPC — The Heart of Feinix](#4-tiered-ipc--the-heart-of-feinix)
5. [Driver Model](#5-driver-model)
6. [Scheduling](#6-scheduling)
7. [Filesystem — Initial Implementation](#7-filesystem--initial-implementation)
8. [Development Environment & Tooling](#8-development-environment--tooling)

---

## 1. Rust Microkernel Design

### Why Rust for a Kernel?

| Property               | C/C++      | Rust                  | Impact                                          |
| ---------------------- | ---------- | --------------------- | ----------------------------------------------- |
| Memory safety          | Manual     | Compile-time enforced | Eliminates ~70% of CVEs (Microsoft/Google data) |
| Concurrency safety     | Manual     | Ownership + Send/Sync | No data races by default                        |
| Zero-cost abstractions | C++ only   | Yes                   | No performance penalty for safety               |
| no_std support         | N/A        | Yes                   | Kernel-compatible, no runtime needed            |
| Inline assembly        | Yes        | `asm!` macro (stable) | Full hardware access                            |
| Package ecosystem      | Fragmented | Cargo + crates.io     | Superior dependency management                  |

### Existing Rust OS Kernels to Study

#### Redox OS (Primary Blueprint)

- **Repo**: https://gitlab.redox-os.org/redox-os/redox
- **Kernel**: ~25-30K lines of Rust
- **Architecture**: True microkernel — drivers, filesystem, networking all in userspace
- **IPC**: Scheme-based (`file:`, `tcp:`, `display:`) — every service is a URL scheme handler
- **Unsafe Rust**: ~5-8% of kernel code is `unsafe` (mainly hardware access, page tables, context switching)
- **What Feinix borrows**: Scheme-based service routing → MCP server routing. Redox's `scheme` concept maps almost 1:1 to "every service is an MCP server"

#### Theseus OS (Yale/Rice University)

- **Repo**: https://github.com/theseus-os/Theseus
- **Innovation**: Entire OS in safe Rust with cell-based architecture. Components can be live-swapped.
- **Unsafe**: < 3% of code
- **Key insight**: "Intralingual" design — using Rust's type system as an OS safety mechanism
- **What Feinix borrows**: Hot-swappable components = hot-swappable agents. Theseus proves you can replace OS components at runtime in Rust.

#### Tock OS (Embedded)

- **Repo**: https://github.com/tock/tock
- **For**: Embedded/IoT devices (ARM Cortex-M)
- **Innovation**: Grants system — hardware-backed memory isolation for userspace "capsules"
- **What Feinix borrows**: The grant/capability model for hardware access

#### Asterinas (2024)

- **Repo**: https://github.com/asterinas/asterinas
- **Innovation**: Frame kernel architecture — Linux-compatible but with safe Rust separation
- **What Feinix borrows**: Their approach to Linux ABI compatibility (useful if Feinix wants to run Linux binaries)

### How Much `unsafe` Is Actually Needed?

Based on analysis of existing Rust OS kernels:

| Area                    | Unsafe Required? | Why                                                     |
| ----------------------- | ---------------- | ------------------------------------------------------- |
| Boot/startup assembly   | Yes              | CPU mode switching, GDT/IDT setup                       |
| Page table manipulation | Yes              | Raw pointer writes to hardware-defined structures       |
| Context switching       | Yes              | Register save/restore, stack pointer manipulation       |
| Interrupt handlers      | Yes              | Interrupt descriptor table, inline assembly             |
| Port I/O (x86)          | Yes              | `in`/`out` instructions                                 |
| Memory-mapped I/O       | Yes              | Raw pointer access to device registers                  |
| DMA buffer setup        | Yes              | Physical memory addresses                               |
| Everything else         | **No**           | Scheduler, IPC, syscall dispatch, capability management |

**Target for Feinix**: < 5% unsafe code, confined to a `hw` module that abstracts all hardware access behind safe Rust interfaces.

### Async/Await in Kernel Space

**Is it viable?** Yes, with caveats.

- **Embassy**: Embedded async framework for Rust — proves async works in no_std environments
- **Fuchsia**: Uses async extensively in its Rust userspace services
- **Key challenge**: The async runtime (executor) must be custom — can't use tokio in a kernel
- **Recommendation for Feinix**:
  - Hardware Kernel: **No async** — interrupts and scheduling are inherently synchronous at this level
  - Userspace services (agent MCP servers): **Yes async** — use async for IPC, network I/O, agent communication
  - Custom executor based on io_uring-style completion rings

---

## 2. Bootloader & Boot Process

### Recommended: Limine Bootloader

| Bootloader      | Pros                                                               | Cons                                         | Verdict                |
| --------------- | ------------------------------------------------------------------ | -------------------------------------------- | ---------------------- |
| **Limine**      | Modern, simple protocol, supports x86_64 + ARM64, active community | Newer, less documentation                    | **Recommended**        |
| GRUB 2          | Ubiquitous, Multiboot 2, huge ecosystem                            | Complex, bloated, config is painful          | Good fallback          |
| rust-bootloader | Pure Rust, tight cargo integration                                 | x86_64 only, less mature                     | For prototyping        |
| Custom          | Full control                                                       | Massive effort, reimplements solved problems | Not recommended for v1 |

### Limine Boot Protocol

Limine provides a clean, modern boot protocol. The kernel receives:

```rust
// What Limine gives your kernel at boot:
struct BootInfo {
    memory_map: &[MemoryRegion],      // Physical memory layout
    framebuffer: FramebufferInfo,      // Display framebuffer (GOP/VBE)
    rsdp: *const RSDP,                // ACPI tables pointer
    kernel_address: VirtualAddress,     // Where the kernel is loaded
    hhdm_offset: u64,                  // Higher-half direct map offset
    smp: &[CpuInfo],                   // SMP (multi-core) info
    modules: &[Module],                // Loaded modules (initrd, etc.)
    boot_time: u64,                    // UNIX timestamp
}
```

### Complete Boot Sequence for Feinix

```
┌──────────────────────────────────────────────────────┐
│ UEFI Firmware (0-1s)                                  │
│ ├── POST, hardware init, secure boot verification     │
│ └── Loads Limine from EFI System Partition            │
├──────────────────────────────────────────────────────┤
│ Limine Bootloader (1-2s)                              │
│ ├── Reads limine.cfg                                  │
│ ├── Loads Feinix kernel ELF binary                    │
│ ├── Loads initrd (initial ramdisk with core agents)   │
│ ├── Sets up 4-level page tables, enters long mode     │
│ ├── Passes BootInfo struct to kernel                  │
│ └── Jumps to kernel entry point                       │
├──────────────────────────────────────────────────────┤
│ Feinix Hardware Kernel Init (2-4s)                    │
│ ├── _start: Set up kernel stack, BSS, GDT, IDT       │
│ ├── Initialize physical memory allocator (bitmap/buddy)│
│ ├── Initialize virtual memory (recursive page tables) │
│ ├── Initialize kernel heap (slab allocator)           │
│ ├── Set up interrupt controller (APIC)                │
│ ├── Initialize timer (HPET/APIC timer)                │
│ ├── Initialize scheduler                              │
│ ├── Enable SMP (wake up other CPU cores)              │
│ ├── Initialize IPC subsystem                          │
│ ├── Extract initrd → mount as root filesystem         │
│ └── Start init process (PID 1)                        │
├──────────────────────────────────────────────────────┤
│ Feinix Init Process (4-6s)                            │
│ ├── Start IPC server (for MCP transport)              │
│ ├── Start core agents in static mode:                 │
│ │   ├── security-agent (must be first)                │
│ │   ├── fs-agent (mount real filesystems)             │
│ │   ├── hw-agent (enumerate PCI, load drivers)        │
│ │   ├── net-agent (bring up networking)               │
│ │   └── display-agent (initialize compositor)         │
│ ├── Start AI services:                                │
│ │   ├── inference-agent (begin model loading)         │
│ │   └── embedding-agent (load vector index)           │
│ └── Start Agent Kernel (master orchestrator)          │
├──────────────────────────────────────────────────────┤
│ Agent Kernel Online (6-30s)                           │
│ ├── Register all sub-agents                           │
│ ├── Load user preferences and permission policies     │
│ ├── Restore previous session state                    │
│ ├── Wait for inference-agent readiness                │
│ ├── Switch sub-agents to AI mode (progressive)        │
│ └── Display login / desktop                           │
└──────────────────────────────────────────────────────┘
```

---

## 3. Memory Management

### Physical Memory Allocator

**Recommendation**: Buddy allocator (like Linux) for general allocation + bitmap for boot-time.

```
Buddy Allocator:
- Allocates in power-of-2 page blocks (4KB, 8KB, 16KB, ... 4MB)
- O(log n) allocation and deallocation
- Low external fragmentation
- Well-understood, battle-tested

Implementation:
- Array of free lists, one per order (0 = 4KB, 1 = 8KB, ..., 10 = 4MB)
- Split larger blocks when smaller ones needed
- Merge adjacent free blocks on deallocation (buddy coalescing)
```

### Virtual Memory (x86_64)

```
Feinix Virtual Address Space Layout (48-bit, 4-level paging):

0x0000_0000_0000_0000 ┌──────────────────┐
                       │  User Space       │  Per-process, isolated
                       │  (128 TB)         │  Agent processes live here
0x0000_7FFF_FFFF_FFFF ├──────────────────┤
                       │  Non-canonical    │  Hardware gap (invalid)
0xFFFF_8000_0000_0000 ├──────────────────┤
                       │  HHDM             │  Higher-half direct map
                       │  (all physical    │  (Limine sets this up)
                       │   memory mapped)  │
                       ├──────────────────┤
                       │  Kernel Heap      │  Slab allocator
                       ├──────────────────┤
                       │  Kernel Stacks    │  Per-CPU and per-thread
                       ├──────────────────┤
                       │  MMIO             │  Device memory mapping
                       ├──────────────────┤
                       │  Kernel Code/Data │  The kernel itself
0xFFFF_FFFF_FFFF_FFFF └──────────────────┘
```

### Kernel Heap: Slab Allocator

For small, frequently-allocated objects (IPC messages, capability tokens, process descriptors):

```
Slab Allocator:
- Pre-allocates pools of fixed-size objects
- O(1) allocation (just pop from free list)
- No fragmentation within a slab
- Cache-friendly (objects of same type are adjacent)
- Linux uses this extensively (kmalloc)

Feinix Slabs:
- 32-byte slab:  IPC message headers, small MCP messages
- 64-byte slab:  Capability tokens, file descriptors
- 128-byte slab: Process control blocks, agent descriptors
- 256-byte slab: IPC buffers, small MCP tool call payloads
- 512-byte slab: Network packet headers
- Page allocator: Anything larger (full MCP JSON messages, buffers)
```

### GPU/VRAM Management

This is novel territory for an OS kernel — most OSes delegate GPU memory to drivers/userspace.

**Feinix approach**: Hardware Agent manages GPU memory via a dedicated allocator:

- **Reserved pool**: Display Agent framebuffers (always allocated)
- **Model pool**: LLM model weights (large, long-lived allocations)
- **Compute pool**: Inference scratch space, user GPU tasks
- **Eviction policy**: LRU for model pool — least recently used models are evicted to system RAM when VRAM pressure is high

---

## 4. Tiered IPC — The Heart of Feinix

### The Three Tiers

This is the most critical design in Feinix. The entire OS depends on IPC performance.

```
┌─────────────────────────────────────────────────────┐
│ Tier 3: JSON-RPC MCP (Agent-Facing)                  │
│ Latency: 15-30μs │ Throughput: 50K-200K msg/s       │
│ Used for: Agent tool calls, human interaction        │
│ Format: JSON-RPC 2.0 (MCP specification compliant)   │
│ Transport: Unix domain sockets / shared memory       │
├─────────────────────────────────────────────────────┤
│ Tier 2: Binary MCP (Service-to-Service)              │
│ Latency: 1-5μs │ Throughput: 500K-2M msg/s          │
│ Used for: Inter-service calls (FS↔Security, Net↔FS)  │
│ Format: Cap'n Proto or custom binary IDL             │
│ Transport: Kernel-managed channels (Fuchsia-style)   │
├─────────────────────────────────────────────────────┤
│ Tier 1: Shared Memory Rings (Data Plane)             │
│ Latency: 100-500ns │ Throughput: 10M+ msg/s         │
│ Used for: Bulk data (file reads, network packets,    │
│           framebuffer updates, audio streams)         │
│ Format: Raw bytes with type-length-value headers     │
│ Transport: Lock-free ring buffers in shared memory   │
└─────────────────────────────────────────────────────┘
```

### Tier 1: Shared Memory Rings (io_uring-inspired)

```rust
// Simplified ring buffer structure
struct SharedRing {
    submission_queue: RingBuffer<Submission>,  // Requests
    completion_queue: RingBuffer<Completion>,  // Responses
    data_region: &[u8],                        // Shared data buffer
}

struct Submission {
    opcode: u32,      // Operation type
    offset: u64,      // Offset into data_region
    length: u32,      // Data length
    user_data: u64,   // Caller's tag (for matching completions)
}

struct Completion {
    result: i32,      // Return code
    user_data: u64,   // Matching tag from submission
}
```

- Both producer and consumer map the same physical pages
- Lock-free: uses atomic operations on head/tail pointers
- Batching: submit multiple operations, get multiple completions
- Zero-copy: data stays in the shared region, only pointers are exchanged

### Tier 2: Binary MCP

**Recommended format**: Cap'n Proto

Why Cap'n Proto over alternatives?
| Format | Encode | Decode | Zero-copy | Schema | RPC |
|--------|--------|--------|-----------|--------|-----|
| JSON | Slow | Slow | No | No | No |
| MessagePack | Fast | Fast | No | No | No |
| Protobuf | Fast | Fast | No | Yes | Yes (gRPC) |
| FlatBuffers | Fast | **Zero-copy** | Yes | Yes | No |
| **Cap'n Proto** | **Zero-copy** | **Zero-copy** | **Yes** | **Yes** | **Yes** |

Cap'n Proto advantages:

- **Zero-copy**: The wire format IS the in-memory format. No serialization/deserialization step.
- **Promise pipelining**: Chain multiple calls without waiting for each response — perfect for agent tool call sequences.
- **Capability-based RPC**: Built-in support for capability tokens in the RPC protocol itself — maps directly to Feinix's security model.
- **Created by Kenton Varda**: Former Google engineer who built Protobuf v2, also created Cloudflare Workers. Extremely well-designed.

```capnp
# Example: Feinix Filesystem Agent Binary MCP Interface
interface FilesystemAgent {
  read @0 (path :Text, offset :UInt64, length :UInt32) -> (data :Data);
  write @1 (path :Text, offset :UInt64, data :Data) -> (bytesWritten :UInt32);
  list @2 (path :Text) -> (entries :List(DirEntry));
  stat @3 (path :Text) -> (info :FileInfo);
  search @4 (query :Text, path :Text) -> (results :List(SearchResult));

  struct DirEntry {
    name @0 :Text;
    isDir @1 :Bool;
    size @2 :UInt64;
    modified @3 :UInt64;
  }
}
```

### Tier 3: JSON-RPC MCP (Standard MCP Protocol)

This is standard MCP as defined in the spec. Used for:

- Agent Kernel ↔ Sub-agents (high-level tool calls)
- Human ↔ Agent Kernel (natural language + tool results)
- External agents connecting to Feinix over network

```json
// Standard MCP tool call
{
  "jsonrpc": "2.0",
  "id": 42,
  "method": "tools/call",
  "params": {
    "name": "filesystem.read",
    "arguments": {
      "path": "/home/user/document.txt"
    }
  }
}
```

### Automatic Tier Selection

The IPC subsystem automatically selects the appropriate tier:

```
Decision tree:
1. Is this a bulk data transfer (>4KB)? → Tier 1 (shared memory)
2. Is this a service-to-service call? → Tier 2 (binary MCP)
3. Is this an agent/human-facing interaction? → Tier 3 (JSON-RPC MCP)
4. Is the caller an external network client? → Tier 3 over TCP/WebSocket
```

### Unified API

From the caller's perspective, it's always "call an MCP tool":

```rust
// Feinix system call: invoke an MCP tool
fn mcp_call(
    target: AgentId,        // Which agent to call
    tool: &str,             // Tool name
    args: &McpArgs,         // Arguments (can be JSON or binary)
    flags: McpFlags,        // Hints (BULK_DATA, LOW_LATENCY, etc.)
) -> Result<McpResponse, McpError>;
```

The kernel selects the transport tier based on the flags and target.

---

## 5. Driver Model

### Userspace Drivers (Microkernel Approach)

All drivers run in userspace as MCP servers. The kernel provides only:

- Port I/O access (x86 `in`/`out`)
- MMIO mapping (map device registers into driver's address space)
- Interrupt delivery (kernel forwards IRQs to registered userspace handlers)
- DMA buffer allocation (physically contiguous memory)

### Minimal Driver Set for Feinix v0.1

| Driver            | Priority | Type      | Notes                                                           |
| ----------------- | -------- | --------- | --------------------------------------------------------------- |
| **Serial/UART**   | P0       | Kernel    | Debug output, essential for development                         |
| **Framebuffer**   | P0       | Kernel    | Basic display (GOP framebuffer from UEFI)                       |
| **PS/2 Keyboard** | P0       | Userspace | Basic input for early development                               |
| **virtio-blk**    | P0       | Userspace | Block device in QEMU — essential for VM testing                 |
| **virtio-net**    | P1       | Userspace | Networking in QEMU                                              |
| **virtio-gpu**    | P1       | Userspace | GPU in QEMU                                                     |
| **AHCI/NVMe**     | P2       | Userspace | Real hardware storage                                           |
| **USB (XHCI)**    | P2       | Userspace | USB keyboard/mouse on real hardware                             |
| **PCIe NIC**      | P2       | Userspace | Real hardware networking (e1000, RTL8139 for simple, or virtio) |
| **GPU (basic)**   | P3       | Userspace | Real GPU (start with basic modesetting, not full 3D)            |

### Driver as MCP Server

Each driver exposes tools and resources:

```yaml
# Example: virtio-blk driver Agent Card
agent:
  name: "virtio-blk-driver"
  type: "driver"
  version: "0.1.0"

tools:
  - name: "read_blocks"
    description: "Read blocks from disk"
    parameters:
      start_block: { type: "integer" }
      count: { type: "integer" }
    returns: { type: "bytes" }

  - name: "write_blocks"
    description: "Write blocks to disk"
    parameters:
      start_block: { type: "integer" }
      data: { type: "bytes" }
    returns: { type: "integer", description: "blocks written" }

  - name: "get_info"
    description: "Get disk information"
    returns:
      total_blocks: { type: "integer" }
      block_size: { type: "integer" }

resources:
  - name: "disk://virtio0/status"
    description: "Current disk status and health"
```

---

## 6. Scheduling

### Multi-Domain Scheduler

Feinix needs to schedule fundamentally different workload types. A single scheduler won't work.

```
┌──────────────────────────────────────────────┐
│           Feinix Meta-Scheduler              │
│  (decides which domain gets CPU time)        │
├──────────────┬──────────────┬────────────────┤
│  RT Domain   │ Normal Domain│ Agent Domain   │
│  (real-time) │ (general)    │ (AI inference) │
│              │              │                │
│ IRQ handlers │ User apps    │ LLM inference  │
│ Audio output │ Agents       │ Batch embedding│
│ Display vsync│ System srvcs │ Model loading  │
│              │ Compilation  │ Training       │
│              │              │                │
│ Priority:    │ Priority:    │ Priority:      │
│ HIGHEST      │ NORMAL       │ BACKGROUND/    │
│ (preemptive) │ (CFS-like)   │ BURST          │
└──────────────┴──────────────┴────────────────┘
```

### Normal Domain: CFS-like Fair Scheduler

- Based on Linux's Completely Fair Scheduler concept
- Virtual runtime tracking — process that has run least gets scheduled next
- Nice values for priority adjustment
- Time slices: 1-10ms typical

### Agent Domain: Burst Scheduler

- Agent inference is bursty: idle for seconds, then needs 100% GPU + CPU for 0.1-10s
- **Reservation-based**: Agent Kernel reserves GPU time slots for inference
- **Preemptible inference**: Long inference can be paused mid-generation if higher-priority work arrives
- **Batching**: Multiple agent requests can be batched into a single inference call (like vLLM's continuous batching)

### CPU Affinity

```
Example on an 8-core system:
Cores 0-1: RT domain (interrupts, audio, display)
Cores 2-5: Normal domain (apps, services, agents)
Cores 6-7: Agent domain (inference, embeddings)

Adjustable at runtime based on workload.
```

---

## 7. Filesystem — Initial Implementation

### Phase 1: Minimal (Boot to Functional)

**ramfs + FAT32 read support**

```
Boot: Kernel loads initrd (ramdisk) containing:
├── /bin/init            (init process)
├── /bin/security-agent  (core agents as static binaries)
├── /bin/fs-agent
├── /bin/net-agent
├── /bin/display-agent
├── /bin/hw-agent
├── /bin/inference-agent
├── /bin/agent-kernel
├── /etc/feinix.conf     (system configuration)
├── /etc/agents/         (agent cards / manifests)
└── /lib/                (shared libraries if any)

Post-boot: fs-agent mounts real disk:
├── FAT32 on EFI System Partition (read boot files)
├── FeinixFS on main partition (the real filesystem)
└── tmpfs for /tmp, /run
```

### Phase 2: FeinixFS (The AI-Native Filesystem)

Custom filesystem designed for Feinix's needs:

```
FeinixFS Features:
├── POSIX-compatible base (open, read, write, close, stat, readdir)
├── Content-addressable storage layer (deduplication, integrity)
├── Extended attributes (like BeOS BFS):
│   ├── Standard: name, size, type, created, modified
│   ├── Semantic: tags[], description, category
│   ├── AI: embedding_vector (float32[384] or float32[768])
│   └── Custom: user-defined key-value pairs
├── Semantic search:
│   ├── "Find files about machine learning" → vector similarity search
│   ├── "Find files I worked on last Tuesday" → temporal + activity query
│   └── Natural language queries via FS Agent's AI mode
├── Journaling (crash recovery)
└── Copy-on-write (snapshots, efficient cloning)
```

**Key lesson from WinFS failure**: Don't try to make the filesystem a database. Keep the on-disk format simple (B-tree, extents). Build the semantic index as a **separate, rebuildable layer** on top. If the index corrupts, the files are still fine.

### Phase 3: Network-Transparent Filesystem

Like Plan 9's 9P protocol — access remote Feinix machines' filesystems as if local:

```
feinix://local/home/user/docs/          → local filesystem
feinix://server.local/home/shared/      → remote Feinix machine
feinix://cloud/backups/                 → cloud storage
```

All accessed through the same FS Agent MCP tools.

---

## 8. Development Environment & Tooling

### Required Tools

```powershell
# Rust toolchain
rustup install nightly
rustup component add rust-src llvm-tools-preview
cargo install bootimage  # Or use Limine directly

# Cross-compilation target
rustup target add x86_64-unknown-none

# Build tools
# cargo (comes with Rust)
# make or just (command runner)

# Emulation
# QEMU: qemu-system-x86_64
# With KVM/WHPX acceleration on Linux/Windows

# Debugging
# GDB with rust-gdb or lldb
# QEMU's built-in GDB stub (-s -S flags)
# Serial console output (primary debug method)
```

### Project Structure

```
feinix/
├── kernel/                    # Hardware Kernel (Rust, no_std)
│   ├── src/
│   │   ├── main.rs           # Entry point
│   │   ├── boot.rs           # Limine protocol handling
│   │   ├── memory/           # PMM, VMM, heap
│   │   ├── interrupts/       # IDT, APIC, handlers
│   │   ├── scheduler/        # Multi-domain scheduler
│   │   ├── ipc/              # Tiered IPC subsystem
│   │   │   ├── tier1.rs      # Shared memory rings
│   │   │   ├── tier2.rs      # Binary MCP channels
│   │   │   └── tier3.rs      # JSON-RPC MCP gateway
│   │   ├── capability/       # Capability token management
│   │   ├── syscall/          # System call interface
│   │   └── arch/
│   │       ├── x86_64/       # x86_64-specific code
│   │       └── aarch64/      # ARM64 (future)
│   ├── Cargo.toml
│   └── x86_64-feinix.json    # Custom target specification
│
├── agents/                    # System agents (userspace, std)
│   ├── fs-agent/
│   ├── net-agent/
│   ├── display-agent/
│   ├── input-agent/
│   ├── hw-agent/
│   ├── security-agent/
│   ├── inference-agent/
│   ├── package-agent/
│   └── agent-kernel/         # The master Agent Kernel
│
├── libfeinix/                 # Userspace library (like libc)
│   ├── src/
│   │   ├── mcp.rs            # MCP client library
│   │   ├── ipc.rs            # IPC wrappers
│   │   ├── syscall.rs        # Raw syscall interface
│   │   └── capability.rs     # Capability helpers
│   └── Cargo.toml
│
├── drivers/                   # Userspace drivers
│   ├── virtio-blk/
│   ├── virtio-net/
│   ├── virtio-gpu/
│   ├── ps2/
│   └── serial/
│
├── tools/                     # Build tools, utilities
│   ├── mkimage.rs            # Create boot image
│   └── mkfs.rs               # Create FeinixFS image
│
├── initrd/                    # Initial ramdisk contents
│
├── Cargo.toml                 # Workspace root
├── Makefile / justfile        # Build commands
├── limine.cfg                 # Bootloader configuration
└── docs/
    ├── architecture.md
    └── research/              # This research
```

### Development Workflow

```bash
# Build everything
just build          # or: cargo build --workspace

# Run in QEMU
just run            # Builds + launches QEMU with:
                    # -machine q35
                    # -cpu qemu64
                    # -m 4G
                    # -serial stdio (debug output)
                    # -drive file=feinix.img,format=raw
                    # -device virtio-blk-pci
                    # -device virtio-net-pci
                    # -enable-kvm (Linux) / -accel whpx (Windows)

# Debug
just debug          # Builds + launches QEMU with -s -S (GDB stub, paused)
                    # Then: rust-gdb -ex "target remote :1234"

# Test
just test           # Unit tests: cargo test (host-side logic)
                    # Integration tests: boot in QEMU, run test suite, check serial output

# Create release image
just image          # Creates bootable USB/ISO image
```

### QEMU Test Configuration for Feinix

```bash
qemu-system-x86_64 \
  -machine q35 \
  -cpu qemu64,+sse4.2,+popcnt \
  -m 4G \
  -smp 4 \
  -serial stdio \
  -drive if=pflash,format=raw,file=OVMF_CODE.fd,readonly=on \
  -drive if=pflash,format=raw,file=OVMF_VARS.fd \
  -drive file=feinix.img,format=raw,if=virtio \
  -device virtio-net-pci,netdev=net0 \
  -netdev user,id=net0,hostfwd=tcp::8080-:8080 \
  -device virtio-gpu-pci \
  -device virtio-keyboard-pci \
  -device virtio-mouse-pci \
  -display gtk,gl=on
```

For GPU/inference testing, add: `-device vfio-pci` (GPU passthrough) or use a QEMU machine with emulated GPU compute.

---

## Key Technical Decisions Summary

| Decision           | Choice                                  | Rationale                                          |
| ------------------ | --------------------------------------- | -------------------------------------------------- |
| Kernel language    | Rust (nightly, no_std)                  | Safety + performance, proven by Redox/Theseus      |
| Bootloader         | Limine                                  | Modern, clean protocol, x86_64 + ARM64             |
| Memory allocator   | Buddy (phys) + Slab (kernel heap)       | Standard, efficient, well-understood               |
| IPC                | 3-tier (shared mem / binary / JSON-RPC) | Performance where needed, compatibility at the top |
| Binary IPC format  | Cap'n Proto                             | Zero-copy, promise pipelining, capability RPC      |
| Driver model       | Userspace MCP servers                   | Isolation, hot-swap, agent-accessible              |
| Scheduler          | Multi-domain (RT + Normal + Agent)      | Different workloads need different scheduling      |
| Initial filesystem | ramfs + initrd, then FeinixFS           | Progressive: get booting, then innovate            |
| Dev/test           | QEMU primary, real hardware secondary   | Fast iteration, hardware when needed               |
| Target             | x86_64 first, HAL for portability       | 90%+ market, clean abstraction for ARM64 later     |

---

## Citations

1. Redox OS Kernel Source: https://gitlab.redox-os.org/redox-os/kernel
2. Theseus OS: https://github.com/theseus-os/Theseus — Boos et al., "Theseus: an Experiment in Operating System Structure and State Management" (OSDI 2020)
3. Limine Bootloader: https://github.com/limine-bootloader/limine
4. Cap'n Proto: https://capnproto.org/ — Kenton Varda
5. Fuchsia Zircon Kernel: https://fuchsia.dev/fuchsia-src/concepts/kernel
6. io_uring: Axboe, J. "Efficient IO with io_uring" (2019) — https://kernel.dk/io_uring.pdf
7. seL4 Microkernel: Klein et al., "seL4: Formal Verification of an OS Kernel" (SOSP 2009)
8. Embassy (Embedded Async Rust): https://embassy.dev/
9. Writing an OS in Rust (Philipp Oppermann): https://os.phil-opp.com/
10. OSDev Wiki: https://wiki.osdev.org/
