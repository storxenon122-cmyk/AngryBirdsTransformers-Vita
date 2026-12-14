# Angry Birds Transformers — PlayStation Vita Compatibility Port

> **Status: active research & development — the game is NOT playable yet.**
> The original Android engine now boots, initializes, compiles shaders, uploads
> its own textures and submits its own draw calls on retail PS Vita hardware, but
> completed presentation of original artwork has not yet been verified, and audio,
> menus, saves and input are not complete. No game binaries or assets are hosted
> in this repository.

An unofficial, fan-made compatibility project that brings **Rovio's *Angry Birds
Transformers* (v2.43.0, package `com.rovio.angrybirdstransformers`)** to the
**PlayStation Vita** — not by rewriting or porting the game, and not by
converting its content, but by **re-creating the Android runtime environment
that the original engine expects** and letting the original, unmodified ARM
binaries execute inside it.

This repository is the public-facing home of the project: architecture notes,
development methodology, milestone history and licensing. It intentionally
contains **no source code, no APK/OBB data, no native libraries, no VPKs and no
game assets** — see [Repository contents](#repository-contents).

---

## Table of contents

- [Objectives](#objectives)
- [How this became possible](#how-this-became-possible)
- [Architecture overview](#architecture-overview)
- [The wrapper, component by component](#the-wrapper-component-by-component)
- [Native library loading](#native-library-loading)
- [JNI compatibility](#jni-compatibility)
- [ARM ABI adaptations (softfp vs. hard-float)](#arm-abi-adaptations-softfp-vs-hard-float)
- [Graphics: vitaGL and the guest GL layer](#graphics-vitagl-and-the-guest-gl-layer)
- [Asset streaming and the OBB container](#asset-streaming-and-the-obb-container)
- [Major technical challenges and achievements](#major-technical-challenges-and-achievements)
- [Development history](#development-history)
- [Current status](#current-status)
- [Remaining limitations](#remaining-limitations)
- [Methodology and tools](#methodology-and-tools)
- [Repository contents](#repository-contents)
- [Disclaimer](#disclaimer)
- [Credits](#credits)
- [License](#license)

---

## Objectives

The project has a single engineering objective and a set of constraints that
shape every design decision:

1. **Run the original game engine on PS Vita.** Execute Rovio's unmodified ARMv7
   Android engine library (`libABBS.so`, built with the Exient XGS middleware
   stack) inside a native Vita application, with its dependency libraries
   (`libc++_shared.so`, `libBeaconSDK.so`) loaded exactly as Android would load
   them.
2. **Re-create the Android platform surface** the engine sees: JNI upcalls, an
   `AAssetManager`, `OpenSL ES`, `GLESv2`/`EGL`, the Android filesystem layout
   (OBB expansion files, cache/files directories), system properties, sensors,
   display metrics and package identity — all backed by Vita system services.
3. **Read the original game data, unmodified.** The 457 MB OBB expansion file is
   served to the engine byte-for-byte as it exists on Android; nothing is
   repacked, decrypted or converted.
4. **Preserve original behavior everywhere.** No game instruction is patched,
   no asset is rewritten, no authentication, purchase, entitlement, analytics or
   identity response is ever fabricated. Unsupported platform features fail
   loudly and are logged rather than silently faked.
5. **Stay entirely offline.** The port runs with networking unavailable; online
   services degrade by unavailability, not by deception.

The end goal — a complete playable port — remains future work. This repository
documents how far the compatibility layer has gotten and what stands in the way.

## How this became possible

Three properties of the target made this approach viable:

- **The engine is a native ARM library, not bytecode.** *Angry Birds
  Transformers* runs its game logic, rendering and asset pipeline inside
  `libABBS.so` (ELF32, ARMv7). Java code exists only as a thin host
  (`AngryBirdsTransformersActivity` → `XGSActivity` → `ExientActivity` →
  `GLSurfaceView`) whose job is to set up a `JNIEnv`, load the library and
  forward lifecycle events. If the Vita can present the same `JNIEnv` contract,
  the same EGL surface and the same files, the engine has no obvious reason to
  care what hardware it is on.
- **The Vita is an ARM Cortex-A9 device with kernel-level access.** Using
  `kubridge`, a homebrew application can allocate executable memory at chosen
  addresses and map arbitrary ELF images into its address space. That is enough
  to host Android shared objects — the same trick `so_util`-based loaders use
  for shipping Android games on Vita/PSTV as homebrew, applied here to an
  unmodified commercial engine.
- **vitaGL implements the GLES2/EGL subset the engine uses.** The engine's
  rendering is ES 2.0-era (FBOs, compressed/uncompressed texture uploads,
  runtime-compiled GLSL shaders). vitaGL translates GLES2 to the Vita's GXM
  API, including runtime shader compilation via `libshacccg.suprx`.

Everything else is patient engineering: walking the engine's startup path one
missing symbol at a time, on real hardware, with full logging.

## Architecture overview

The Vita application (title ID `ABTS00001`, "ABT Diagnostics") is a native
hard-float VitaSDK executable. It *is* the Android host: it provides the runtime
environment, then hands control to the original engine.

```
 ┌──────────────────────── PS Vita application (ABT wrapper) ─────────────────────┐
 │                                                                                │
 │  main.c ─ boot, diagnostics, lifecycle orchestration                            │
 │                                                                                │
 │  ┌── Platform re-creation ──────────────────────────────────────────────────┐  │
 │  │  jni_shim.c     JNI VM + JNIEnv emulation, class/method/field tables     │  │
 │  │  android_assets.c  AAssetManager / AAsset over the staged assets tree    │  │
 │  │  android_sys.c     system properties, device metrics, misc. services     │  │
 │  │  sles_shim.c       OpenSL ES object model (plumbing; playback deferred)  │  │
 │  │  posix_shim.c / bionic_shims.c / dlcompat.c                              │  │
 │  │                 Bionic/POSIX translation for the guest                  │  │
 │  └──────────────────────────────────────────────────────────────────────────┘  │
 │  ┌── Native guest loader ───────────────────────────────────────────────────┐  │
 │  │  loader.c        load order, relocation, import resolution, init_array   │  │
 │  │  native_map.c    so_util subset: map/resolve/relocate ARM .so images     │  │
 │  │  obb_stream.h    OBB factory binding + lazy member-read observation       │  │
 │  │  breakpad_compat.c  two verified sigaltstack compatibility hooks          │  │
 │  │  stubs.S         softfp ⇄ hard-float ABI adapters                        │  │
 │  └──────────────────────────────────────────────────────────────────────────┘  │
 │  ┌── Graphics & presentation ──────────────────────────────────────────────┐  │
 │  │  gl_surface.c    vitaGL init, 960×544 surface, frame loop, touch input   │  │
 │  │  gl_shim.c       guest GLESv2/EGL boundary: observation + compat         │  │
 │  │  renderer.c      Exient GLSurfaceView callbacks (surface/draw/touch)     │  │
 │  └──────────────────────────────────────────────────────────────────────────┘  │
 │  log.c             buffered log + crash breadcrumbs to ux0:data              │
 │                                                                                │
 │  load order: libc++_shared.so → libBeaconSDK.so → libABBS.so (unmodified)     │
 └────────────────────────────────────────────────────────────────────────────────┘
                                      │ so_resolve(497 bindings)
                                      ▼
 ┌────────────────── Original Android binaries (never modified) ─────────────────┐
 │  libABBS.so        Exient XGS game engine        base 0x9A000000               │
 │  libBeaconSDK.so   Rovio Beacon (rcs:: lifecycle, billing, ads) 0x99000000    │
 │  libc++_shared.so  Android C++ runtime          0x98000000                     │
 └───────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
 ┌────────────────── Original game data (served byte-for-byte) ──────────────────┐
 │  ux0:data/abtransformers/main.24300.com.rovio.angrybirdstransformers.obb       │
 │  ux0:data/abtransformers/assets/**      (staged APK assets, unmodified)       │
 └───────────────────────────────────────────────────────────────────────────────┘
```

## The wrapper, component by component

| Component | Responsibility |
|---|---|
| `main.c` | Boot sequence: logging, asset/JNI/audio init, vitaGL init, engine load, lifecycle replay, controlled shutdown. |
| `loader.c` | Loads the three Android libraries in dependency order; runs relocations, import resolution, `init_array` constructors; binds the OBB factory; validates every hook before applying it. |
| `native_map.c` | Project-local `so_util` subset: allocates kernel memory blocks at fixed addresses, maps ELF segments, applies relocations, resolves imports against a generated table, executes constructors. |
| `gen_dynlib.py` | Generates the import-binding table (`dynlib_gen.h`) from the engine's import matrix — 497 bindings, zero unresolved strong imports. |
| `stubs.S` | Hand-written ARM assembly adapters for every float-argument boundary between the softfp engine and the hard-float Vita libraries. |
| `jni_shim.c` | A complete, bounded JNI implementation: `JavaVM`, per-thread `JNIEnv`s, reference management, strings (modified UTF-8), classes/methods/fields for the engine's startup path, and explicit typed failures for everything unsupported. |
| `gl_surface.c` | vitaGL initialization, the 960×544 EGL surface, the guest/owner thread model, presentation, and front-touch sampling. |
| `gl_shim.c` | The guest GLESv2/EGL boundary: pass-through with instrumentation, absorption of three known vitaGL incompatibilities, and hard diagnostics (no behavior is faked). |
| `renderer.c` | Implements the `ExientGLSurfaceView` native callbacks (`nativeSurfaceCreated`, `nativeSurfaceChanged`, `nativeDrawFrame`, `nativeContextCreated`, `nativeWindowSurfaceCreated`, `nativeInputAddTouchEvent`, …) that the engine's Java host would normally call. |
| `obb_stream.h` | Binds the engine's OBB file-open/read factory (after MD5-style instruction and relocation verification) and observes directory/member reads through the proprietary container. |
| `android_assets.c` | `AAssetManager`/`AAsset`/`AAssetDir` over the staged, unmodified APK asset tree, with path-traversal guards. |
| `android_sys.c`, `posix_shim.c`, `bionic_shims.c`, `dlcompat.c`, `guest_*.c` | The Bionic/POSIX translation layer the guest sees: streams, `__sF`, errno, mmap, clocks, semaphores, threads, `fnmatch`, `dlopen` fail-safes. |
| `sles_shim.c` | `OpenSL ES` engine/object plumbing and logging — audio playback itself is not implemented yet. |
| `breakpad_compat.c` | Two byte-verified inline hooks that answer the engine's Breakpad `sigaltstack` syscall the way Linux would (raw `-ENOSYS`) without corrupting register state. |
| `log.c` | Buffered, rotating logger and breadcrumb trail (`log.txt` / `breadcrumb.txt` under `ux0:data/abtransformers`) — the primary evidence channel from hardware. |

## Native library loading

The engine arrives as three ARMv7 `.so` files. The load chain was established by
static analysis of the engine's import table (551 undefined dynamic symbols) and
is enforced by `loader.c` in dependency order:

| Library | Load base | Size | Role |
|---|---|---|---|
| `libc++_shared.so` | `0x98000000` | 1,277,420 B | Android C++ runtime (C++ ABI, RTTI, `__cxa_*` unwinding tables) |
| `libBeaconSDK.so` | `0x99000000` | 3,204,384 B | Rovio Beacon middleware (`rcs::` lifecycle/billing/ads — a hard dependency, not optional ad code) |
| `libABBS.so` | `0x9A000000` | 16,271,536 B | The Exient XGS game engine itself |

For each module the wrapper maps the ELF at its fixed base, applies the
`DT_RELA`/`DT_JMPREL` relocations, resolves imports against the generated
binding table (shims + dependency modules), flushes caches and runs
`init_array` constructors. Order matters: engine constructors build objects
whose vtables live in `libc++_shared` and whose behavior lives in Beacon.

Every hook the loader installs is **fingerprinted first**. The OBB factory
binding, for example, is only applied after verifying load addresses, segment
sizes, 18 specific instruction words and the exact relocation entries that wire
the engine's `Open`/`Read` functions — if any byte disagrees, the load is
refused rather than patched. The same discipline applies to the two Breakpad
hooks. This is what lets the loader be safe on a *fixed, verified* engine
build while never touching game logic.

Memory is allocated with kernel-only blocks (`kuKernelAllocMemBlock`) at chosen
addresses and made executable; the fixed load addresses make guest pointer
arithmentic (the engine stores its own image addresses in statics) work
unchanged. Recent hardware sessions report roughly 25 MB free user memory before
drawing, ~31 MB heap in use, and vitaGL's three pools at ~72/30/27 MB free —
comfortable headroom, no exhaustion observed.

## JNI compatibility

This is the heart of the port. On Android, the engine talks to the Java VM
constantly: it looks up classes and methods, creates strings, reads display
metrics and package data, posts work to the application thread, and drives
Beacon's initialization. On Vita there is no Java VM at all, so `jni_shim.c`
implements one — deliberately and bounded:

- **A real `JavaVM`.** `AttachCurrentThread`/`DetachCurrentThread` create
  per-thread environments (thread-local storage) so guest worker threads get
  their own `JNIEnv` with their own reference pool, exactly like ART. Beacon's
  `JNI_OnLoad` is located and invoked in the original engine's module.
- **A real `JNIEnv` table.** Local and global reference pools with refcounts,
  `FindClass`, `GetMethodID`/`GetStaticMethodID`, `Call*Method` (all ABI
  variants: `…Method`, `…MethodV`, `…MethodA`), field access, string creation
  and conversion with modified-UTF-8 correct semantics, exception state, and
  typed array handling (e.g. the two-float display-metrics array the engine
  consumes).
- **A typed model of the engine's world.** The real class hierarchy is modeled
  (`AngryBirdsTransformersActivity` → `XGSActivity` → `ExientActivity` →
  `Activity`), with the specific methods and fields the 2.43.0 engine calls:
  `getRotationIndex`, `getVersionName`, `getDPI`, `GetPixelsPerInch`,
  `getExpansionFileName`, `getFilesDir`/`getCacheDir`, package queries,
  `Runtime.availableProcessors` (reported from the Vita CPU affinity mask),
  connectivity state, `UUID`, `Locale`, Beacon `Globals` statics including
  `runAppThreadRunnables`.
- **Offline, identity-free answers.** Where the real platform would provide
  network, accounts, Facebook tokens or analytics identifiers, the shim
  provides the *signed-out / unavailable* answer: empty token strings, a
  locally generated UUID with a randomized fallback, `en_US`-family locale from
  the Vita system language, offline connectivity manager. No identity is
  invented and no network service is faked.
- **Explicit, loud failure for everything else.** An unknown class or method is
  not silently stubbed: it logs the exact lookup site (resolved to an
  engine-relative offset like `libABBS+0x64f3bc`), raises a pending exception
  where the engine expects one, and stops the session in a controlled,
  diagnosed manner. This "fail loudly" contract is why every milestone between
  DEV-01 and DEV-25 was possible: the log always names the next missing piece.

## ARM ABI adaptations (softfp vs. hard-float)

The engine is **softfp** — verified from its ELF flags
(`EF_ARM_ABI_FLOAT_SOFT`, no `Tag_ABI_VFP_args`): floating-point arguments and
return values live in *core registers* (r0–r3), and doubles are passed on the
stack, AAPCS-style. The VitaSDK toolchain and every Vita library are
**hard-float**: floats live in VFP registers s0–s15. The two ABBI conventions
are binary-incompatible — a softfp call into a hard-float function reads
garbage.

The wrapper solves this without touching the engine and without needing a
softfp build of vitaGL:

1. **Hand-written assembly adapters** (`stubs.S`). Each engine-facing float
   entry point is exported under the *engine's* symbol name and implements the
   softfp convention, shuffling values between core and VFP registers before
   calling a hard-float trampoline (`nt_*`) and shuffling the result back.
   20 entry points cross this boundary: 17 math functions (`sinf`, `cosf`,
   `sincosf`, `powf`, `log10f`, `isnan`, …) and 3 GL float entries
   (`glClearColor`, `glDepthRange`-family, …).
2. **Renamed library copies.** To avoid the adapter's hard-float callee
   colliding with the softfp-facing export of the same name, the build uses
   `objcopy --redefine-syms` copies of `libvitaGL.a`, `libm.a` and `libc.a`
   (`vg_*`, `nm_*` prefixes). The engine-facing names stay softfp; the
   implementation names stay hard-float; nothing overlaps.
3. **No struct reinterpretation.** Bionic's `FILE`, `__sF` stream table and
   file descriptors are opaque shim-owned objects; no Android struct is ever
   cast to a newlib struct.

This layer is the difference between "library mapped" and "library runs": it
turned an early hard crash (a hard-float `sincosf` mis-reading the engine's
zero-rotation argument — DEV-25) into a cleanly animated splash spinner.

## Graphics: vitaGL and the guest GL layer

- **Surface.** A single 960×544 EGL surface via vitaGL, owned by one
  "graphics owner" thread that serializes the engine's Java GL queue — the same
  single-threaded contract `GLSurfaceView` provides on Android. Every guest GL
  call is checked against that ownership.
- **Boundary instrumentation.** `gl_shim.c` wraps the GLESv2 entry points the
  engine imports (`glCreateShader`, `glShaderSource`, `glCompileShader`,
  `glLinkProgram`, `glGenTextures`, `glTexImage2D`,
  `glCompressedTexImage2D`, `glTexSubImage2D`, `glBindFramebuffer`,
  `glDrawArrays`, `glDrawElements`, `glPixelStorei`, `glDisable`, …) to count
  and report shaders, textures, uploads, draws and framebuffers, sample memory
  around them, and capture InfoLog text on failures — without changing any
  semantics.
- **Three documented vitaGL incompatibilities**, each handled conservatively:
  `glDisable(GL_DITHER)` (vitaGL has no dither stage and rejects the enum) is
  absorbed as an already-satisfied request with the error latch preserved;
  `glPixelStorei(alignment = 1)` tight-pixel-row requests are absorbed because
  the pinned vitaGL already packs tightly; `glValidateProgram` and
  `eglSurfaceAttrib` (not exposed by this vitaGL build) are explicit no-op
  diagnostics rather than silent lies.
- **Presentation.** The wrapper presents either from the guest's swap or from an
  owner-side fallback, never clearing over an original frame; a frame loop
  contract continues while `nativeDrawFrame` returns non-zero.

## Asset streaming and the OBB container

The game's bulk content lives in a 457,349,938-byte OBB expansion file
(`main.24300.com.rovio.angrybirdstransformers.obb`). Static analysis showed it is
a proprietary **KPX container** (magic `02 4B 50 58`, version 6): an outer
member table of 33 members (global pack ≈ 1,215 files, seasonal pack, UI core
and additional packs, character, audio, theme and sponsor packs), each member
itself a KPX pack. Smaller APK-side assets are indexed by an `XAL` list (54/54
entries located: 21 APK, 33 OBB).

The wrapper does **not** unpack, convert or cache the OBB. After verifying the
engine's own file-open factory by fingerprint, it lets the original ARM code
open the file through an ordinary POSIX `fopen("rb")` stream (its whole-file
mmap mode 1 is refused, because a 457 MB mapping cannot fit in Vita memory), and
the engine then lazily parses outer and nested pack directories and streams
individual members as it always has. Directory and member-read observers record
names, offsets and nesting depth. An `AAssetManager` shim serves the staged,
byte-identical APK asset tree for APK-side files. Nothing is bulk-loaded; the
engine reads what it needs, when it needs it.

## Major technical challenges and achievements

| Challenge | What made it hard | Resolution |
|---|---|---|
| Loading unmodified ARM Android libraries | Files must be mapped at fixed addresses, relocated, resolved and have constructors run — with no Bionic, no ART, no `dlopen` | `so_util`-based local loader with fixed bases, fingerprint-verified hooks, full logging at each stage |
| Softfp/hard-float ABI boundary | The engine passes floats in core registers; every Vita library uses VFP registers | 20 hand-written `stubs.S` adapters + renamed library copies |
| Completing the engine's JNI surface | Each missing class/method stops dead in the middle of Beacon/XGS initialization | ~50 typed methods, full reference and string semantics, explicit failures with engine-relative lookup sites |
| The 457 MB OBB in 1 GB-memory-class device | Whole-file mapping is impossible; the container format is proprietary | Verified factory binding to a POSIX stream + lazy read observation; data served unmodified |
| Illegal Linux syscalls | Breakpad issues inline `sigaltstack` (syscall 186) which does not exist on Vita | Two byte-verified branch-to-leaf hooks returning raw `-ENOSYS`, register state untouched |
| Reaching the original renderer | ~20 sequential startup gates across three libraries and two threads | Iterative DEV-01→DEV-26 loop on real hardware; native initialization returns cleanly |
| Drawing with the engine's own code | Softfp `sincosf` crash in splash geometry; vitaGL rejects `GL_DITHER`; tight-pixel-row requests | DEV-25/DEV-26 fixes reproduce and repair both in ARM emulation before deployment |

**Furthest verified hardware milestone (session S486778282, DEV-26 build):**
the original engine's own code compiled its vertex and fragment shaders, linked
its program, uploaded splash atlases (including a 1024×576 RGB565 image
consistent with splash variants), and **submitted its own draw calls** (two
six-vertex submissions to framebuffer 0) through vitaGL — passing the previous
sincosf crash entirely. The session then stopped at a Beacon static-method
lookup and shut down in a controlled, logged way, with zero guest swaps;
completed presentation of original artwork was not established.

## Development history

The project evolved as overlapping analysis phases and 26 numbered development
milestones (`ABT-DEV-01` … `ABT-DEV-26`), each driven by one real PlayStation
Vita run: build → FTP-verified transfer → manual install → one launch → collect
`log.txt`/`breadcrumb.txt`/crash dumps → root-cause → fix → regression-test on
host (sanitizers) and in ARM emulation → next build.

| Phase | Outcome |
|---|---|
| Analysis | Full static profile: identities, ELF/ABI facts, 551 imports classified, KPX/OBB structure, XAL coverage, audio and graphics analysis, memory budget |
| Verification | 20 corrections adopted — most importantly the engine is **softfp**, and Beacon is a hard dependency; 54/54 asset entries located |
| Foundation (BASE-01) | Wrapper source, dynlib generator, build system, data staging, first installable diagnostic VPK |
| DEV-01–03 | Loader bring-up: the full native library chain maps, relocates, resolves and constructs on hardware |
| DEV-04–08 | JNI startup surface: typed references, package queries, framework callbacks, Breakpad compatibility |
| DEV-09–13 | Engine bootstrapping: `Runtime.availableProcessors` (3, affinity `0x70000`), version 2.43.0, asset buffers, first OBB open, offline connectivity |
| DEV-14–17 | Beacon reach-through: `JNI_OnLoad`, `Globals` statics, OBB streaming through the verified POSIX factory, local `UUID` support |
| DEV-18–21 | Offline identity model: signed-out Facebook/token queries, locale mapping, `DeviceIDCreator`, certificate publication |
| DEV-22–24 | Engine initialization completes and returns; Exient surface callbacks activate; 960×544 surface, draw entry on hardware; softfp `sincosf` crash fixed in DEV-25 |
| DEV-25–26 | Original splash code executes on hardware: texture uploads, spinner geometry, **shader compile/link success and the engine's own draw calls**; DEV-26 adds offline Beacon frame dispatch, three math ABI corrections and dither/tight-row compatibility |

Each milestone keeps its build hash, symbol snapshot and rollback tag, so every
claim above is reproducible from a preserved build rather than from memory.

## Current status

**What works, verified on retail hardware:**

- The complete native library chain loads, relocates and initializes; the
  engine's `nativeInitialize` returns cleanly (result/app/asset flags set, no
  pending exception, no native crash).
- Beacon/JNI reach-through works far enough that Beacon publishes certificates,
  resolves the Activity, reports locale and reaches its application-thread queue.
- The original OBB is opened and streamed by the engine's own code; APK assets
  are served unmodified.
- vitaGL brings up a 960×544 surface; the engine compiles and links its own
  shaders, uploads its own textures and submits its own draw calls.
- 497 import bindings, zero unresolved strong imports; controlled shutdown from
  every observed failure mode, with a full log/breadcrumb trail.

**What is not done:**

- No verified presentation of original artwork yet (first drawn frame, visible
  logo/splash/spinner on screen, or a genuine update/offline dialog).
- No audio playback (OpenSL ES plumbing only).
- No gameplay: menus, level flow, saves/progression and full touch input are
  not exercised end-to-end.
- Performance, shader-cache strategy for units without a shader compiler, and
  full texture-format coverage across all packs are untested.

**The game is not playable, and this repository does not distribute anything
needed to play it.**

## Remaining limitations

- **Presentation unverified.** Draw calls returning and pixels reaching the
  display are separate facts; the current evidence proves the former only.
- **Audio is incomplete** by design so far (`sles_shim.c` is object plumbing);
  `sceAudio` voice mapping remains future work.
- **JNI coverage is bounded** to the engine's startup path. Any newly reached
  call into an unimplemented method is a diagnosed, controlled stop — a feature
  of the methodology, and the remaining work queue.
- **Texture formats inside packs** (ETC1/DXT/ATC/PVRTC variants) are confirmed
  for the paths reached so far only; comprehensive format coverage is pending.
- **Runtime risks under observation:** C++ exception unwinding across the
  loader boundary, OBB streaming performance under real level loads, and
  `__system_property_get` degradation paths.

## Methodology and tools

- **Hardware-first iteration.** Every claim above comes from a Vita run with
  timestamps, breadcrumbs and preserved symbol snapshots (`work/devNN-symbols`),
  not from simulation. "Host and ARM emulation passed, hardware pending" is a
  standard, explicitly recorded state in this project.
- **Do no harm to the originals.** The APK, OBB and libraries are copied
  byte-identically into `ux0:data/abtransformers` (hashes verified); the
  engineering works entirely in the wrapper layer.
- **Fail loudly, never fake.** Unsupported platform operations log the lookup
  site and stop; identity/auth/network answers are only ever the honest
  "unavailable" ones.
- **Toolchain.** VitaSDK (`arm-vita-eabi` GCC, `vita-elf-create`,
  `vita-make-fself`, `vita-pack-vpk`), vitaGL, kubridge, libshacccg; WSL builds
  with zero-warning targets; verification scripts for VPK structure, ZIP/CRC
  integrity, symbol coverage, DEX analysis and ELF facts; FTP delivery with
  byte-for-byte download-back confirmation.

## Repository contents

This repository is intentionally minimal:

- `README.md` — this document.
- `LICENSE` — MIT license for the project's original compatibility-layer code
  and documentation.

It deliberately **does not contain**: wrapper source code, the APK, the OBB, any
native libraries (`libABBS.so`, `libc++_shared.so`, `libBeaconSDK.so`), game
assets, VPKs, logs/crash dumps, build outputs, the local development Git
history, or any private information.

## Disclaimer

This is an **unofficial, fan-made compatibility project**. It is not affiliated
with, endorsed by, or supported by **Rovio Entertainment**, **Exient**,
**Hasbro**, or **Sony Interactive Entertainment**. *Angry Birds Transformers*
and all related assets, code and trademarks remain the property of their
respective owners; *Transformers* and all related trademarks are the property of
Hasbro. No proprietary game content is distributed here. The project exists for
technical research and preservation purposes: to demonstrate and document how an
unmodified Android native engine can be hosted on PlayStation Vita homebrew.
Anyone wishing to experiment with this work must supply their own legally
obtained copy of the game; no circumvention of DRM, licensing or payment is
performed or intended by the compatibility layer, and none is documented here.

## Credits

**Original game and middleware**

- **Rovio Entertainment** — *Angry Birds Transformers* (version 2.43.0), the
  engine, `libABBS.so`, and the Beacon middleware (`libBeaconSDK.so`).
- **Exient** — the XGS engine/middleware stack (`com.exient.*` native service
  layer and `ExientActivity`/`ExientGLSurfaceView` integration).
- **Hasbro** — the *Transformers* intellectual property that inspired the game.

**Open-source foundations this project builds on**

- **[VitaSDK](https://vitasdk.org/)** and its contributors — the PlayStation
  Vita open toolchain this project compiles against.
- **[vitaGL](https://github.com/Rinnegatamante/vitaGL)** by Rinnegame
  (Rinnegatamante) — the GLES2/EGL implementation over GXM used for all guest
  rendering, plus the shader-compiler prerequisite `libshacccg.suprx`.
- **[so_util](https://github.com/TheOfficialFloW/so_util)** by Andy Nguyen
  (TheOfficialFloW) — the ARM `.so` loading/resolution approach whose subset
  (`native_map.c`, © 2021 Andy Nguyen, MIT) hosts the engine's libraries;
  **kubridge** from the same author enables the kernel-level memory mapping.
- **The Android Open Source Project** — the JNI header definitions
  (`jni.h`/`jni_md.h`, GPL-2 with Classpath Exception) that define the contract
  re-implemented by the JNI shim.
- Everyone behind the PS Vita homebrew scene whose tools, documentation and
  prior art made this investigation possible.

**Project development**

- The compatibility layer, analysis reports and milestone history were produced
  through an iterative, hardware-verified development process (assistant-driven
  analysis and implementation, with on-device testing by the project owner).

## License

The original compatibility-layer code and documentation authored for this
project are released under the [MIT License](LICENSE).

The MIT license in this repository applies **only** to that original work. It
does **not** apply to third-party components (VitaSDK, vitaGL, so_util,
kubridge, the AOSP JNI headers, and similar), which remain under their own
respective licenses, nor to any proprietary game content — the APK, OBB, engine
libraries, assets or trademarks — which remain the property of Rovio
Entertainment, Exient, Hasbro and their respective owners. See the license file
for the precise scope statement.