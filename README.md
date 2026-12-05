<p align="center">
  <img src="assets/branding/chaoscontrol-2-icon.png" width="128" height="128" alt="ChaosControl 2 Chaos Emeralds icon">
</p>

<h1 align="center">ChaosControl 2: Battle</h1>

<p align="center">An unofficial PlayStation 5 homebrew port of the Xbox 360 edition of Sonic Adventure 2.</p>

<p align="center">
  <a href="https://github.com/BaZZtian/ChaosControl-2-Battle/releases">Download</a> · <a href="#before-you-install">Requirements</a> · <a href="#support">Help</a>
</p>

![A coastal road at sunset with red and blue light trails](assets/branding/chaoscontrol-2-key-art.jpg)

## Get the game

**PS5 build 00.002.014 is available on [GitHub Releases](https://github.com/BaZZtian/ChaosControl-2-Battle/releases/tag/00.002.014).** The app requires locally prepared Xbox 360 game data, including the game module and shaders. The standalone public PC preparation kit is still pending. See the [Prospero Store entry](https://prosperostore.net/app/PPSA99732/) for Store availability.

## Before you install

- You’ll need a PS5 that can run homebrew and your own copy of **Sonic Adventure 2 for Xbox 360** (title ID `58411202`).
- The **Battle** add-on is optional. Supply your own Xbox 360 add-on data to play Battle content.

### Game files

A computer is required for the currently verified preparation workflow. Use your owned Xbox 360 Arcade game data to build the prepared folder on the computer, then copy that folder to the PS5. The PS5 app does not extract an ISO or prepare the game on first launch.

The build targets the Xbox 360 Arcade edition, with title ID `58411202` and main and base executable revision `0.0.0.3`. Choose any outer folder name and select that folder explicitly if you have multiple copies. Preserve the full extracted tree and its internal capitalization, including `default.xex`, `gd`, `Shader` and `gd/DLL/xbox 360/Data_DLL.xex`.

| Input | Preparation and verification |
| --- | --- |
| Extracted Xbox 360 Arcade game tree | Host preparation has been tested with the revision above. The app reads an explicitly configured prepared game folder. |
| Xbox 360 Arcade `LIVE` STFS base package, content type `000D0000` | Read-only extraction into a separate folder and content verification passed on PC. The package can have any outer filename or extension. |
| Xbox 360 Battle add-on | Separate, optional input. The reviewed STFS import uses title ID `58411202` and content type `00000002`. Hero Story without Battle and the Battle join screen with the add-on were verified on the private PS5 test build. A full two-player match remains unverified. |
| Disc images, compressed disc containers, Games on Demand/SVOD, ordinary archives, GameCube and PC editions | Outside the currently supported input path. |

The candidate checks the XEX2 format, internal title and revision, and SHA-256 of the complete `default.xex`. The reference comes from the game build input used for the port. On Windows, run the following command inside your extracted game directory:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\default.xex
```

The expected digest for the 10,166,272-byte file is `f7c2a78bacb4e3b15daa1b60e2828d0a410524fc77e26e925d9a464466066d40`. A match covers this executable. Full preparation also checks the sizes and SHA-256 of the extracted files against a manifest. The release download will have a separate checksum for the complete ZIP.

The PC code generator also verifies the complete companion executable, `gd/DLL/xbox 360/Data_DLL.xex`. The expected size is 31,277,056 bytes and its SHA-256 is `942bedf0d0e47090afc167cff59318c0e7d5ed5d4336a5797845811bd32b26da`.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\gd\DLL\xbox 360\Data_DLL.xex'
```

The private PC preparation run produced the locally recompiled game code, shader package and index, the DualSense UI files, and PS5 tile music from `gd/ADX/title.adx`. Keep the original game tree available for verification and prepare into a new output folder. The public preparation kit is still pending.

The modular preparation run produces these folders. Copy the contents to the corresponding location on the PS5:

| PC output | PS5 destination |
| --- | --- |
| `data/game_root/` | Your configured game folder, for example `/data/chaoscontrol-2/PPSA99732/game_root/` |
| `prepared/modules/cc_game.prx` | `/data/chaoscontrol-2/PPSA99732/modules/cc_game.prx` |
| `prepared/shaders/sa2_shaders.mesp` and `prepared/shaders/sa2_shaders.mesp.idx` | `/data/chaoscontrol-2/PPSA99732/shaders/` |

Keep the prepared files together with the version they were generated for. The candidate validates the module and shader files when starting. Keep the optional Battle package in its own folder. The PC also generates `tile/snd0.at9` from your game data. That file is separate from the three files required to start the game. Installing owner-generated tile music over a fresh Store installation remains unverified.

The public-title configuration path is `/data/chaoscontrol-2/PPSA99732/sa2.toml`. Set `game_data_root` to the prepared game folder, for example `/data/chaoscontrol-2/PPSA99732/game_root`. This setting selects the folder explicitly, so the folder itself can have a different name. The two generated-file destinations in the table are fixed by the launcher.

For a base-only installation, these are the two path settings to use. Edit the existing entries if the file already exists.

```toml
game_data_root = "/data/chaoscontrol-2/PPSA99732/game_root"
sa2_dlc_dir = ""
```

If extraction reports **Expected a read-only LIVE STFS package**, select the original Arcade package. If it reports **Wrong title or content type**, check whether you selected the base game or Battle add-on for the corresponding step. A **SHA-256 mismatch** or **Missing required game data** calls for a fresh copy from a supported source. After an interrupted extraction, keep the source and retry in a new destination.

### Optional Battle add-on

For a base-only installation, leave the add-on source unset or keep `sa2_dlc_dir` empty. To add Battle later, put your owned Xbox 360 Battle STFS package (title `58411202`, content type `00000002`) in a separate DLC folder and set `sa2_dlc_dir` to that folder. Keep the same prepared game folder and save location. The base-game package and add-on are separate inputs.

For example, place the package inside `/data/chaoscontrol-2/PPSA99732/dlc/` and set `sa2_dlc_dir = "/data/chaoscontrol-2/PPSA99732/dlc"`. Close the app before changing this setting, then reopen it.

### Existing installations

If you have a private PS5 test build, **back up its data before updating, reinstalling or uninstalling**. Close the game and copy `game_root`, `dlc`, `user_data` and `sa2.toml` from `/data/homebrew/PPSA99732` if present. Keep that copy outside the app directory and verify it before changing the installation. `user_data` includes the main save and separate Chao data. Keep the complete directory, including hidden entries.

ProsperoStore 1.000.120 replaces the app directory on a clean update and removes it on uninstall. Before giving the Store control of a manual installation or updating an older version, back up and verify the complete game data, add-on, settings and saves. Keep that backup separately from both the app and the Store's previous-version copy. The private test build created and reloaded a native save after a full app restart. Save retention through a Store update and behavior after a fresh Store installation remain unverified.

## Support

Use [GitHub Issues](https://github.com/BaZZtian/ChaosControl-2-Battle/issues) to report a problem. Include the ChaosControl version, your PS5 firmware, your game edition and the steps that reproduce the issue.

## Credits

ChaosControl 2: Battle is maintained by [BaZZtian](https://github.com/BaZZtian).

The Xbox 360 recompilation base comes from [sa2-nx](https://github.com/ChanseyIsTheBest/sa2-nx) by ChanseyIsTheBest and its contributors.

Thanks to the [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk), [PS5 homebrew SDK](https://github.com/ps5-payload-dev/sdk), and [LLVM](https://github.com/llvm/llvm-project) contributors. Thanks also to [roeming](https://github.com/roeming/SA2B) and [nlopez99](https://github.com/nlopez99/SA2B) for earlier research references.

Sonic Adventure 2: Battle and its characters belong to SEGA and their respective rightsholders. This is an unofficial fan project. See [Credits and third-party licenses](THIRD_PARTY_NOTICES.md) for the PS5 build’s upstream code, the ChaosControl changes, and the applicable licenses.
