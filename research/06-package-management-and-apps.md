# Feinix OS — Package Management & App Model Research

> **Project**: Feinix — An AI-first operating system
> **Date**: 2026-03-14

---

## Table of Contents

1. [Redefining "Apps" in an AI-First OS](#1-redefining-apps)
2. [The Package Agent — Feinix's Universal Package Manager](#2-the-package-agent)
3. [App Types in Feinix](#3-app-types-in-feinix)
4. [Building from Source — The Forge System](#4-building-from-source)
5. [App Store & Discovery](#5-app-store--discovery)
6. [User-Created Agents](#6-user-created-agents)
7. [Dependency Management](#7-dependency-management)
8. [Prior Art & Lessons](#8-prior-art--lessons)

---

## 1. Redefining "Apps" in an AI-First OS

### Traditional OS: App = GUI Binary

A traditional app is a compiled binary that opens a window, draws pixels, and handles input events. The OS knows almost nothing about what the app does internally.

### Feinix: App = MCP Server + Optional UI

In Feinix, an app is fundamentally an **MCP server** that:

- Declares its capabilities via an Agent Card
- Exposes tools that agents (and humans) can call
- Optionally renders a UI (via the Display Agent's FUM — Feinix UI Markup)
- Can be called by other agents, composed into workflows, automated

```
Traditional App:                    Feinix App:
┌──────────────┐                   ┌──────────────────────┐
│   Binary     │                   │   MCP Server         │
│  ┌────────┐  │                   │  ┌────────────────┐  │
│  │  GUI   │  │                   │  │ Agent Card     │  │
│  │ (human │  │                   │  │ (capabilities) │  │
│  │  only) │  │                   │  ├────────────────┤  │
│  └────────┘  │                   │  │ Tools          │  │
│  Internal    │                   │  │ (callable API) │  │
│  logic is    │                   │  ├────────────────┤  │
│  opaque      │                   │  │ Resources      │  │
│              │                   │  │ (readable data)│  │
└──────────────┘                   │  ├────────────────┤  │
                                   │  │ UI (optional)  │  │
                                   │  │ (FUM markup)   │  │
                                   │  └────────────────┘  │
                                   └──────────────────────┘
```

### What This Means

- A "text editor" app exposes tools like `editor.open(path)`, `editor.insert(text, position)`, `editor.save()`
- An agent can use the text editor without any GUI
- A human can use the text editor with full GUI
- Another app can embed the text editor's tools into its own workflow
- The Package Agent can build it from source, install it, and configure it — all through MCP

---

## 2. The Package Agent — Feinix's Universal Package Manager

### Core Concept

The Package Agent is an AI-powered system agent that handles ALL software installation, updates, building, and removal. It's not just a dumb package manager — it **understands** what you need.

### Natural Language Interface

```
User: "I need something to edit photos"
Package Agent:
  → Searches local repo, Feinix App Store, and source registries
  → Finds: GIMP (port), Feinix-native "PixelAgent", web-based Photopea
  → Presents options with pros/cons
  → Installs user's choice with correct dependencies
  → Configures MCP server, registers with Agent Kernel
  → "PixelAgent installed. You can say 'edit my photo' or open it from the app launcher."

User: "Build ffmpeg from source with GPU support"
Package Agent:
  → Fetches ffmpeg source
  → Analyzes system capabilities (GPU model, available libraries)
  → Configures build with optimal flags
  → Compiles (using Build Agent or directly)
  → Creates MCP wrapper so agents can call ffmpeg tools
  → "ffmpeg built and installed. Available tools: video.convert, video.trim, audio.extract..."
```

### Architecture

```
┌──────────────────────────────────────────────────┐
│                  Package Agent                    │
│                                                  │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────┐ │
│  │ Resolver    │  │ Builder      │  │ Registry│ │
│  │ (dependency │  │ (compile from│  │ (local  │ │
│  │  graph)     │  │  source)     │  │  index) │ │
│  └─────────────┘  └──────────────┘  └─────────┘ │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────┐ │
│  │ Fetcher     │  │ Verifier     │  │ Wrapper │ │
│  │ (download   │  │ (signatures, │  │ (MCP    │ │
│  │  sources)   │  │  checksums)  │  │  bridge)│ │
│  └─────────────┘  └──────────────┘  └─────────┘ │
└──────────────────────────────────────────────────┘
```

### MCP Tools Exposed by Package Agent

```yaml
tools:
  - name: "search"
    description: "Search for packages/apps by name or description"
    parameters:
      query: { type: "string" }
      source:
        { type: "string", enum: ["all", "native", "linux", "source", "store"] }

  - name: "install"
    description: "Install a package"
    parameters:
      package: { type: "string" }
      version: { type: "string", optional: true }
      from_source: { type: "boolean", default: false }
      build_flags: { type: "array", optional: true }

  - name: "remove"
    description: "Remove an installed package"
    parameters:
      package: { type: "string" }
      purge_config: { type: "boolean", default: false }

  - name: "update"
    description: "Update packages"
    parameters:
      packages:
        { type: "array", optional: true, description: "If empty, update all" }

  - name: "build"
    description: "Build a package from source"
    parameters:
      source_url: { type: "string" }
      build_system:
        {
          type: "string",
          enum: ["auto", "cmake", "meson", "cargo", "make", "npm"],
        }
      flags: { type: "object", optional: true }

  - name: "list"
    description: "List installed packages"
    parameters:
      filter: { type: "string", optional: true }

  - name: "info"
    description: "Get detailed info about a package"
    parameters:
      package: { type: "string" }

  - name: "create_mcp_wrapper"
    description: "Generate MCP server wrapper for a CLI tool"
    parameters:
      binary_path: { type: "string" }
      description: { type: "string" }
```

---

## 3. App Types in Feinix

### Type 1: Native Feinix Apps (MCP Servers)

- Written specifically for Feinix
- Pure MCP server with optional FUM UI
- Full agent integration out of the box
- Best performance, best experience

### Type 2: Linux Binary Compatibility (via Starnix Layer)

- Unmodified Linux ELF binaries
- Run inside Feinix's Linux syscall compatibility layer (see doc 07)
- Auto-wrapped with MCP bridge (Package Agent generates wrapper based on app's CLI/API)
- GUI apps: run in a Wayland compatibility compositor

### Type 3: Windows Binary Compatibility (via Wine/Proton Layer)

- Windows PE binaries run through Wine-like translation layer
- Heavier than Linux compat but enables massive software library
- Auto-MCP wrapping where possible

### Type 4: macOS App Support (Limited — API Translation)

- macOS apps can't run directly (different kernel ABI + Mach-O format)
- Open-source macOS apps can be recompiled for Feinix
- Darling project (macOS compatibility layer for Linux) could be adapted
- Realistic expectation: partial, source-level compatibility only

### Type 5: Web Apps (via Embedded Browser Engine)

- Web apps run in a lightweight browser runtime
- DOM is accessible to agents (the accessibility tree)
- MCP bridge auto-generated from page structure
- Progressive Web Apps treated as first-class apps

### Type 6: Container Apps

- OCI-compatible container runtime
- Each container is an isolated environment with its own MCP interface
- For complex apps that need specific Linux environments
- Docker/Podman compatibility

### Type 7: Source-Built Apps (The Forge)

- Any open-source project can be built from source
- Package Agent handles: clone → configure → build → install → MCP wrap
- Build recipes stored in Feinix Package Repository (like AUR, Nixpkgs, Homebrew formulae)

### Compatibility Matrix

```
┌────────────────┬────────┬──────────┬───────┬────────┬────────┐
│ App Type       │ Native │ Agent    │ Perf  │ GPU    │ Effort │
│                │ MCP?   │ Control? │       │ Access?│ to Run │
├────────────────┼────────┼──────────┼───────┼────────┼────────┤
│ Native Feinix  │ Yes    │ Full     │ Best  │ Yes    │ None   │
│ Linux Binary   │ Bridge │ Partial  │ Good  │ Yes*   │ Low    │
│ Windows Binary │ Bridge │ Partial  │ Fair  │ Yes*   │ Medium │
│ macOS Source   │ Bridge │ Partial  │ Good  │ Yes*   │ High   │
│ Web App        │ Bridge │ Good     │ Fair  │ WebGPU │ None   │
│ Container      │ Bridge │ Partial  │ Good  │ Yes*   │ Low    │
│ Source-Built   │ Bridge │ Good     │ Best  │ Yes    │ Medium │
└────────────────┴────────┴──────────┴───────┴────────┴────────┘
* via GPU passthrough/virtualization
```

---

## 4. Building from Source — The Forge System

### Why "The Forge"?

The user specifically emphasized this is **very important**. The Forge is Feinix's source-build system — like Gentoo's Portage, Nix, or Homebrew, but AI-powered.

### How The Forge Works

```
1. User: "Build OBS Studio from source with Wayland support"

2. Package Agent activates Forge mode:
   a. Fetches source: git clone https://github.com/obsproject/obs-studio
   b. Analyzes build system: CMakeLists.txt → CMake project
   c. Reads README/docs for build instructions
   d. Detects system capabilities:
      - GPU: NVIDIA RTX 4090 → enable NVENC
      - Wayland: Feinix compositor → enable Wayland plugin
      - Audio: PipeWire → enable PipeWire support
   e. Resolves dependencies:
      - libx264 → already installed ✓
      - ffmpeg → already installed ✓
      - qt6-base → needs to build from source (adds to build queue)
   f. Generates build plan, shows to user:
      "I'll build qt6-base first (10 min), then OBS (~5 min).
       Enabling: NVENC, Wayland, PipeWire, x264, FFMPEG
       Disabling: X11 (not needed on Feinix)
       Proceed?"
   g. User approves
   h. Builds in sandboxed environment
   i. Runs basic tests if available
   j. Installs to /opt/feinix/apps/obs-studio/
   k. Generates MCP wrapper:
      - tools: obs.start_recording, obs.stop_recording,
               obs.start_stream, obs.switch_scene, etc.
   l. Registers with Agent Kernel
   m. "OBS Studio installed. Say 'start recording' or launch from app menu."
```

### Forge Recipes (Community Build Definitions)

```yaml
# /etc/feinix/forge/recipes/obs-studio.yaml
recipe:
  name: "obs-studio"
  version: "31.0.0"
  source:
    url: "https://github.com/obsproject/obs-studio"
    type: "git"
    tag: "31.0.0"

  build_system: "cmake"

  dependencies:
    required:
      - ffmpeg
      - qt6-base
      - curl
      - mbedtls
    optional:
      - pipewire: "Audio capture via PipeWire"
      - v4l2: "Video4Linux camera support"

  build_options:
    cmake_flags:
      - "-DENABLE_WAYLAND=ON"
      - "-DENABLE_X11=OFF"
      - "-DENABLE_PIPEWIRE={{ 'ON' if has('pipewire') else 'OFF' }}"

  mcp_tools:
    - name: "start_recording"
      maps_to: "cli --startrecording"
    - name: "stop_recording"
      maps_to: "cli --stoprecording"
    - name: "start_stream"
      maps_to: "cli --startstreaming"
    - name: "screenshot"
      maps_to: "cli --screenshot"

  test:
    command: "ctest --output-on-failure"
    optional: true
```

### AI-Assisted Build Troubleshooting

When builds fail (and they will), the Package Agent:

1. Reads the error output
2. Diagnoses the issue (missing header → missing dependency, flag incompatibility, etc.)
3. Attempts to fix automatically (install missing dep, adjust flags)
4. If stuck, asks the user or searches for solutions
5. Logs the fix for future reference (community-shared build patches)

---

## 5. App Store & Discovery

### Feinix App Registry (FAR)

A decentralized, community-driven app registry:

```
┌──────────────────────────────────────────────┐
│              Feinix App Registry              │
│                                              │
│  ┌────────────┐ ┌────────────┐ ┌──────────┐ │
│  │ Official   │ │ Community  │ │ User     │ │
│  │ (curated,  │ │ (reviewed, │ │ (your own│ │
│  │  signed)   │ │  tested)   │ │  repos)  │ │
│  └────────────┘ └────────────┘ └──────────┘ │
│                                              │
│  Each entry contains:                        │
│  • Agent Card (capabilities, tools, perms)   │
│  • Forge recipe (build from source)          │
│  • Pre-built binary (optional)               │
│  • Signature & trust rating                  │
│  • User reviews & agent compatibility score  │
└──────────────────────────────────────────────┘
```

### Agent-Powered Discovery

Instead of browsing an app store GUI, users can:

```
User: "I need to edit videos"
Agent Kernel → Package Agent:
  → Searches FAR for video editing tools
  → Considers: user's hardware, installed software, preferences
  → Returns: "I found 3 options:
     1. KdenLive (open source, full-featured, builds from source)
     2. EditAgent (native Feinix, AI-powered editing, lightweight)
     3. DaVinci Resolve (Linux binary, professional grade, needs 16GB+ RAM)
     Which would you like?"
```

---

## 6. User-Created Agents

### The Agent SDK

Feinix includes a full SDK for users to create their own agents:

```
feinix-sdk/
├── templates/
│   ├── basic-agent/          # Minimal MCP server template
│   ├── tool-wrapper/         # Wrap a CLI tool as an agent
│   ├── web-scraper/          # Agent that monitors/scrapes websites
│   ├── automation/           # Task automation agent
│   └── ai-agent/             # Agent with its own LLM inference
├── libraries/
│   ├── libfeinix-mcp/        # MCP server library (Rust)
│   ├── feinix-mcp-py/        # MCP server library (Python)
│   ├── feinix-mcp-js/        # MCP server library (JavaScript)
│   └── feinix-mcp-go/        # MCP server library (Go)
├── cli/
│   └── feinix-agent-cli      # Agent creation/testing CLI
└── docs/
    ├── getting-started.md
    ├── agent-card-spec.md
    ├── mcp-tools-guide.md
    └── publishing.md
```

### Creating an Agent — Natural Language

```
User: "Create an agent that monitors my crypto portfolio"

Agent Kernel → Package Agent (Agent Creator mode):
  1. Gathers requirements:
     "Which exchanges? What coins? Alert thresholds?"
  2. Generates Agent Card:
     - Tools: portfolio.balance, portfolio.alert, portfolio.history
     - Required capabilities: network (API access), notifications
  3. Scaffolds MCP server code (Rust or Python based on complexity)
  4. User can review/edit the generated code
  5. Builds, tests in sandbox
  6. Registers with Agent Kernel
  7. "CryptoWatch agent created. I'll alert you when BTC moves more than 5%."
```

### Agent Creation Workflow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Describe    │────▶│  Generate    │────▶│  Test in     │
│  (NL or spec)│     │  (AI writes  │     │  Sandbox     │
│              │     │   the code)  │     │              │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                     ┌──────────────┐     ┌───────▼──────┐
                     │  Published   │◀────│  Register    │
                     │  (optional   │     │  with AK     │
                     │   to FAR)    │     │              │
                     └──────────────┘     └──────────────┘
```

### Agent Languages Supported

- **Rust**: Best performance, best integration, recommended for system-level agents
- **Python**: Easiest to write, huge library ecosystem, great for prototyping and data/AI agents
- **JavaScript/TypeScript**: Familiar to web devs, good for UI-heavy agents
- **Go**: Good for networking and concurrent agents
- **Any language**: Any language that can speak JSON-RPC over stdio/socket can be an MCP server

### Sharing Agents

Users can publish their agents to:

- **Feinix App Registry (FAR)**: Public, discoverable, reviewed
- **Git repositories**: Share as source code, others build via Forge
- **Direct share**: Export as a `.feinix-agent` package file (includes binary + Agent Card + config)

---

## 7. Dependency Management

### The Dependency Problem

Traditional package managers have dependency hell. Feinix's approach:

### Strategy: Nix-Inspired Content-Addressable Packages

```
Traditional (/usr/lib/):
  libfoo.so.1 → shared, can conflict

Feinix (/feinix/store/):
  /feinix/store/abc123-libfoo-1.0/lib/libfoo.so
  /feinix/store/def456-libfoo-2.0/lib/libfoo.so
  → Both versions coexist, content-addressed by hash
  → App A links to abc123, App B links to def456
  → No conflicts ever
```

**Why Nix-style?**

- **Reproducible builds**: Same inputs always produce same output (hash-verified)
- **Atomic upgrades/rollbacks**: Install new version, switch atomically, rollback if broken
- **No dependency conflicts**: Every package sees exactly its own dependency tree
- **Garbage collection**: Unused packages can be safely removed

### Simplified Nix (Not Full Nix Complexity)

Nix's language and configuration are infamously complex. Feinix simplifies:

- Build recipes use YAML (not Nix expression language)
- Package Agent handles resolution (AI-assisted, not manual)
- Content-addressable store for binaries
- User never sees hashes or store paths — Package Agent abstracts it all

---

## 8. Prior Art & Lessons

### Nix / NixOS

- **Strength**: Reproducible, declarative, atomic, no dependency hell
- **Weakness**: Extremely steep learning curve, complex language, slow adoption
- **Lesson for Feinix**: Use the content-addressable store concept, but hide complexity behind the AI Package Agent

### Gentoo Portage

- **Strength**: Build everything from source with custom flags (USE flags), maximum optimization
- **Weakness**: Long compile times, manual flag management, breakage common
- **Lesson for Feinix**: The Forge should be like a smart Portage — AI handles USE flag selection based on hardware/needs

### Homebrew

- **Strength**: Dead simple UX, community-maintained formulae, "just works"
- **Weakness**: macOS-centric, not truly reproducible, can break
- **Lesson for Feinix**: UX should be Homebrew-simple ("install X" → it works), with Nix reliability underneath

### Flatpak / Snap

- **Strength**: Sandboxed, self-contained, work across distros
- **Weakness**: Bloated (each app bundles dependencies), slow startup, permission issues
- **Lesson for Feinix**: Sandboxing is essential, but shared content-addressable deps avoid bloat

### App Stores (iOS, Android, Steam)

- **Strength**: Discovery, reviews, automatic updates, trust signals
- **Weakness**: Centralized gatekeeping, fees, censorship
- **Lesson for Feinix**: Decentralized registry with optional curation tiers

---

## Summary

The Feinix package/app model has these key innovations:

1. **Apps are MCP servers** — every app is programmable and agent-accessible by default
2. **AI-powered package management** — natural language installation, AI build troubleshooting
3. **Universal compatibility** — native, Linux, Windows, web, containers, source-built
4. **The Forge** — AI-assisted source building that rivals Gentoo but with Homebrew UX
5. **User-created agents** — full SDK, AI-assisted creation, community sharing
6. **Nix-style store** — no dependency hell, atomic upgrades, reproducible builds
7. **Agent Card manifest** — every app declares its capabilities, permissions, and tools

---

## Citations

1. NixOS/Nix: https://nixos.org/ — Dolstra, E. "The Purely Functional Software Deployment Model" (PhD thesis, 2006)
2. Gentoo Portage: https://wiki.gentoo.org/wiki/Portage
3. Homebrew: https://brew.sh/
4. Flatpak: https://flatpak.org/
5. MCP Specification: https://spec.modelcontextprotocol.io/
6. Fuchsia Component Framework: https://fuchsia.dev/fuchsia-src/concepts/components/v2
7. OCI Container Spec: https://opencontainers.org/
8. AUR (Arch User Repository): https://aur.archlinux.org/
