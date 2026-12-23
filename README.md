# Avatar Workshop

A free collection of **Unity / VRChat editor tools** built for avatar prop work, animation speed edits, animation conversion, preview/pose timing, and visibility checks — made to save you from paying for pricey single-purpose scripts when you just want to get an avatar done.

> **Where are the tools?**  
> Right now, the packaged tools and source live in the [**Releases**](https://github.com/idkwhatimdoinghelp25/Avatar-Workshop/releases) tab (not in the main repo tree).  
> Grab **`Avatar-Workshop-Master-1.0.0-preview.1.zip`** from [**v1.0.0-preview.1**](https://github.com/idkwhatimdoinghelp25/Avatar-Workshop/releases/tag/v1.0.0-preview.1) — GitHub's automatic *Source code* ZIPs only contain this repository snapshot, not the bundled tools.

---

## Included tools (`v1.0.0-preview.1`)

| Tool | Version | What it does / status |
|---|---|---|
| **Prop Transplant** | V2.3 | Reconstructed from the archived V2.3-to-V3 patch and verified against the original SHA-256 baseline. Historical successes: four donors on one receiver and one direct transplant. |
| **Prop Transplant** | V3 | Saved named-output revision (source unchanged). Earlier V3 use was tentatively recalled but not freshly acceptance-tested for this bundle. |
| **Animation Speeds** | V3.5 (simplified UI) | Simplified UI variant historically reported working for speed adjustment (not the earlier complex UI with the same version/menu). |
| **Animation Converter** | V4 | Experimental. |
| **Prop Animation Workshop** | 0.8 | Experimental preview, placement, pose, timing, and export tool. |
| **Prop Visibility Audit** | 1.0 | Diagnostic only (does not auto-fix issues). |
| **Workshop** *(optional legacy)* | 0.3 | Separately packaged legacy tool. |

Also inside the master ZIP:
- `Avatar-Workshop-All-Current.unitypackage` (all six current tools, including both Prop Transplant versions)
- Individual `.unitypackage` installers for each tool + optional legacy installer
- Exact source copies, historical READMEs/checks, installation guide, known issues, evidence/status notes, and `SHA-256` manifest

---

## Quick install

1. **Back up your Unity project first.**
2. Download **`Avatar-Workshop-Master-1.0.0-preview.1.zip`** from [Releases](https://github.com/idkwhatimdoinghelp25/Avatar-Workshop/releases/tag/v1.0.0-preview.1) and extract it.
3. Open **`START-HERE.md`** before importing.
4. Import either the combined `Avatar-Workshop-All-Current.unitypackage` or only the individual `.unitypackage` installers you need.
5. **Do not** drag the entire extracted master/Source folder into `Assets`, and avoid importing duplicate classes if older versions are already installed.

### Verify download (SHA-256)
```text
ba29498f7b019d9b0e1aa49696dad9c6435699f634196247355eb0764452a4ae
```

---

## Compatibility & important notes

- **Target environment:** Unity **2022.3.22f1** (VRChat / 360sona editor workflow).
- **Existing installs:** Historical `.meta` files were unavailable, so these installers use new deterministic GUIDs. Review Unity's import dialog carefully, and **never run both Workshop preview sessions simultaneously**.
- **Preview status:** Archive integrity, package layout, byte comparisons, unique class/menu names, checksums, and V2.3 recovery were checked — **full Unity compilation, GUI import, and avatar runtime/playback testing were not rerun** when packaging this bundle.
- **Known unresolved cases:** Ghost textures, Dragon/America behavior, and American Freedom visibility. Workshop 0.8 does not claim to repair the earlier effect/renderer issue. Later direct-mode success notes supersede the older warning still present inside unchanged V2.3 source.
- **Not bundled:** Third-party avatar assets, SDKs, shaders, animation clips, Blender/TownBuilder tools, chat transcripts, or credentials. `Avatar Hierarchy Watch` source was not recovered and is not included. No new open-source license is asserted.

---

## Support

These tools stay free because nobody should have to pay just to fix or tweak their own avatar.  
If something here saved you a headache (or an evening in Unity), you can optionally leave a tip via **[GitHub Sponsors](https://github.com/sponsors/idkwhatimdoinghelp25)** — no pressure, no paywalls.

*(Also check out [TownBuilder](https://github.com/idkwhatimdoinghelp25/TownBuilder) if you're into Blender / Assetto Corsa track tools.)*
