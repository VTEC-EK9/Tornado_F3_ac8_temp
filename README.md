# Panavia Tornado F.3

Fly the Panavia Tornado F.3 in **ACE COMBAT 8: WINGS OF THEVE**. The RAF interceptor has its own aircraft slot and can fly alongside the Tornado GR.4. Select it for yourself or your campaign wingmen.

**[Download v1.0.0 for Windows](https://github.com/VTEC-EK9/Tornado_F3_ac8_temp/releases/download/v1.0.0/Tornado-F3-Add-On-1.0.0.zip)** · [Release notes](https://github.com/VTEC-EK9/Tornado_F3_ac8_temp/releases/tag/v1.0.0) · [Installation](#installation) · [Screenshots](#screenshots)

Public test build · Offline single-player · One ZIP for ACE8 Mod Launcher

![Tornado F.3 taking fuel over a cloud layer](screenshots/refueling.png)

## Aircraft

- Variable-sweep wings, animated flight controls, engine nozzles and a two-seat cockpit.
- Select **HVAA** to bring up the Foxhunter radar page. Switching away from HVAA restores the horizontal situation display. Use the normal weapon controls.
- **HVAA** and **SASM** are the default special weapons. **LAGM** is also available.
- Equip the **Drop Tank** part to mount two external tanks. Hold the weapon switch control to jettison them.
- Select **SASM + LAGM** for the EF3 configuration with dedicated pylons, outer countermeasure pods and ALARM models. The weapon selection still uses AC8’s SASM and LAGM controls.
- 24 paint slots, including Joker Squadron, Little Bee and three ACE COMBAT X schemes. Slots 001, 007 and 010 are FCU, blank Queen and blank Joker. Custom emblems go on the fin. Slots 107–109 are Leasath, Special 1 and Special 2.

## Requirements

Windows PC, ACE COMBAT 8, UE4SS and Mod Loader 1.3.1 or newer. Use offline single-player. SkinSlotText 1.2.1 and the F.3 labels are included.

## Installation

### ACE8 Mod Launcher

1. Close the game. Open [ACE8 Mod Launcher](https://www.nexusmods.com/acecombat8wingsoftheve/mods/64) and choose **Set up modding** if this is your first mod.
2. Choose **Mods → Add a mod** and select `Tornado-F3-Add-On-1.0.0.zip` without extracting it.
3. Enable `TornadoF3_Addon`, `TornadoF3Late-us4ss` and `SkinSlotText`. The script folder retains its original name. In the game the aircraft is **Tornado F.3**.
4. Choose **Play Modded**, load a campaign save and select the F.3 in the hangar.

If you used an earlier development build, remove its F.3 aircraft and separate paint or tank packs first. This release combines them in one aircraft pack. Keep the shared loader and any GR.4 files.

### Manual installation

With the game closed and the loaders installed, extract the ZIP and merge its three folders into `Game\Binaries\Win64\ue4ss\Mods` under the game installation.

- `IoStoreLoaderMod\TornadoF3_Addon` contains the matching .pak, .utoc and .ucas files. Keep them together. If you manage load order manually, enable `+TornadoF3_Addon` in `IoStoreLoaderMod\loadorder.txt`.
- `TornadoF3Late-us4ss` contains the aircraft scripts. Keep its name and the included enabled.txt.
- `SkinSlotText` supplies the aircraft and skin names. If you already use it, keep your runtime files and other labels. Copy only `SkinSlotText\Scripts\texts\TornadoF3Late.ini` from this folder.

## Compatibility and removal

The F.3 uses aircraft ID `91010`. Avoid another add-on using the same ID. An earlier build passed hangar and Mission 08 Free Flight checks with the GR.4 on Steam build 27524536. The EF3 configuration and three new paint slots in this prerelease still need in-game verification. The most recent formation checks used simulated aircraft.

If CFA-44B 1.0.3 disappears with ADF-11F Raven 1.0.2 installed, both versions use weapon ID 29. Disabling Raven restored CFA-44B in our test with the F.3 enabled.

If the F.3 is missing, check the three entries above and look for `REGISTERED aircraft 91010` in `Game\Binaries\Win64\ue4ss\UE4SS.log`.

To remove the aircraft, first switch the player, wingmen and saved presets to stock aircraft, save and exit. Remove the two F.3 entries in the launcher or remove their folders manually. Remove only the F.3 label file from SkinSlotText if other mods use it.

## Screenshots

These in-game captures are from development builds. Markings and equipment can vary by loadout and skin.

<table>
  <tr>
    <td><img src="screenshots/standby.png" alt="Tornado F.3 on the apron with the canopy open" width="430"></td>
    <td><img src="screenshots/cockpit.png" alt="Pilot instruments and radar warning receiver" width="430"></td>
  </tr>
  <tr>
    <td><img src="screenshots/leasath.png" alt="Leasath camouflage and external tanks in Mission 08" width="430"></td>
    <td><img src="screenshots/breakaway.png" alt="Tornado F.3 banking away from the tanker" width="430"></td>
  </tr>
</table>

<details>
<summary>Blender preview of the three new paint schemes</summary>

![Three F.3 paint schemes with black, red and grey fins](screenshots/new-paints.png)

</details>

## Changelog

### [1.0.0](https://github.com/VTEC-EK9/Tornado_F3_ac8_temp/releases/tag/v1.0.0)

First public test release. Includes the F.3, cockpit instrumentation, 24 paint slots, drop tanks and the EF3 configuration in one download.

<details>
<summary>SHA-256 for Tornado-F3-Add-On-1.0.0.zip</summary>

```text
f274ff8e4915eafb647fc5aa181f972280b77694f77b158ff04e6039555cf62d
```

</details>

## Credits

- **VTEC-EK9** — Tornado F.3 add-on and AC8 integration.
- **Gaijin Entertainment / War Thunder** — original aircraft, cockpit and animation references adapted for the F.3.
- **Bandai Namco Entertainment / Project Aces** — ACE COMBAT 8, ACE COMBAT X and squadron artwork.
- **NotalieNNA** — SkinSlotText, included from [ACE8 Skin Studio](https://www.nexusmods.com/acecombat8wingsoftheve/mods/52).
- **UE4SS and ACE8 modding tool authors** — runtime and loader support.

OpenAI Codex assisted with development, testing and release packaging. This is an unofficial fan modification. Original assets and trademarks belong to their respective owners.
