# Feinix OS — Cross-Platform Compatibility & Syscall Translation Research

> **Project**: Feinix — An AI-first operating system
> **Date**: 2026-03-14

---

## Table of Contents

1. [The Compatibility Challenge](#1-the-compatibility-challenge)
2. [Linux Binary Compatibility (Starnix Approach)](#2-linux-binary-compatibility)
3. [Windows Binary Compatibility (Wine/Proton Approach)](#3-windows-binary-compatibility)
4. [macOS Compatibility (Limited)](#4-macos-compatibility)
5. [Web App Runtime](#5-web-app-runtime)
6. [The MCP Bridge — Making Legacy Apps Agent-Accessible](#6-the-mcp-bridge)
7. [Architecture: Compatibility Subsystem](#7-architecture)
8. [Performance Considerations](#8-performance)
9. [Prior Art Deep Dive](#9-prior-art)

---

## 1. The Compatibility Challenge

Feinix is a new OS with a new kernel, new syscall interface, and new IPC. This means:

- **Zero** existing software runs natively on day one
- Every app ever written targets Linux, Windows, or macOS syscalls
- Without compatibility, Feinix is useless for practical work until thousands of apps are ported

### The Solution: Multi-Layer Compatibility

```
┌──────────────────────────────────────────────────────┐
│                   Feinix Applications                 │
│              (Native MCP servers, FUM UI)             │
├──────────────────────────────────────────────────────┤
│                    MCP Bridge Layer                    │
│        (Auto-generates MCP interface for legacy)      │
├───────────────┬─────────────────┬────────────────────┤
│  Linux Compat │  Windows Compat │  macOS Compat      │
│  (Starnix)    │  (Wine-like)    │  (Darling-like)    │
│               │                 │                     │
│  Translates   │  Translates     │  Translates        │
│  Linux syscall│  Win32/NT API   │  Mach/BSD syscall  │
│  → Feinix     │  → Feinix       │  → Feinix          │
├───────────────┴─────────────────┴────────────────────┤
│                 Feinix Syscall Interface               │
├──────────────────────────────────────────────────────┤
│                  Feinix Hardware Kernel                │
└──────────────────────────────────────────────────────┘
```

---

## 2. Linux Binary Compatibility (Starnix Approach)

### What Is Starnix?

**Starnix** is Fuchsia's Linux syscall compatibility layer (2022-present). It allows unmodified Linux ELF binaries to run on Fuchsia by translating Linux syscalls to Fuchsia's native Zircon syscalls.

- **Repo**: Part of Fuchsia source tree (`src/starnix/`)
- **Language**: Rust
- **Status**: Production-grade, runs Android apps on Fuchsia
- **Approach**: Userspace syscall translation (no kernel module needed)

### How Syscall Translation Works

```
Linux binary calls: write(fd=1, buf="hello", len=5)
                           │
                           ▼
┌─────────────────────────────────────────┐
│  Starnix-style compatibility layer       │
│                                          │
│  1. Intercepts syscall via:              │
│     - SECCOMP-BPF (on Linux host)        │
│     - Custom syscall handler (on Feinix) │
│                                          │
│  2. Translates:                          │
│     Linux write() → Feinix equivalent    │
│     Linux fd 1 (stdout) → Feinix IPC     │
│     Linux buf/len → Feinix message       │
│                                          │
│  3. Returns result in Linux ABI format   │
└─────────────────────────────────────────┘
                           │
                           ▼
Feinix kernel handles the actual I/O
```

### Linux Syscall Coverage Needed

Linux has ~450 syscalls. But most apps use a small subset:

| Priority | Syscalls                                                                                                                                                                                                                   | Count | Coverage     |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | ------------ |
| **P0**   | read, write, open, close, mmap, munmap, brk, ioctl, stat, fstat, lstat, poll, lseek, access, pipe, dup2, fork, execve, exit, wait4, kill, getpid, socket, connect, accept, bind, listen, clone, mprotect, sigaction, futex | ~40   | ~80% of apps |
| **P1**   | epoll, select, sendmsg, recvmsg, setsockopt, fcntl, mkdir, rmdir, rename, readdir, chdir, getcwd, getdents, readlink, chmod, chown, utime, statfs, prctl, arch_prctl, set_tid_address, clock_gettime, getrandom            | ~30   | ~95% of apps |
| **P2**   | Everything else (specialized, rarely used)                                                                                                                                                                                 | ~380  | ~100%        |

### Implementation Strategy for Feinix

```rust
// Feinix Linux compatibility layer (simplified)
pub fn handle_linux_syscall(
    syscall_num: u64,
    args: [u64; 6],
    process: &mut LinuxProcess,
) -> Result<u64, Errno> {
    match syscall_num {
        SYS_READ => {
            let fd = args[0] as i32;
            let buf = args[1] as *mut u8;
            let count = args[2] as usize;
            // Translate Linux fd → Feinix file handle
            let feinix_handle = process.fd_table.get(fd)?;
            // Call Feinix native read
            feinix_sys::read(feinix_handle, buf, count)
        }
        SYS_WRITE => {
            let fd = args[0] as i32;
            let buf = args[1] as *const u8;
            let count = args[2] as usize;
            let feinix_handle = process.fd_table.get(fd)?;
            feinix_sys::write(feinix_handle, buf, count)
        }
        SYS_OPEN | SYS_OPENAT => {
            // Translate Linux path → Feinix path
            // Handle Linux-specific flags (O_CREAT, O_TRUNC, etc.)
            // Return Linux-style fd mapped to Feinix handle
        }
        SYS_MMAP => {
            // Translate Linux mmap flags to Feinix memory mapping
        }
        SYS_IOCTL => {
            // Big switch on ioctl number — device-specific translation
            // This is the hardest part (thousands of ioctls)
        }
        // ... ~450 syscalls
        _ => Err(Errno::ENOSYS), // Unimplemented
    }
}
```

### Key Subsystems to Implement

| Subsystem        | Linux Concept      | Feinix Translation                          |
| ---------------- | ------------------ | ------------------------------------------- |
| **VFS**          | /proc, /sys, /dev  | Virtual filesystems backed by Feinix agents |
| **Networking**   | BSD sockets        | Translate to Feinix Network Agent MCP calls |
| **Signals**      | POSIX signals      | Translate to Feinix IPC messages            |
| **Threads**      | pthreads/clone     | Map to Feinix threads                       |
| **Memory**       | mmap, brk, shmem   | Map to Feinix memory management             |
| **epoll/select** | Event notification | Map to Feinix async IPC                     |
| **procfs**       | /proc/self/\*      | Synthesized by compatibility layer          |

### /proc and /sys Emulation

Many Linux apps read /proc and /sys for system information:

```
/proc/cpuinfo      → Feinix Hardware Agent: hw.cpu_info()
/proc/meminfo      → Feinix Hardware Agent: hw.memory_info()
/proc/self/maps    → Feinix process memory map
/proc/self/fd/     → Process file descriptor table
/sys/class/net/    → Feinix Network Agent: net.interfaces()
/dev/null          → Built-in null device
/dev/urandom       → Feinix kernel RNG
/dev/shm/          → Feinix shared memory
```

---

## 3. Windows Binary Compatibility (Wine/Proton Approach)

### How Wine Works

Wine translates Windows API calls to POSIX/Linux calls at the library level:

```
Windows App:
  calls CreateFileW() (kernel32.dll)
         │
         ▼
Wine's kernel32.dll (reimplementation):
  translates to open() (Linux syscall)
         │
         ▼
On Feinix: translated AGAIN to Feinix native call
```

### Feinix Wine Architecture

```
┌──────────────────────────────────────┐
│        Windows Application           │
│        (PE binary, .exe)             │
├──────────────────────────────────────┤
│    Wine DLLs (reimplemented)         │
│    kernel32, ntdll, user32, gdi32,   │
│    ws2_32, advapi32, ole32, etc.     │
├──────────────────────────────────────┤
│    Wine Server (process management)  │
├──────────────────────────────────────┤
│    Feinix Linux Compat Layer         │
│    (Wine thinks it's on Linux)       │
├──────────────────────────────────────┤
│    Feinix Kernel                     │
└──────────────────────────────────────┘
```

### Strategy: Wine on top of Linux Compat Layer

Rather than translating Win32 → Feinix directly, we stack:

1. **Wine** translates Win32 → Linux syscalls (this already works, decades of development)
2. **Feinix Linux compat** translates Linux syscalls → Feinix native

This gives us Windows compatibility "for free" once Linux compat works.

### Proton / DXVK for Gaming

- **Proton** (Valve): Wine + DXVK + custom patches for gaming
- **DXVK**: Translates Direct3D 9/10/11 → Vulkan
- **VKD3D-Proton**: Translates Direct3D 12 → Vulkan
- If Feinix has Vulkan support (via GPU drivers), games work through Proton

### Windows Subsystem Coverage

| API                      | Wine Status      | Priority for Feinix |
| ------------------------ | ---------------- | ------------------- |
| Win32 (kernel32, user32) | ~90% complete    | HIGH                |
| .NET / CLR               | Via Mono/CoreCLR | MEDIUM              |
| DirectX 9-12             | Via DXVK/VKD3D   | HIGH (gaming)       |
| COM/OLE                  | Partial          | LOW                 |
| WinRT/UWP                | Minimal          | LOW                 |

---

## 4. macOS Compatibility (Limited)

### Reality Check

macOS binary compatibility is the hardest of all three:

- Mach-O binary format (not ELF, not PE)
- XNU kernel syscalls (Mach + BSD hybrid)
- Objective-C runtime (deep integration with frameworks)
- Apple-specific frameworks: Cocoa, Metal, Core Animation, etc.
- Apple actively prevents this (legal/technical barriers)

### What's Feasible

#### Darling Project (macOS Compatibility on Linux)

- **Repo**: https://github.com/darlinghq/darling
- **Status**: Early, can run some CLI tools and simple GUI apps
- **Approach**: Translates Mach-O → Linux, reimplements Apple frameworks
- **Realism**: Not production-ready, very limited

#### Practical macOS "Compatibility" for Feinix

1. **CLI tools**: Many macOS CLI tools are open-source or cross-platform → recompile for Feinix
2. **Homebrew formulae**: Most Homebrew packages are source-available → Forge can build them
3. **Cross-platform apps**: Apps using Qt, GTK, Electron, Flutter → recompile
4. **macOS-only apps**: Realistically **not supported** (Final Cut Pro, Logic Pro, Xcode)

### Recommendation

- Don't invest heavily in macOS binary compatibility for v1
- Focus on source-level compatibility (open-source macOS apps recompile for Feinix)
- Use Darling as an optional experiment, not a core feature
- Architect the compatibility layer so it COULD be added later

---

## 5. Web App Runtime

### Built-in Web Engine

Feinix includes a lightweight web runtime for running web apps as native-feeling apps:

```
┌──────────────────────────────────────┐
│          Web App (HTML/CSS/JS)        │
├──────────────────────────────────────┤
│  Servo / Chromium Embedded Framework  │
│  (headless or with FUM bridge)        │
├──────────────────────────────────────┤
│  DOM ←→ Agent Bridge                  │
│  (accessibility tree exposed as MCP   │
│   resources, form actions as tools)   │
├──────────────────────────────────────┤
│  Feinix Display Agent (rendering)     │
└──────────────────────────────────────┘
```

### Why Servo?

- **Rust-native**: Fits Feinix's Rust ecosystem perfectly
- **Embeddable**: Designed to be embedded in other applications
- **Modern**: Parallel CSS/layout engine
- **Open source**: Mozilla/Linux Foundation, active development (2024-2026 revival)

### Agent Access to Web Apps

The web engine exposes the DOM as MCP resources, enabling agents to:

```
agent.call("webapp.gmail", "compose_email", {
  to: "user@example.com",
  subject: "Meeting notes",
  body: "..."
})
```

Instead of the agent needing to screenshot → click → type like Anthropic's computer use.

---

## 6. The MCP Bridge — Making Legacy Apps Agent-Accessible

### The Problem

Linux/Windows apps don't speak MCP. They have:

- CLI interfaces (stdin/stdout/stderr, flags, exit codes)
- GUI interfaces (windows, buttons, text fields)
- File-based interfaces (config files, data files)
- Network APIs (HTTP, gRPC, custom protocols)

### Auto-MCP Bridge Generation

The Package Agent generates MCP wrappers for legacy apps:

#### CLI Apps → MCP Bridge

```yaml
# Auto-generated MCP bridge for ffmpeg
bridge:
  type: "cli"
  binary: "/compat/linux/usr/bin/ffmpeg"

  tools:
    - name: "convert"
      description: "Convert media file to another format"
      cli_template: "-i {input} -c:v {video_codec} -c:a {audio_codec} {output}"
      parameters:
        input: { type: "string", description: "Input file path" }
        output: { type: "string", description: "Output file path" }
        video_codec: { type: "string", default: "libx264" }
        audio_codec: { type: "string", default: "aac" }

    - name: "extract_audio"
      description: "Extract audio track from video"
      cli_template: "-i {input} -vn -c:a {codec} {output}"
      parameters:
        input: { type: "string" }
        output: { type: "string" }
        codec: { type: "string", default: "flac" }

    - name: "get_info"
      description: "Get media file information"
      cli_template: "-i {input} -f null /dev/null"
      parse_stderr: true # ffmpeg outputs info to stderr
```

#### GUI Apps → MCP Bridge (via Accessibility Tree)

```yaml
bridge:
  type: "gui-a11y"
  binary: "/compat/linux/usr/bin/libreoffice"

  # The bridge reads the accessibility tree and generates tools dynamically
  auto_discover: true

  # Manual tool mappings for common operations
  tools:
    - name: "open_document"
      a11y_actions:
        - menu: "File > Open"
        - dialog: "file_chooser"
        - input: { field: "filename", value: "{path}" }
        - button: "Open"

    - name: "save_as_pdf"
      a11y_actions:
        - menu: "File > Export as PDF"
        - button: "Export"
```

#### Network API Apps → MCP Bridge

```yaml
bridge:
  type: "http-api"
  base_url: "http://localhost:8080"

  tools:
    - name: "query"
      method: "POST"
      path: "/api/query"
      body_template: { "query": "{sql}" }
```

### AI-Assisted Bridge Generation

When no recipe exists, the Package Agent can:

1. Run the app, observe its behavior
2. Read its `--help` output, man pages, documentation
3. Analyze its accessibility tree (for GUI apps)
4. Generate an MCP bridge definition
5. Test the bridge
6. Save to the Forge recipe for community use

---

## 7. Architecture: Compatibility Subsystem

```
┌──────────────────────────────────────────────────┐
│              Compatibility Manager Agent           │
│                                                    │
│  ┌──────────────┐ ┌──────────┐ ┌───────────────┐ │
│  │ Linux Runner  │ │ Win Runner│ │ Web Runtime   │ │
│  │              │ │           │ │               │ │
│  │ ELF loader   │ │ PE loader │ │ Servo engine  │ │
│  │ Syscall xlat │ │ Wine DLLs │ │ DOM bridge    │ │
│  │ /proc /sys   │ │ Registry  │ │               │ │
│  │ emu          │ │ emulation │ │               │ │
│  └──────────────┘ └──────────┘ └───────────────┘ │
│                                                    │
│  ┌──────────────────────────────────────────────┐ │
│  │            MCP Bridge Generator               │ │
│  │  CLI → MCP | GUI → MCP | API → MCP           │ │
│  └──────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────┘
```

### Isolation Model

Each compatibility runner executes in its own sandboxed process:

- Separate address space
- Capability-limited (only what the app needs)
- Can be killed without affecting the rest of the system
- Filesystem access through Feinix FS Agent (not direct disk)

---

## 8. Performance Considerations

### Syscall Translation Overhead

| Layer          | Overhead per Syscall | Notes                                    |
| -------------- | -------------------- | ---------------------------------------- |
| Native Feinix  | ~100-200ns           | Direct syscall                           |
| Linux compat   | ~200-500ns           | Translation + Feinix syscall             |
| Wine (Windows) | ~500ns-2μs           | Wine translation + Linux compat + Feinix |
| MCP bridge     | ~15-50μs             | JSON-RPC overhead (for agent access)     |

**Is this acceptable?**

- For most apps: **Yes**. An extra 200-300ns per syscall is negligible.
- For syscall-heavy workloads (databases, high-frequency I/O): May need optimization
- Fuchsia's Starnix shows < 5% overhead for most real-world apps

### Optimization Strategies

1. **Syscall batching**: Combine multiple translated syscalls into one Feinix call
2. **Fast-path caching**: Cache frequently-used translation results
3. **Direct mapping**: For simple syscalls (getpid, clock_gettime), no translation needed
4. **vDSO**: Map a virtual shared object that handles trivial syscalls in userspace

---

## 9. Prior Art Deep Dive

### Fuchsia Starnix

- **Best reference** for Linux binary compat on a non-Linux kernel
- Rust implementation, ~100K lines
- Handles most Linux syscalls including complex ones (io_uring, bpf)
- Runs Android apps with near-native performance
- **Key lesson**: Start with the 40 most common syscalls, iterate from there

### Wine

- 30+ years of development, runs most Windows software
- ~1.5M lines of C code
- **Key lesson**: Don't rewrite Wine — use it on top of the Linux compat layer

### WSL2 (Windows Subsystem for Linux)

- Microsoft's approach: run actual Linux kernel in a lightweight VM
- **Alternative for Feinix**: Could run a lightweight Linux VM for maximum compatibility
- Trade-off: perfect compat but heavier than syscall translation
- **Could be an option**: "Heavy compat mode" for apps that don't work with translation

### FreeBSD Linux Compatibility

- FreeBSD has had Linux binary compat since 1995 (Linuxulator)
- Translates Linux syscalls → FreeBSD syscalls
- Mature, well-tested, supports most Linux software
- **Key lesson**: Decades of proof that syscall translation works in production

### Darling (macOS on Linux)

- Early stage, limited functionality
- Translates Mach/BSD syscalls → Linux
- Reimplements Apple frameworks
- **Key lesson**: macOS compat is 10x harder than Linux compat due to framework dependencies

---

## Implementation Roadmap

### Phase 1: Linux CLI Compatibility

- Implement P0 syscalls (~40 syscalls)
- Run basic CLI tools: coreutils, bash, python, gcc, cargo
- Target: "can compile software on Feinix"

### Phase 2: Linux GUI Compatibility

- Wayland compositor compatibility (Linux GUI apps use Wayland)
- Implement P1 syscalls
- Run: Firefox, LibreOffice, GIMP, VS Code (Electron)

### Phase 3: Wine/Windows Compatibility

- Port Wine to run on Feinix's Linux compat layer
- Test major Windows apps and games
- Integrate DXVK/VKD3D for DirectX support

### Phase 4: Web Apps + Full MCP Bridges

- Embed Servo web engine
- Auto-generate MCP bridges for all installed apps
- Full agent accessibility for legacy software

### Phase 5: macOS & Advanced

- Experimental Darling integration
- Source-level macOS app building via Forge
- Advanced compatibility optimizations

---

## Citations

1. Fuchsia Starnix: https://fuchsia.dev/fuchsia-src/concepts/starnix
2. Wine Project: https://www.winehq.org/
3. DXVK: https://github.com/doitsujin/dxvk
4. Proton (Valve): https://github.com/ValveSoftware/Proton
5. FreeBSD Linuxulator: https://docs.freebsd.org/en/books/handbook/linuxemu/
6. Darling: https://github.com/darlinghq/darling
7. WSL2 Architecture: https://learn.microsoft.com/en-us/windows/wsl/about
8. Servo Web Engine: https://servo.org/
9. Linux Syscall Reference: https://syscalls.mebeim.net/
