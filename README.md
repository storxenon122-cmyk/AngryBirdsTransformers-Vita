# Angry Birds Transformers — PS Vita Compatibility Port

> **Status: early gameplay.** Boots on retail hardware, main menu and the first
> mission are playable and completable. Second mission is guarded against a
> known scenery-streaming crash (fix awaiting hardware retest). No game files
> are hosted here.

An unofficial fan project running the **original, unmodified** *Angry Birds
Transformers* (Android 2.43.0, `com.rovio.angrybirdstransformers`) engine —
Exient XGS `libABBS.so` — on PS Vita homebrew. Instead of porting the game, the
project rebuilds the Android runtime it expects (JNI, AAsset, GLESv2/EGL,
filesystem, audio) as a native Vita wrapper, then loads the original binaries
into it.

## How it works

- **Native loader** (`so_util`-based): maps the original ARMv7 libs at fixed
  addresses (`libc++_shared` → `libBeaconSDK` → `libABBS`, via `kubridge`),
  relocates, resolves imports and runs their `init_array` constructors. Every
  hook is fingerprinted against exact build bytes before it's applied.
- **JNI shim**: a bounded `JavaVM`/`JNIEnv` emulation — real reference and
  string semantics, the engine's typed class/method surface (ExientActivity,
  Beacon `Globals`, `UUID`, locale, metrics), offline/signed-out answers for
  network, accounts and analytics. Nothing is faked; unsupported calls log and
  stop loudly.
- **ABI adapters**: the engine is **softfp** (floats in core registers), VitaSDK
  is hard-float, so hand-written `stubs.S` bridge 20 float boundaries, with
  renamed copies of vitaGL/libm/libc to avoid symbol collisions.
- **Graphics**: vitaGL gives a 960×544 EGL surface; a single graphics-owner
  thread serializes the engine's GL queue, matching Android's `GLSurfaceView`
  model. Known vitaGL gaps (`GL_DITHER`, tight pixel rows) are absorbed
  conservatively; guest GL is instrumented, not faked.
- **Assets**: the 457 MB proprietary KPX OBB is served byte-for-byte and
  streamed lazily through the engine's own (fingerprint-verified) file factory;
  APK assets come from a staged, unmodified tree. No repacking, no bulk loads.
  Verified map snapshots are cached briefly to cut repeated pack-open stalls.
- **Audio**: OpenSL ES is emulated over `sceAudio`; the engine's XGS sound
  queues are initialized, streamed ADPCM is mixed to PCM on-device and refilled
  without starving the callback worker.

## Where it's at

Verified **on retail hardware** across 42 development milestones:

- Full library chain loads and constructs; the engine reaches its main menu.
- **First mission: playable and completable** — scenery streams in, impacts,
  pickups and sound work; return to the map succeeds and progress persists.
- Shaders compile and link, textures upload, the engine submits its own draw
  calls through vitaGL.
- Music and mission audio stream continuously via the OpenSL/sceAudio path.

Known remaining work: a mission-two crash (null scenery-model helper during
environment streaming) is patched with a verified in-memory guard in DEV-42 —
pending hardware retest. Pack opens still cost ~2.4–2.9 s cold, so mission
loads are slow. Full campaign stability, performance tuning and edge-case
input handling are ongoing.

Progress came from 42 hardware-driven milestones — build, install, one run,
read the log, fix the next missing piece. Every change is validated with host
sanitizer suites and ARM emulation replays before it touches hardware.

## Disclaimer

Unofficial fan project. Not affiliated with or endorsed by **Rovio
Entertainment**, **Exient**, **Hasbro** or **Sony**. All game code, assets and
trademarks belong to their owners. No proprietary content is distributed here —
nothing in this repo is required (or sufficient) to play anything; use your own
legally obtained copy. No DRM, purchase or auth circumvention is involved.

## Credits

Original game: Rovio Entertainment, with Exient's XGS middleware; *Transformers*
IP by Hasbro. Built on: [VitaSDK](https://vitasdk.org/),
[vitaGL](https://github.com/Rinnegatamante/vitaGL) + libshacccg (Rinnegame),
[so_util](https://github.com/TheOfficialFloW/so_util)/kubridge (Andy Nguyen,
MIT), JNI headers (AOSP, GPL-2 + Classpath exception), and the PS Vita homebrew
community.

## License

[MIT](LICENSE) for the project's original compatibility-layer code and
documentation only — **not** third-party components or any proprietary game
content. See `LICENSE` for the full scope statement.