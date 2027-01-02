# Changelog

## [0.3.2](https://github.com/draki-apps/spark/compare/v0.3.1...v0.3.2) (2027-01-02)


### Features

* **ai:** add multi-provider Quick AI streaming engine, keychain secrets, presets, and settings UI ([c2e4986](https://github.com/draki-apps/spark/commit/c2e49865b810409a775bb64214a655e1731e2af9))
* **buffer,autostart,os-system:** add active-dir buffer copy/move, Linux AppImage autostart guard, and 3-OS daily controls ([19a3834](https://github.com/draki-apps/spark/commit/19a383453797403dac6420c02dc784c063d8a586))
* **cap:** harden accessibility and browser capability bounds and snapshots ([02ea1dc](https://github.com/draki-apps/spark/commit/02ea1dc9b29f70441c14e8e56e7c84dc60ecece0))
* **core,fs,exec:** add Windows and Linux GNOME app indexing, system commands, file buffer, and capability parity ([f4a6ecf](https://github.com/draki-apps/spark/commit/f4a6ecfdc091f5af98a305210aeeecfe956fd5e6))
* **core:** add bounded file search cache, zero-alloc pinyin lookup, and websearch/preferences hardening ([d40f0bc](https://github.com/draki-apps/spark/commit/d40f0bcea8b50197f69b66170d09a7f0934555b9))
* **draki:** upgrade to Draki v0.3.0, unify /settings/help route, and adopt Release JSON-RPC DevTools ([cadc2a7](https://github.com/draki-apps/spark/commit/cadc2a7cd63d3fde08e7b7655f49d433179e703c))
* **focus,context,ax:** add Windows and Linux GNOME frontmost focus, paste, active context, and window management parity ([819fa50](https://github.com/draki-apps/spark/commit/819fa50e3168da7237012980c74c5112252e9152))
* **history:** add Stage 1 Zsh-style persistent query history core engine ([ed92f7a](https://github.com/draki-apps/spark/commit/ed92f7aa753c308e460282f413c8729c0a4eba4d))
* **history:** add Zsh-style Ctrl+R reverse search overlay, Alt+Up/Down recall, ghost completions, and settings controls ([071c0f8](https://github.com/draki-apps/spark/commit/071c0f857a02ba80044d203d65f8dcf1f82811ad))
* **hotkeys,onboarding,permissions:** add cross-os onboarding, live hotkey rebinding, and helper diagnostics ([44a23be](https://github.com/draki-apps/spark/commit/44a23be9332c3bfb02c803c519318d6df1eff1e6))
* **icons:** add Windows and Linux GNOME native app icon extraction and caching ([915e020](https://github.com/draki-apps/spark/commit/915e020e5af91437fa62d5b3b225f4f2deeb17e3))
* **launcher,ux:** add stacked layered context switcher visual cue and manifest-driven switch ring ([fba3aee](https://github.com/draki-apps/spark/commit/fba3aee385948b54dc5ee8d40c7990068b364d65))
* **notes,webdav:** add shared Quick Notes store, ETag conflict-safe notes sync, and background auto-sync ([40d4bf8](https://github.com/draki-apps/spark/commit/40d4bf85aab319d98329dc9538d43738c1c71000))
* **notes:** add floating Quick Notes /notes multi-window workspace, checklist persistence, and live WebDAV sync ([6a49eab](https://github.com/draki-apps/spark/commit/6a49eab910b37e180d1752a602b2e47ba3d4f834))
* **notes:** harden Markdown vault store, cached instant filtering, and workspace UX ([b2e630d](https://github.com/draki-apps/spark/commit/b2e630d8adb1f04aac97ddf6fb885ca13dd30c2a))
* **plugin-host:** add lock-free OnceCell cache, zero-idle EpochLease, CancelOnDrop, and bounded KV/HTTP hardening ([cb04276](https://github.com/draki-apps/spark/commit/cb04276284560199103681550fee1991f38c1b4d))
* **plugin-sdk:** harden UTF-8 truncation, zero-alloc search/AX hot paths, and WAL-consistent SQLite snapshots ([4ada74d](https://github.com/draki-apps/spark/commit/4ada74d65a159b97e4bb9d469fe9c26313a6af00))
* **plugins,caps:** harden github, ocr-qr, window-manager, window-switcher, menu-bar, and media/fs/exec capabilities ([6a9e826](https://github.com/draki-apps/spark/commit/6a9e8269c03f169394b035d3762f978e01d532eb))
* **plugins,notes:** add bundled spark-plugin-quick-notes scratchpad and markdown notes plugin ([1264512](https://github.com/draki-apps/spark/commit/12645121a92130df3c631eb6feb95aaf17810988))
* **plugins:** add KV caching, fuzzy ranking, and cross-os hardening for devops and browser plugins ([95c3d4e](https://github.com/draki-apps/spark/commit/95c3d4eb5e14062118a2304d9d1962d694810674))
* **plugins:** expand bundled WASM plugins for Windows and Linux GNOME parity ([48bd30e](https://github.com/draki-apps/spark/commit/48bd30e4199ba1bb2a34b87a1f5b291f7c0574b1))
* **plugins:** harden and polish color, case, jwt-cert, hash, pdf-tools, archive, port-killer, and ssh ([5cf5703](https://github.com/draki-apps/spark/commit/5cf5703a015de70606745376da7582a81b357248))
* **plugins:** upgrade emoji, editor-projects, bitwarden, pkg-registry, devtools, and live-grep ([7a9b782](https://github.com/draki-apps/spark/commit/7a9b782e28626dd6ba0a91b316bc3bbbc385f53c))
* **preview,browser:** add Windows and Linux GNOME thumbnail and live browser tab parity ([34a8d75](https://github.com/draki-apps/spark/commit/34a8d75ca5c8f6f9a59d92177308ec434eeb1e3a))
* **preview,grep:** add rich non-file split previews, universal close control, and multi-span grep highlighting ([bfbc6d5](https://github.com/draki-apps/spark/commit/bfbc6d588a91bd035ad6a31fbe2860f60f0133c6))
* **search,frecency:** add SQLite frecency, 0ms local search, app pinyin, calc = prefix, and help search ([72f7b90](https://github.com/draki-apps/spark/commit/72f7b9006a7dd86bf1ff7b6e167572003db3cf48))
* **secrets,media,ocr:** add Windows Credential Manager, GNOME Keyring, and portal eyedropper/OCR parity ([5cca43a](https://github.com/draki-apps/spark/commit/5cca43aab2670f263fa13e9f4b3d1f2c522a6a75))
* **secrets:** harden identifier/payload bounds, volatile zeroization, and cross-OS error mapping ([b43b63e](https://github.com/draki-apps/spark/commit/b43b63e72b8c0c178abee27ff7fad10cc12a25b2))
* **shell:** add Quick Notes tray action and harden autostart and hotkeys ([a31a59b](https://github.com/draki-apps/spark/commit/a31a59ba14941c7547813a36442834b60a6a9fa1))
* **ui:** replace stacked deck Tab context switcher with flat pill strip ([ec19d16](https://github.com/draki-apps/spark/commit/ec19d1658c16d792edccac0d578e89f46f584082))
* **updater,calc,stores:** harden differential updater rollback/verification, calculator precision, and atomic stores ([1af1c1b](https://github.com/draki-apps/spark/commit/1af1c1b8d956fe6b97c2d39c3cec670825f0e4fc))
* **updater,release:** enable real updater-plus differential updates with cached baseline and signed rsyncable .app.tar.gz ([9bee981](https://github.com/draki-apps/spark/commit/9bee98176b4bd1b6d0badf124c51bb0b7b6d5e7f))
* **web-preview,website:** upgrade interactive v0.4 WASM showcase and add bilingual EN/ZH portal ([adc79ab](https://github.com/draki-apps/spark/commit/adc79ab0f8b4562606b07d93046b95d52234127c))
* **web-preview:** add interactive Quick Notes workspace and Zsh-style query history showcase ([1a20c63](https://github.com/draki-apps/spark/commit/1a20c630f796d9824ac1b8a49ff9ce255af18055))
* **website:** add slanted Light/Dark screenshot comparison gallery and align flat Tab copy ([aa186bc](https://github.com/draki-apps/spark/commit/aa186bc34a70db0aa3a834466658eaabb10ab1aa))
* **website:** integrate desensitized native macOS GPUI screenshots showcase ([73705d1](https://github.com/draki-apps/spark/commit/73705d162065ff0a1303b57aa457713a6456e667))
* **website:** polish v0.4 portal copy, downloads metadata, and docs QA ([5c68f14](https://github.com/draki-apps/spark/commit/5c68f1459892abeeec16efb5a0f047a17f48a28d))


### Bug Fixes

* **ci,bdd:** fix cross-os trigger pill assertions, permission row matching, and fixture isolation ([3d33d77](https://github.com/draki-apps/spark/commit/3d33d77e4c54d52f2a19ac02bd6018520d399861))
* **ci,wasm,bdd:** resolve Windows clippy lints, snippets WASM dead-code warning, and WebDAV BDD scroll-before-click ([a01913e](https://github.com/draki-apps/spark/commit/a01913e5bd9de85d36976a8186f275d4852f4cfc))
* **ci:** harden Linux preview/reload tests and Windows WebDAV sync BDD ([66725ab](https://github.com/draki-apps/spark/commit/66725abef4c3d5ec656736fefa03b7527a26e5fd))
* **ci:** resolve Linux and Windows clippy dead-code and unused-import lints ([c942efd](https://github.com/draki-apps/spark/commit/c942efda32ce031f6d45a17d5ee07477e39e163c))
* **ci:** resolve WASM plugin warnings, AI grok alias routing, cross-OS cfg lints, and updater timeout race ([e8a9d16](https://github.com/draki-apps/spark/commit/e8a9d1653f36a8086a8ffe92dac755e09b80780d))
* **clipboard:** enforce password-manager exclusion, concealed markers, pin/delete/image-paste, and 1000-cap OCR ([9345571](https://github.com/draki-apps/spark/commit/934557141a98e0aaecbc0983495ac2a8c46bdda8))
* **context,focus:** prevent pre-summon focus race, harden Win32 PEB/EnumWindows, and sanitize Nautilus paths ([e5179c3](https://github.com/draki-apps/spark/commit/e5179c3c868644b1974a58d7860e0d056859746e))
* **core:** gate unused unix_parsers and subproc test imports for non-macos clippy ([0d06e59](https://github.com/draki-apps/spark/commit/0d06e597fae10aa6180682fdf208bf079de5f7e7))
* **cross-os:** fix Win32 DIBits UB, XDG trash dates, secret encoding, and buffer locking ([d12eae9](https://github.com/draki-apps/spark/commit/d12eae93367c9da863a0796e732a319cb0267a9a))
* **cross-os:** resolve linux home_dir compile error and cross-target clippy warnings ([866d68d](https://github.com/draki-apps/spark/commit/866d68d408ced42bb5f2d12833bf3d6398a49e3f))
* **host,updater,ax,browser:** fix windows subsystem, release signing, cross-os clippy, cdp browser, and gnome 49 ax ([155eaef](https://github.com/draki-apps/spark/commit/155eaef851808fb9b7254c5b02606d0fb19cf7f5))
* **launcher,ux:** fix cross-os Ctrl+K/Ctrl+P, action drawer digits, tiered Esc, single-click preview, and OS glyphs ([156d2ba](https://github.com/draki-apps/spark/commit/156d2ba7aab7f6764b59f2a27817ea4faa0b7ddc))
* **plugins,host:** split wasm execute timeouts, tighten require_context, and fix totp/qr/snippets/quicklinks ([099be00](https://github.com/draki-apps/spark/commit/099be00a2a4e9ab2d5f39afd97f6e3988081f0c3))
* **plugins:** harden editor-projects scope, ssh/docker/k8s launchers, os-system winrt/com, and process-manager ([371d6de](https://github.com/draki-apps/spark/commit/371d6deb58075569e96400cc22e8fa4546863c74))
* **scripts:** restore executable mode on sign-macos-bundle.sh ([c10c9d2](https://github.com/draki-apps/spark/commit/c10c9d26fb754a13455b7bd99c22bc0a6f6367eb))
* **security,host,caps,plugins:** harden plugin action boundaries, atomic keychain upsert, SSRF DNS validation, and subprocess bounds ([e2d6e15](https://github.com/draki-apps/spark/commit/e2d6e157410b43f8a53349889d6b3140c21ffe87))
* **security,webdav,github:** migrate WebDAV and GitHub credentials to OS keychain and enforce HTTPS ([39ac83f](https://github.com/draki-apps/spark/commit/39ac83fa29d69a28de3c5c87582f13075f96b9bc))
* **ui,i18n,search:** resolve 17 live macOS visual QA issues across launcher, settings, and status hints ([5286b2d](https://github.com/draki-apps/spark/commit/5286b2d5739a1b32359d3ad7a27a656625dc23c8))
* **web-preview,website:** fix UTF-8 panics, hsl colors, theme sync, font bloat, and v0.3.1 site links ([4c3c1cd](https://github.com/draki-apps/spark/commit/4c3c1cd9747dba9e9698f01ac53cbbec3dbc411f))


### Performance Improvements

* **context,focus:** optimize summon-to-paint context probing and fix Windows FFI clippy lint ([c18bafd](https://github.com/draki-apps/spark/commit/c18bafd9065e8ac6a6360e09d2e82af7d2f5b175))
* **core:** eliminate keystroke allocations in history store and calculator parser ([3afde2f](https://github.com/draki-apps/spark/commit/3afde2fbcce7d1a6798cee1705e62c6dbcdf765a))
* **core:** harden AI streaming, SQLite stores, context ranking, file buffer, and i18n ([a8296ad](https://github.com/draki-apps/spark/commit/a8296ad45b1dcc54cba17fc0d10abbd11fd075dd))
* **core:** harden search debounce bounds, allocator setup, session parsing, and model tests ([64ec568](https://github.com/draki-apps/spark/commit/64ec56896abdd62bcac807be31b3f2ac397d7e7b))
* **core:** optimize apps indexing, clipboard burst handling, and webdav sync determinism ([3016b4f](https://github.com/draki-apps/spark/commit/3016b4ffb50afbada7330ea3372399cbb58a34c6))
* **core:** reduce Tier-1 search allocations and harden system commands and hotkey setup ([d441c23](https://github.com/draki-apps/spark/commit/d441c2345518a6e674f2b87136c77d5cd06fd122))
* **host:** harden app icon cache bounds, plugin hub state writes, and settings host ([ff36848](https://github.com/draki-apps/spark/commit/ff368488f8505c4e6feeba066a00da1fe33b7edb))
* **icons,ax,browser:** add zero-syscall warm icon cache and bounded ax/cdp subprocess probing ([e4f794c](https://github.com/draki-apps/spark/commit/e4f794c9f0399e035384d4f23727771f3c53933b))
* **launcher,core,ax:** cache plugin triggers, unlock icon extraction with timeouts, and optimize search hot path ([c01a8e7](https://github.com/draki-apps/spark/commit/c01a8e7f8057e8e820f204ad802c722efe8810c7))
* **plugins:** eliminate allocations and in-place image copies across batch C plugins ([87c7945](https://github.com/draki-apps/spark/commit/87c7945715b26d24aa8f9bdbc2e4d1bbdb48ed81))
* **plugins:** eliminate hot-path allocations across top 10 bundled plugins ([408cdd6](https://github.com/draki-apps/spark/commit/408cdd64746eae49234c63ade97b0d0be000d8f6))
* **plugins:** optimize search scoring and ascii matching across batch B plugins ([a29ec79](https://github.com/draki-apps/spark/commit/a29ec79f8895f805b8c08424c76f7b2a669bfa80))
* **preview:** add bounded LRU caches, filesystem/ZIP guards, and OCR subprocess hardening ([fda631d](https://github.com/draki-apps/spark/commit/fda631dbb0b9ff64b3a2871a1fd82fa74a11052f))
* **search,clipboard:** add 0ms Tier-1 local search fast path and hidden pasteboard idle backoff ([9ca7af3](https://github.com/draki-apps/spark/commit/9ca7af3012bc53313ed6c11fe0d1c130bb87b892))

## [0.3.1](https://github.com/draki-apps/spark/compare/v0.3.0...v0.3.1) (2027-01-01)


### Features

* **settings:** add bundled MDX help guides for all plugins and core features ([cf52baa](https://github.com/draki-apps/spark/commit/cf52baabd8c7989675b902ec18455c54ebf91afb))
* **settings:** integrate draki-plugin-autostart and launch-at-login toggle ([586c29c](https://github.com/draki-apps/spark/commit/586c29ca2dbf88f72b7869482dbd1c0c43b7a322))


### Bug Fixes

* **ci:** skip rustfmt on generated modules and use pull_request for pr target check ([49e2fe6](https://github.com/draki-apps/spark/commit/49e2fe60ef6f6c5d4957fb16e3d6ce59dcc50d70))
* **fs,launcher:** skip unavailable optional scope dirs and preserve pin toast on config reload ([944d76b](https://github.com/draki-apps/spark/commit/944d76ba73ce9063d5cb41f47b8156f657d88d02))
* **launcher:** drop out-of-order search snapshots by generation and reconcile surface before composing grep query ([a10ab72](https://github.com/draki-apps/spark/commit/a10ab72f2932fe943cb02a9958b9d3be7d38450d))
* **release:** sign macOS app bundle and rebuild native hdiutil DMG ([2ed1d59](https://github.com/draki-apps/spark/commit/2ed1d5920ae1a9da96a466c17bf5d4d1edb6592e))

## [0.3.0](https://github.com/draki-apps/spark/compare/v0.2.0...v0.3.0) (2027-01-01)

### Features

- **marks:** add global single-letter marks (`marks.nvim` / Harpoon style) with
  stacked query-bar chips (`'a`..`'z`), Vim Normal `m`+`<a-z>` pinning and `'`
  jump list, `mk` trigger, Action Drawer pin/remove, and Settings -> Marks
  manager (closes #9)
- **plugins:** add pluggable context providers (`[provides.context]`) and
  bundled `tmux` plugin (37 bundled `wasm32-wasip2` plugins total)
- **ui:** upgrade to Draki `v0.2.3`, removing 1,100+ lines of custom
  scroll-observer and macOS ObjC FFI workarounds in favor of native
  `WindowBlurred`, `PreviewClosed`, `exclude_from_switcher`,
  `<ScrollArea scrollToIndex disabled>`, borderless CSD `windowDrag`, live
  runtime tray menu localization, container `fontFamily`, and native
  `flex-1 min-w-0 truncate`
- **testing:** add deterministic `SPARK_BDD_FIXTURE` I/O mock runtime and
  replace CLI shortcuts with a 3-OS recorded GPUI E2E BDD suite across 16
  scenarios

### Bug Fixes

- **windows:** support Windows disk prefixes (`C:\...`) in `spark-cap-fs`,
  drive-letter path browsing and Live Grep across host & WASM plugins, and
  reserve a 16 MiB MSVC main-thread stack in `build.rs`
- **launcher:** prevent long Live Grep path pills from overflowing the query bar
  and keep Settings Sync action buttons anchored above status text
- **plugin-host:** stop superseded queries from restarting WASM plugin compiles

## [0.2.0](https://github.com/draki-apps/spark/compare/v0.1.1...v0.2.0) (2027-01-01)

### Features

- **architecture:** migrate all 36 bundled plugins to sandboxed `wasm32-wasip2`
  (`draki:spark-plugin@0.2.0`) with capability-gated host crates
  (`spark-cap-fs`, `spark-cap-exec`, `spark-cap-secrets`, `spark-cap-browser`,
  `spark-cap-media`, `spark-cap-ax`, `spark-preview`) and retire
  `spark-plugins-builtin`
- **launcher:** add single-shell 4-slot surface with `Tab` / `Shift+Tab` mode &
  directory tool ring, inline Live Grep path pill and instant flag toggles
  (`Aa`, `\b`, `.*`, `.git`), in-window `⌘K` Action Drawer with full Vim
  Normal/Insert controls, and auto-opening Live Grep file preview with
  matched-line highlighting
- **launcher:** add deterministic priority-tier ranking, data-driven plugin
  trigger pills, conflict-free Leap badges across results, preview pane,
  toggles, and footer slots, and preempting global hotkey backend (`Ctrl+Space`
  / `Cmd+Space`)
- **permissions:** add OS permission pre-flight guidance cards and Settings ->
  Permissions panel with macOS privacy status probes and per-OS plugin
  enablement (`enabled_on`)
- **settings:** switch Settings to a borderless CSD window, localize the system
  tray menu and OS command names (`en` / `zh-CN`), and adopt desktop `mimalloc`
  allocator
- **release:** bundle pinned `ripgrep 16.0.0` and all 36 WASM plugins into
  macOS, Linux, and Windows release installers

### Bug Fixes

- **launcher:** eliminate query-bar icon-to-input gap, keep result rows
  single-line without wrapping, and keep QR previews inside the split preview
  pane
- **platform:** gate macOS-only helpers and default OS-restricted plugins
  cleanly for Linux and Windows builds

## [0.1.1](https://github.com/draki-apps/spark/compare/v0.1.0...v0.1.1) (2026-12-31)

### Features

- **assets:** add command-prism app icon and monochrome tray icon
  ([4668958](https://github.com/draki-apps/spark/commit/46689580f5c82d59fd21e7ce6b2506188e1bb037))
- **bitwarden:** boost active browser site logins via browser provider
  ([a2212b6](https://github.com/draki-apps/spark/commit/a2212b67298b8aa679f641cd6216a2f07180dce5))
- build Draki Spark Spotlight-class desktop launcher
  ([a022806](https://github.com/draki-apps/spark/commit/a022806dee2be5bc74cdf063e89d3cb80d021791))
- **color:** add native screen eyedropper with NSColorSampler
  ([5690d11](https://github.com/draki-apps/spark/commit/5690d11356e39da84a008554438abb2d45a9758a))
- **core:** add Alt+1..5 action icons, ItemControl model, and 11 live macOS
  controls
  ([e93fad6](https://github.com/draki-apps/spark/commit/e93fad649573b847fbc376bc2f8ed5bc22cf3066))
- **core:** add rich file preview with QuickLook, PDFKit, and zip
  ([31baf10](https://github.com/draki-apps/spark/commit/31baf1038f26afa05c5544959ccf1a4392950725))
- **core:** add unified file and directory context provider
  ([9035acd](https://github.com/draki-apps/spark/commit/9035acdc6734e4800d6ffe2dc745e046621e5e71))
- **core:** register context provider, hash, zip, top, and AppPreferences
  ([e6cbea0](https://github.com/draki-apps/spark/commit/e6cbea01aa402c84ed2dea8d1662fc8729918fa7))
- **i18n:** add English and Simplified Chinese @draki/i18n catalog
  ([b7422cb](https://github.com/draki-apps/spark/commit/b7422cbbb61a806d80d1dcf4be64d03352e34be3))
- **ocr:** add cross-platform OCR, clipboard PNG, and screen region capture
  ([a7a2d6d](https://github.com/draki-apps/spark/commit/a7a2d6d47453d483fc79a3aef7aefd3c45b1568e))
- **plugins:** add browser clean URL and Markdown web clipper plugin
  ([f2a1445](https://github.com/draki-apps/spark/commit/f2a144565654165ab1c914aa701ff7361a610844))
- **plugins:** add browser tab provider and live open tabs switcher
  ([a4ba8a7](https://github.com/draki-apps/spark/commit/a4ba8a7c538e7cfa6383c87939720ee3bc4e370c))
- **plugins:** add context-aware zip compression and extraction
  ([b39299a](https://github.com/draki-apps/spark/commit/b39299aa3fe6f47bc8e6334d6d9dc80cf2320d2a))
- **plugins:** add crates.io and npm registry search and manifest updater
  ([9898a2a](https://github.com/draki-apps/spark/commit/9898a2aebfbf9410c27481909adeb8988dd29c36))
- **plugins:** add cross-platform PDF merge, OCR text, and PNG export plugin
  ([12fd523](https://github.com/draki-apps/spark/commit/12fd523ee7b91b4ae5b32da19ef968a038e96d1e))
- **plugins:** add cross-platform port killer plugin
  ([1dbd146](https://github.com/draki-apps/spark/commit/1dbd1462fb036e14fbf4bdcc4152d84f802e20f1))
- **plugins:** add crown streaming hash and base64 plugin with dwell tiers
  ([1767037](https://github.com/draki-apps/spark/commit/17670373d4657ca907efc57b8878432ceb19726b))
- **plugins:** add Docker and Podman container and image manager
  ([ccafdd9](https://github.com/draki-apps/spark/commit/ccafdd95703ca64d1cafc74080fdbf31569ebcad))
- **plugins:** add document scanner, image converter, and images-to-PDF plugin
  ([fad0fc8](https://github.com/draki-apps/spark/commit/fad0fc813649f72f0027c9a7b082866ec3e494f9))
- **plugins:** add encrypted TOTP 2FA vault, password, and Ed25519 plugin
  ([4d55888](https://github.com/draki-apps/spark/commit/4d55888b6ba03b2532103bf8dae40737d0bd7972))
- **plugins:** add JWT decoder and X.509 certificate inspector plugin
  ([394f1b3](https://github.com/draki-apps/spark/commit/394f1b3d20e293ebef38c008531e610e0c248423))
- **plugins:** add Kubernetes context, namespace, pod, and port-forward plugin
  ([8662d05](https://github.com/draki-apps/spark/commit/8662d05044f35ce318252142ca2c006e5506a295))
- **plugins:** add QR code generator with active browser URL sync
  ([f8df9d3](https://github.com/draki-apps/spark/commit/f8df9d3e48ed8d3276b6d1c1405ad8f917f722fd))
- **plugins:** add screen OCR and pure-Rust QR scanner plugin
  ([264a9bc](https://github.com/draki-apps/spark/commit/264a9bcba2c3119902bad2413e3e876da1187853))
- **plugins:** add snippet placeholder engine and Linux/Windows support
  ([602b9f6](https://github.com/draki-apps/spark/commit/602b9f6c42275c044f6b1aab1ba15305b9dbf224))
- **plugins:** add SSH config quick connect plugin
  ([27adfda](https://github.com/draki-apps/spark/commit/27adfda51c23e2b88a6c4d3acbe5d6bd0f94f19d))
- **plugins:** add top process manager with CPU and memory views
  ([b753388](https://github.com/draki-apps/spark/commit/b7533887c5822f1601654d2cf7d2029f85f97850))
- **plugins:** register all 13 new builtin plugins and browser/context fan-out
  ([04d15ac](https://github.com/draki-apps/spark/commit/04d15ac984e6e925a6062dadccbc7e7ca5e68c26))
- **preview:** add cross-platform font specimen, Office/EPUB, and bomb guards
  ([4cab28e](https://github.com/draki-apps/spark/commit/4cab28e5c7c1a5c9eafa7ae2fa341a42b14a4f88))
- **settings:** add standalone Settings window, WebDAV sync, updater, and i18n
  ([1eb5ba9](https://github.com/draki-apps/spark/commit/1eb5ba941a8b8461e83d3821c111f243e8e71383))
- **snippets:** add VS Code and Neovim JSONC snippets importer
  ([25ec0cb](https://github.com/draki-apps/spark/commit/25ec0cb8dd598710f9bfc76a69901299a91902ec))
- **ui:** add Vim/Leap mode, viewport 1-9 jump, A-G actions, and Emacs keys
  ([714d2a4](https://github.com/draki-apps/spark/commit/714d2a4aca26aba43f4cd5be0e1ab838e13f64ea))
- **ui:** upgrade to Draki 0.2.2, add Alt+1..5 icons, inline live controls, and
  updater
  ([b488893](https://github.com/draki-apps/spark/commit/b488893184e16d5f4c125cb09d37fe632c3c506a))
- **ui:** wire browser-provider summon and 14 new plugin trigger pills
  ([b26fa12](https://github.com/draki-apps/spark/commit/b26fa12163131492e0da54061abfe307919eece4))
- **ui:** wire ContextProvider summon, hash/zip/top pills, and snippet fill
  sheet
  ([9dcd419](https://github.com/draki-apps/spark/commit/9dcd4193008dcff0c56713d8c5032db545d2d4de))
- **ui:** wire rich preview, Quick Look Cmd+Y, and Vim Normal blur fix
  ([ee27bbe](https://github.com/draki-apps/spark/commit/ee27bbea72eb012318545e5007260f89bc210186))
- **webdav:** allow encrypted TOTP vault sync with private file mode
  ([260b9fe](https://github.com/draki-apps/spark/commit/260b9febe82bffc1040b03efbde9c7e8c745533c))

### Bug Fixes

- **archive:** guard ZIP extraction against ZIP bombs and Zip-Slip
  ([3456bb4](https://github.com/draki-apps/spark/commit/3456bb4e92fb9ed17e8d4e4646908d49e4d24247))
- **bdd:** clear active trigger before retyping and route Settings clicks by
  page node_id
  ([85a35ca](https://github.com/draki-apps/spark/commit/85a35ca8bbd89719274e60cc29f3a7cafc52a523))
- **ci:** remove deleted patch-draki-image-handle step from setup-node-pnpm
  ([7ebe77c](https://github.com/draki-apps/spark/commit/7ebe77c542cbec312629ebcb16ac1c007e1b9184))
- **ci:** resolve Linux clippy cfg gates, clipboard poll check, and BDD runner
  script
  ([a5c139f](https://github.com/draki-apps/spark/commit/a5c139f2d217e2fd0b7e07e003ba20de556c8cb8))
- **ci:** use bash for wasm just recipes and simplify non-macos focus probe
  ([17f17b2](https://github.com/draki-apps/spark/commit/17f17b2acd1f9d735d5b8b218151534d70170cff))
- **host:** finalize macOS dispatch queue link, FileBuffer, and plugin tests
  ([f30f536](https://github.com/draki-apps/spark/commit/f30f536bb6de6a32e12ed8e1457e5828ae496829))
- **host:** verify updater releases, reload WebDAV pulls, and fix BDD
  multi-window targeting
  ([f50c2af](https://github.com/draki-apps/spark/commit/f50c2af2ca736c4cbd56b97589e0e33d374cc864))
- **linux:** restore X11 keyboard focus, DevTools text tracking, and Linux
  clippy
  ([24ca423](https://github.com/draki-apps/spark/commit/24ca423d7d02ffdfc4e9d66ff41bf1313fd674c9))
- **plugins:** enter plugin on Enter and parse CSS, 0x, and bare hex colors
  ([37defc2](https://github.com/draki-apps/spark/commit/37defc2c7ecf2dfbad7657260318adba7f8743b2))
- **security:** harden Touch ID, QuickLook, SSRF, Zip-Slip, and secret storage
  ([30fe12e](https://github.com/draki-apps/spark/commit/30fe12e2174c2be7316befb2bef352b0d59a8420))
- **settings:** bound plugin row text width so ON/OFF toggles stay inside the
  760px window
  ([de6cb06](https://github.com/draki-apps/spark/commit/de6cb06c60dd264fa694bc7322a815baa75922c6))
- **tray:** use TrayIconData::from_rgba for embedded tray icon
  ([19a8a89](https://github.com/draki-apps/spark/commit/19a8a8929a4514d1ff5a04725bc96ad7bd817f38))
- **ui:** restore full-width query input, gate macOS onboarding, and fix Linux
  clippy
  ([11e9ad3](https://github.com/draki-apps/spark/commit/11e9ad3246129ae931774eddd3ddb04c425e2d97))
- **ui:** scroll results viewport to off-screen selected item
  ([ab605b1](https://github.com/draki-apps/spark/commit/ab605b1147c113f20c25d731c98a2a68235a3f08))
