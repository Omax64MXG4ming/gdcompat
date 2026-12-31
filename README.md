# gdcompat

Run **Geometry Dash 2.2091** on **iOS 10 and iOS 12** (arm64) by patching GD's IPA.

> [!WARNING]
> **AI-generated.** The code, workflows and this README were written by an AI
> (Claude, by Anthropic). The patched game can launch and works on iOS 12 and
> iOS 10 (iPhone 6, iPhone 5s). Review it before you rely on it.

## Requirements

- A **decrypted** Geometry Dash 2.2091 IPA that you own. See [here](https://www.reddit.com/r/LegacyJailbreak/wiki/guides/crackingapps/).
- A 64-bit device. 32-bit devices (iPhone 5, 5c and older) cannot run this arm64 game.
- A jailbroken device with AppSync Unified, to install the re-signed IPA, unless if you sign it.

## Use it with GitHub Actions

1. Fork the repository.
2. Open **Actions → Patch IPA → Run workflow**.
3. Paste a direct `https` link to the IPA. A share page will not work.
4. Download the `GeometryDash-iOS10` artifact (a zip holding the IPA) and install it.
   The build expires, so make sure to download it!
c
## Use it on your computer

You need `python3`, `ldid`, `zip`, `unzip` and the two libraries, either built
(below) or downloaded from the Releases page into one folder.

```sh
sh build.sh
sh patch_ipa.sh input.ipa output.ipa

# or, with downloaded libraries
sh patch_ipa.sh input.ipa output.ipa ~/Downloads/gdcompat-libs
```

## Build the libraries

**macOS** (Xcode installed; `brew install ldid`):

```sh
sh build.sh
```

This path is untested: the tested libraries were built on Linux. If Xcode's
linker rejects the iOS 10.0 target, point `SDK` at an older SDK.

**Linux** (the same setup the gh actions use):

```sh
sudo apt-get install clang-18 lld-18 zip unzip
git clone --depth 1 https://github.com/theos/sdks.git ~/sdks
SDK=~/sdks/iPhoneOS10.3.sdk CC=clang-18 \
  LDFLAGS="-fuse-ld=/usr/bin/ld64.lld-18 -mlinker-version=705" sh build.sh
```

`ldid` for Linux: <https://github.com/ProcursusTeam/ldid/releases>.

The libraries land in `build/`.

## Publish a release

Push a tag (`git tag v1.0.0 && git push origin v1.0.0`), or run
**Actions → Release libraries** and type the tag.

## How it works

The game was built for iOS 13 or later. The patch changes three load commands:

| Step | Change | Fixes |
|---|---|---|
| `chkstk` | libSystem → `libgdsys.dylib` | `__chkstk_darwin` |
| `objc` | libobjc → `libgdobj.dylib` | `objc_opt_*`, `objc_alloc_init`, copy/paste menu, frame-rate query |
| `coreservices` | CoreServices becomes weak | "Library not loaded" on iOS 10/11 |

Each library re-exports the real system library and adds what is missing.
`patch_ipa.sh` also sets `MinimumOSVersion` to `10.0` and re-signs with `ldid`.
Do NOT inject the libraries with any injector as the GeometryJump binary must be patched instead!

To apply one step at a time: `python3 patch.py GeometryJump chkstk`.

## Troubleshooting

- **`error: this executable is still encrypted`**: decrypt the IPA first.
- **`dyld: Symbol not found` or `Library not loaded`**: your IPA may differ from
  the analysed build. Keep the whole message, including "Referenced from" and
  "Expected in".
- **App will not install**: check that AppSync Unified is installed.

This project is not affiliated with RobTop Games. It is an unofficial backport ;)

## License
MIT (see `LICENSE`), except `src/chkstk.s`, which is adapted from Apple's
libpthread and stays under the Apple Public Source License 2.0
(see `LICENSES/APSL-2.0.txt`). This also applies to `libgdsys.dylib`, which is
built from that file.
