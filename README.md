# Vita3K+ libretro core

A [libretro](https://www.libretro.com/) core of [Vita3K+](https://github.com/nckstwrt/Vita3K-Plus), nckstwrt's fork of the [Vita3K](https://github.com/Vita3K/Vita3K) PlayStation Vita emulator with per-game compatibility and rendering fixes, for RetroArch and other libretro frontends. The emulator is Vita3K+ as released (v1.4, on upstream Vita3K build 4056); the libretro side (RetroArch's video, audio and input, firmware and game installs, core options) is the one of [WizzardSK's Vita3K libretro core](https://github.com/WizzardSK/vita3k-libretro).

It shows up in RetroArch as **Sony - PlayStation Vita (Vita3K+)**, and installs beside a Vita3K core without sharing its folder: its files are in `system/vita3k-plus/`.

All of Vita3K+'s fixes up to v1.4 are in it. Its v1.5 is not released yet; its fixes come in with a merge once it is.

## Downloads

Every push to the `vita3k-plus` branch is built in [Actions](../../actions/workflows/libretro.yml), for Android (arm64, x86_64), Linux, Windows and macOS, and makes a draft release, *Vita3K+ core (latest build)*, with a zip per platform laid out as RetroArch's folders (`cores/`, `info/`, `system/vita3k-plus/`). Drafts are seen only by the repository's owner and collaborators; the builds are also the artifacts of the run.

## GPU drivers

The core draws with the Vulkan device RetroArch made, so it runs on whatever driver RetroArch loaded: on Android, Qualcomm's own, or Turnip when RetroArch was given it as a custom driver. Vita3K+'s Turnip-specific fixes (Adreno 6xx pipeline switches, shadows, programmable blending) turn on by themselves on Turnip. The log says which driver the core found (`Vulkan driver: is_mesa_turnip=...`).

## Vita3K+ settings

These are core options, with Vita3K+'s defaults:

- **Accurate Thread Scheduling** (CPU, on): runs the game's threads by priority on the Guest Cores, and lets a woken higher-priority thread run first. Dead or Alive 5 Plus, Sonic, Samurai Warriors 3 and others freeze without it.
- **Guest Cores** (CPU, 3): how many of the game's threads run at once with Accurate Thread Scheduling. Sonic may need 1 to start.
- **Cheats** (CPU, on): Vita3K+'s cheat codes, from `system/vita3k-plus/cheats/<title ID>.psv` (or `.txt`).
- **Force Full Precision**, **Disable Rasterization Order Access**, **Disable Programmable Blending** (GPU, off) and **Clamp Surface Sync to Render Target** (GPU, on): Vita3K+'s renderer workarounds.
- **High Accuracy Rendering** is on by default, as in Vita3K+.
- **Memory Mapping**: Page Table on Android and External Host on Windows by default, as in Vita3K+. Native Buffer (Android), which Vita3K+ recommends with Turnip for Killzone's shadows, is offered when the core made RetroArch's Vulkan device with Android's hardware buffer extensions. With Qualcomm's own driver, Page Table and Native Buffer run as Double Buffer.

Vita3K+'s per-game fixes (FIFA's and Silent Hill's file loading delay, the fixes keyed to a title) apply by themselves, as in Vita3K+.

## Installation

Each build from Actions has two folders:

- `cores/` - the core (`vita3k_plus_libretro.so`, `vita3k_plus_libretro.dll` or `vita3k_plus_libretro_android.so`), for RetroArch's cores directory.
- `info/` - its core info file, for RetroArch's info directory.

The emulator's data, built-in shaders and the icons of its system dialogs are inside the core: it unpacks them into `system/vita3k-plus/` the first time it starts, and again after an update of the core.

The PS Vita system firmware is required: download it from PlayStation's website and put it in `system/vita3k-plus/`. The preinstalled package and the fonts are optional; without them a game still starts, and the core says in the log which parts are missing. The three packages are told apart by their file names, in any case:

- the system firmware, required - any `.pup` without `preinst` or `font` in its name (`PSP2UPDAT.PUP`, `PSVUPDAT.PUP`, `firmware.pup`)
- the preinstalled package, optional - a `.pup` with `preinst` in its name (`preinst.pup`, `PSP2UPDAT_PREINST.PUP`)
- the fonts, optional - a `.pup` with `font` in its name (`font.pup`, `PSP2UPDAT_FONT.PUP`)

All three download under the same name, so rename the preinstalled package and the fonts as you save them.

When a game is loaded, the core installs each part that is not installed yet from its `.pup` there, and says which parts are still missing. A part already installed is left as it is; one whose install was cut short (RetroArch closed or crashed during it) does not count as installed, and is installed again from its `.pup`.

A `.pup` can also be loaded from RetroArch like a game, under any name: the core installs it over what is installed, so a newer system firmware updates it, says which parts of the firmware are still missing, and starts nothing. Installs, and what a Run Mode change deletes, run while RetroArch keeps running, with their progress shown in RetroArch's message; the game starts when they are done.

## Content

A game is loaded as a `.pkg`, `.vpk` or `.zip`, as a game folder, or through the folder's `eboot.bin`. Through RetroArch's file access (Android's file picker, Samba), which gives the core a URI, only the `.pkg`, `.vpk` and `.zip` load; a folder, or its `eboot.bin`, does not. With Run Mode set to Direct or Direct with Cache (the default is the first), the game is read where it lies as it goes, whichever of these it is; with Installed it is installed into the core's folder (`system/vita3k-plus/`, or as Storage Location says) the first time it is started, and started from there afterwards. Where the system folder is on a file system without sparse files (FAT32, exFAT), Run Mode offers Installed only. A game's updates and DLC (PKG, VPK or ZIP) beside it, or inside its folder, are listed in the core options under Content (with Include Subdirectories, also in every directory below), and the Remove Content category, after Content, lists every title the core holds data of, with the size of what it would delete (measured when the title is closed), the running one first and then the latest seen (kept in `ux0/libretro_pkg/titles.tsv`): a title turned on there has what the core wrote for it deleted as the content is closed or reset, or at the next start if that was cut short (its install, update and DLC, also those set aside, persistent cache and shader cache; its saves and trophies too, every account's, as Delete user saves and trophies of removed titles, the first option there, says: No by default, Saves only, Trophies only or Both, which stays as set; they are not in the size shown, and a title's install going for another Run Mode never takes them). A DLC turned off, or an installed update another version or None is chosen over, is set aside in `ux0/libretro_pkg/off` and comes back when chosen again. Where things go: an installed game in `ux0/app/<title ID>`, its update in `ux0/patch/<title ID>`, its DLC in `ux0/addcont/<title ID>`, and Direct with Cache's persistent cache in `cache/pkg`, all in the core's folder; with Storage Limit (Remove Content, Off by default) set, the titles played longest ago lose what Remove Content deletes when a title is closed while all of them together take more than that (saves and trophies only as Remove Content's option says). A game started in another Run Mode than before has what the last one left deleted first, moved aside in one step and then deleted, so that a deletion cut short leaves nothing half there: its install when it now runs Direct (with an update and DLC installed from the game's folder; ones installed by loading their own file stay), its persistent cache when it no longer runs Direct with Cache; its shader cache stays. The core options' Trophies category lists the running game's trophies, which are kept in `vita3k-plus/ux0/user/<account>/trophy` in RetroArch's save directory, with the saves in `vita3k-plus/ux0/user/<account>/savedata`, and a trophy earned while playing is announced over the picture with its icon, as in the standalone.

A game, update or DLC can also be loaded as a `.pkg`, with its license next to it: `work.bin`, `<pkg name>.rif`, or the zRIF in `<pkg name>.zrif`. Run Mode says whether it is run directly (it starts in seconds and its files are decrypted from the PKG as the game reads them) or installed into `ux0/app`; an update or DLC loaded on its own is installed (Installed in Content, whatever the Run Mode).

## Requirements

The core renders with Vulkan (1.1 or later) on RetroArch's own device, or with OpenGL. Set RetroArch's video driver to `vulkan` (or `glcore`).

## Controls

The pad is the Vita's buttons and sticks. Games that use the gyroscope and accelerometer (Gravity Rush, for one) get them from RetroArch's sensor interface wherever RetroArch has sensors to give: on Android devices and with controllers whose driver reports them. Elsewhere they get no motion.

## Core options

- **GPU**: renderer (Automatic follows RetroArch's video driver), internal resolution, anisotropic filtering, the shader compile overlay, surface sync, FPS hack; for Vulkan only, and hidden while the content runs on OpenGL: asynchronous pipeline compilation, memory mapping, high-accuracy rendering. Filtering is left to RetroArch's video settings and shaders.
- **CPU**: CPU optimizations.
- **System**: Storage Location (the core's folder with the Vita's storage, installs and caches, the accounts with their saves and trophies, the photo album and the registry being in RetroArch's save directory: `system/vita3k-plus/`, or `vita3k-plus/` in RetroArch's download directory (Settings > Directory > Downloads), from the next start or reset, the data moved over then, and offered only where it all fits; the `.pup` files and camera images stay in `system/vita3k-plus/`), PS TV mode, modules mode, confirm button, system language, date format, time format, file loading delay. The date and time are the host's, as in standalone Vita3K.
- **Modules**: the firmware's modules (`vs0/sys/external`), each on or off, loaded when Modules Mode (in System) is Auto & Manual or Manual; listed only then. Saved per game with RetroArch's game options, as upstream keeps them per game.
- **Audio**: volume, NGS audio engine.
- **Camera**: what the front and back cameras see: RetroArch's camera (Host Camera; it needs Settings > Privacy > Camera Access on, and a camera driver for the platform), an image (`system/vita3k-plus/camera/front.png` or `back.png`, also `.jpg`), or a solid colour.
- **Network**: PSN signed in, HTTP (on or off, timeout and read-end attempts and sleeps), the adhoc address among the host's network interfaces.
- **Accounts**: the account a game starts as (Active Account), Create Account, Rename Active Account (a name entry by pad or keyboard, shown as RetroArch's notification) and Remove Account. Each account (`ux0/user/<id>`) has its own saves and trophies. Their names are in `account_name.txt` in the core's folder, one `<id> = <name>` line each, which the core writes at each start; change a name there and the account has it the next time a game starts.

## Building

The core is built with CMake, as Vita3K is. The [workflow](.github/workflows/libretro.yml) shows the full setup for each platform; on Linux:

```sh
git clone --recursive -b libretro https://github.com/WizzardSK/vita3k-libretro.git
cd vita3k-libretro
cmake --preset linux-ninja-clang -DBUILD_LIBRETRO=ON -DCMAKE_POSITION_INDEPENDENT_CODE=ON \
  -DCMAKE_LINKER_TYPE=LLD -DCMAKE_SHARED_LINKER_FLAGS=-Wl,-Bsymbolic -DVITA3K_FORCE_CUSTOM_BOOST=ON
cmake --build build/linux-ninja-clang --config Release --target vita3k_libretro
```

`.gitlab-ci.yml` is the recipe for libretro's buildbot.

## Updating from upstream

Upstream Vita3K is merged in as it is. `upstream.version` holds the build number and commit of the upstream the core is built on, which is the core's version ("v0.2.1 4123"); update it with every merge (`git rev-list --count` and `git rev-parse --short=9` of the merged upstream commit), along with `display_version` in `vita3k_libretro.info` and the version named at the top of this file. One rule for the merge itself: the paths in `.upstream-excluded` (the standalone app's parts) were deleted on purpose and stay deleted. Right after merging, run `git rm -r -q --ignore-unmatch --pathspec-from-file=.upstream-excluded`, and never resolve a conflict on one of those paths by restoring the file.

## License

GPLv2, as Vita3K.
