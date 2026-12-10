---
name: "capcut-talking-head-edit"
description: "Edit a CapCut talking head or VSL project by writing its draft files directly, then add Higgsfield motion graphics and place them on the timeline."
---

# CapCut talking head edit + motion graphics

Use this when Xavvi asks to cut a talking head video (Upwork intro, VSL, ad) in CapCut from raw takes and/or add motion graphics, without opening CapCut or using computer use. Write all user facing text in simple language with no en or em dashes.

The work has two phases. Each has an approval gate:
1. **Cut**: pick the best take of each script line and write the CapCut draft. Gate: show the cut list first.
2. **Motion graphics**: build graphics in Higgsfield's motion editor (Higgsedit), deliver them to the PC and place them in CapCut. Gate: two sample animations plus design questions first.

---

## 0. Setup

1. Ask Xavvi to open the chat in the Claude desktop app if no `mcp__remote-devices__` tools work. Retry `get_device_info` once; if it still fails, say the bridge is down.
2. Connected folders needed (ask for the missing ones with `device_request_folder_access`):
   * `C:\Users\<YourUser>\AppData\Local\CapCut\User Data\Projects\com.lveditor.draft` (drafts)
   * the footage folder (for example `E:\intro-video`)
   * `C:\Users\<YourUser>\AppData\Local\CapCut\Apps` (read only; holds the built in Adjust bundle)
   * `C:\Users\<YourUser>\Downloads` (only for the graphics phase)
3. Inside `device_bash` these folders show up under `$HOME/mnt/<name>`. The shell is Linux with python3, ffmpeg and ffprobe. It cannot reach huggingface.co, upload.higgsfield.ai or the Higgsfield CDN.
4. **Back up first**: `cp -p draft_content.json draft_content.json.backup-<date>` before any write. Keep every earlier backup.
5. Ask Xavvi to close the project in CapCut before any write, or CapCut will overwrite it on save. A `.locked` file in the draft folder means the project is open right now. Before writing, compare the draft's mtime with your last write to see whether CapCut saved over it.
6. **Xavvi often finishes by hand in CapCut.** Before any new write to an existing draft, re-read it and list his changes (track by track: segment times, trims, new materials, HDR, audio). Build from his current draft, not from your old script, so his edits survive.

## 1. Read the footage

* `ffprobe` each clip. iPhone footage is usually 3840x2160, 30fps, HEVC, **HLG HDR** (`color_transfer=arib-std-b67`). Match the CapCut canvas to the camera (`canvas_config.width/height`).
* For stills, tone map: `zscale=t=linear:npl=203,format=gbrpf32le,zscale=p=bt709,tonemap=hable:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p`.
* Extract 16 kHz mono WAVs (`ffmpeg -i X.MOV -ac 1 -ar 16000 X.wav`) and stage them into the workspace with `device_stage_files`.

## 2. Transcribe (workspace, models from GitHub)

Hugging Face is blocked, but GitHub releases work. `pip install --break-system-packages sherpa-onnx soundfile`, then download from `https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/`:
* `sherpa-onnx-whisper-small.en.tar.bz2` + `silero_vad.onnx`: phrase level text. **Use the int8 encoder/decoder**; the fp32 files returned garbage here.
* `sherpa-onnx-zipformer-en-2023-06-26.tar.bz2`: word start times (`OfflineRecognizer.from_transducer`; tokens starting with a space begin a new word).

Pass 1: Silero VAD (min_silence 0.35 s) splits phrases and Whisper reads each one. Use this to find takes, "take two" callouts and false starts.
Pass 2: the transducer on each chosen take. **Always run it**: Whisper smooths over restarts *inside* a take ("they pay for a CRM... nothing f... they pay for a CRM..."), and the transducer shows them. Cut those out by splitting the take into two segments.

## 3. Choose takes, then show the cut list (gate 1)

Per script line: prefer the take that matches the script word for word, then the cleaner delivery, then the later take. Handles: start about 0.15 s before the first word. End about 0.1 to 0.15 s after the last word: Xavvi trims long tails himself (he cut 0.77 s off the end of a line on the first project), so keep the gap between lines tight. Keep pauses up to about 0.5 s inside a take.

Show a table: line, clip, take used, source in to out, timeline in to out. Add a short list of judgment calls Xavvi may want to swap, plus the planned zooms. Wait for "go".

## 4. Write the CapCut draft

Build a fresh `draft_content.json` from the empty backup (or from Xavvi's current draft if he has already worked on it) with a Python script that runs in `device_bash`. Use a reference project in the same CapCut version (for example "Upwork Intro (Claude)") as the template: deep copy its main video segment and that segment's materials (`videos`, `speeds`, `placeholder_infos`, `canvases`, `sound_channel_mappings`, `material_colors`, `vocal_separations`), giving each copy a fresh uppercase UUID.

Rules that matter:
* Times are microseconds snapped to frames: `us(s) = round(round(s*30)*1e6/30)`. Track timeline position in **whole frames** and set `dur = round((tlf+nf)*1e6/30) - tl`, so each clip ends exactly where the next begins. Rounding otherwise leaves 1 µs overlaps.
* Video material: `path` = Windows path with forward slashes (`E:/intro-video/...`), real width/height, `duration` = source length in µs, `local_material_id` = the id from `draft_meta_info.json > draft_materials` for that file.
* Segment: `source_timerange` = take in/out, `target_timerange` = timeline position.
* **Slow zooms**: `common_keyframes` with two tracks, `KFTypeScaleX` and `KFTypeScaleY`. Each keyframe is `{curveType:"Line", time_offset:<µs from segment start>, values:[scale]}`. Sample a smoothstep curve (`x*x*(3-2x)`) every 0.2 s for an eased move. Use 100% to 108 or 110%. Either hold into the next cut or ease back out over about 1.7 s.
* **Adjustment layer**: a track `{type:"adjust", flag:0}` with one segment whose `material_id` points to a `placeholders` entry `{type:"adjust", name:"Adjust1"}` and whose `extra_material_refs` point to `effects` entries of `type` `saturation` / `contrast` / `shadow` (also `brightness`, `highlight`). Set `value = slider/50` and `path = C:/Users/<YourUser>/AppData/Local/CapCut/Apps/<version>/Resources/DefaultAdjustBundle/combine_adjust`. Copy the other effect fields from an existing effect material. Default grade: saturation +15, contrast +12, shadows minus 15 (`value` 0.3, 0.24, minus 0.3). This format is confirmed: CapCut kept the values and on open rewrote each effect to `resource_id: "7501974767453474064"` with a path under `User Data/Cache/effect/7501974767453474064/...`. It also adds an empty `hsl` material to the adjustment segment by itself. Make the adjustment segment end where the footage ends.
* Overlay tracks: `{type:"video", flag:2}`, segment `render_index` 2, 3, ..., `volume` 0, material `has_audio:false`. Track order bottom to top: footage, adjustment, graphics A, graphics B (alternate graphics between the two tracks so nothing overlaps on one track).
* **Xavvi's finishing defaults on footage clips** (he applied these by hand after the first project, so include them from the start):
  * **HDR**: on iPhone HLG footage, set the footage segments' `hdr_settings` to `{"mode": 4, "intensity": 1.0, "nits": 1000}`. Graphics and SDR media keep mode 1.
  * **Enhance voice** on every footage clip. CapCut stores it as a `vocal_beautifys` material `{type:"vocal_beautify", enable:true, ambient_sound_level:75, time_range:<source range>, production_path:<CapCut-made wav under Resources/audioAlg>}` in each segment's `extra_material_refs`. CapCut has to process the audio itself, so do not write this. Ask Xavvi to select all footage clips and turn on Audio > Enhance voice. When rebuilding a draft he already processed, keep his existing `vocal_beautify` refs.
* Set `d["duration"]`, `canvas_config`, `config.adjust_max_index`. Write the same text to **both** `draft_content.json` and `template-2.tmp`, and set `tm_duration` in `draft_meta_info.json`.
* Verify after writing: JSON loads, every media path exists, no overlaps per track, no source range past the end of its file.
* Rebuild the audio from the exact cut points and transcribe it again to confirm that every line is complete and every cut lands in silence.

## 5. Motion graphics: plan, sample, ask (gate 2)

* Read the reference clips Xavvi sends: make contact sheets (`ffmpeg -vf "fps=8/DUR,scale=320:-1,tile=4x2"`) and name the shared traits.
* Check `mcp__Higgsfield__balance`. With 0 credits, use only Higgsedit (shapes, type, Lucide icons, gradients), which is free. Styles that need generated images (collage, vintage) need credits; say so.
* Look at a frame of the footage to find the free space (usually the left and right thirds when he is centered). Use overlays there, and full screen cutaways for two or three key ideas (the problem, the solution flow, the end card), so his face stays on screen about 80% of the time.
* Map every graphic to word times on the **final** timeline.
* Build two samples (one overlay, one cutaway), deliver them, then ask about: look/colors, overlay vs cutaway balance, copy and real numbers (niche names, claims), resolution, and permission to download through Chrome.

Approved house style (Nov 2026, Upwork intro): purple on black. `P #A64DFF`, `SOFT #CFA6FF`, `BG0 #050308`, `BG1 #160B26`, card `rgba(10,6,16,0.94)` with a `rgba(166,77,255,0.35)` border, `INK #F5F2FA`, `DIM #A79DB8`, `RED #FF4D6A`. DM Sans 400/700 for text, JetBrains Mono for labels, Anton for big numbers. White text on a glowing purple box for the key word. Dark glass cards with purple icon badges. Output 2560x1440.

## 6. Higgsedit in the Higgsfield sandbox

`mcp__Higgsfield__get_workflow_instructions` with workflow `video-editing`, then use `mcp__Higgsfield__sandbox_exec`. Read `/opt/fable/types/fable.d.ts` for the API.

Gotchas learned:
* Run `higgsedit fonts add . "DM Sans:400" "DM Sans:700" "JetBrains Mono:400" "Anton:400"` in **each** project folder after its first build, or text falls back to a serif.
* Project size is fixed at creation. Design on a 1920x1080 grid and wrap all nodes in `group({animate:[{property:"scale",from:K,to:K,duration:DUR}]})` with `K = outW/1920`. Delete old project files before rebuilding at a new size.
* Do not use `mask` wipes inside a scaled group (they break); use opacity plus offsetX instead. Mask width must be > 0.
* Keyframe chains must strictly increase: start entrances at `max(at, 0.02)`, not 0.
* Radial gradients on a rect show a hard edge unless stops reach 0 by about offset 0.6.
* Counters and timers: one text node per value with its own `at`/`duration`.
* Keep every `sandbox_exec` poll under about 45 s of sleep (longer ones return Bad Gateway). Background jobs stop after 15 min. Send verbose logs to a file and never print them in full.
* For final renders use `size: "xl"` and run graphics in parallel with `xargs -P 6`.

**Transparent overlays for CapCut** (Higgsedit video output has no alpha): render each overlay twice, on `#000000` and on `#FFFFFF`, as PNG frames (`p.frame(i/30, ...)`). Then rebuild the alpha:

```python
# alpha.py: alpha = 1 - (white - black); colour = black / alpha  (run with multiprocessing.Pool)
a = np.clip(1 - (w - b).mean(axis=2), 0, 1)
rgb = np.where(a[..., None] > 1e-4, b / np.maximum(a[..., None], 1e-4), 0)
```

Then encode: `ffmpeg -framerate 30 -i RGBA/%04d.png -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le -alpha_bits 16 -vendor apl0 NAME.mov`. Full screen cutaways: `p.render("renders/NAME.mp4", {bitrate: 24000000})`.

Keep the helpers in a shared `lib.mjs`: palette, `show(at,out)` fade/lift, `pop(at)` overshoot scale, `slide(at,out,dx)` panel in/out, `card()`, `badge(icon)`, `swaps()` counters, `backdrop()` grid plus glow, `highlight()` word box, and `make()`. `make()` picks preview frames, frame dump (`OUT` env) or MP4 (`RENDER` env), with background from the `BG` env.

QC before delivery: composite one key frame of each overlay on grey (`ffmpeg ... overlay`) in a `montage` contact sheet and inspect it.

Name the files `MG01_<slug>.mov|mp4` in timeline order.

## 7. Deliver files to the PC

The workspace and the PC shell cannot reach Higgsfield storage, but Xavvi's Chrome can.
1. In the sandbox, zip the files with `zip -0`, keeping each part under about 300 MB. Call `mcp__Higgsfield__media_upload` with the zip filename, PUT from the sandbox with `curl --upload-file`, then `media_confirm` with type `file`. If the PUT call drops (Bad Gateway), check with `curl -I` on the CDN URL. A retry answering 412 means the file is already there.
2. `mcp__claude-in-chrome__navigate` to each CDN URL (Xavvi has approved these downloads). Chrome asks where to save each file, so use `SendUserMessage` to ask him to click **Save**.
3. Poll `Downloads` with `find -mmin`, extract with Python `zipfile` into the footage folder (for example `E:\intro-video\motion`), and compare md5 checksums with the sandbox.

## 8. Place the graphics and verify

* Graphics sit at absolute timeline times, so any later trim on the footage track leaves every graphic after it out of sync. Before placing, re-read the current draft. Compute each graphic's start from the word times *inside its footage clip*: clip timeline start + (word source time minus clip source start). If Xavvi trimmed or rippled clips, shift the graphics by the same amount and tell him.
* Add the graphics to the draft script as `(file, timeline start, track)`, read frame counts with `ffprobe` for durations, and write as in step 4. A cutaway end card may run past the footage to hold the last frame.
* **Save a placement record** next to the draft (for example `E:\intro-video\motion\placement.json`): each footage clip's timeline start at the time of placing, and each graphic's clip index plus offset inside that clip. That makes a later re-sync exact.
* Composite 3 or 4 real frames on the PC (tone mapped footage plus overlay, `setpts=PTS-STARTPTS` on both inputs) and view them to confirm position and alpha.

### Re-sync after Xavvi trims the footage

This happened on the first project: he trimmed 0.77 s off the end of one line, CapCut rippled the footage, and every graphic after it ended up late. When he has edited footage timing:
1. Wait until the `.locked` file is gone (project closed). Back up his version as `draft_content.json.backup-user-edits-<date>`, along with `draft_meta_info.json`.
2. **Edit his draft in place.** Do not rebuild from your script, or you lose his Enhance voice, HDR and other changes. Only touch `target_timerange` / `source_timerange` on the graphics segments and the adjustment segment.
3. For each graphic: find the footage clip it started on (old clip starts from the placement record), keep the same offset inside that clip, and add it to the clip's new start. Snap to a frame.
4. If his trim also cut a graphic short (CapCut trims overlays that sit on a rippled edit), restore its full length from the material duration so its exit animation plays.
5. Set the adjustment segment to end where the footage now ends, update `d["duration"]`, write `draft_content.json` + `template-2.tmp`, and update `tm_duration`.
6. Verify: no overlaps per track, his `vocal_beautify` refs and HDR mode still on every footage clip, and one word check (for example the spoken word time against the card it triggers, within about 0.05 s).

## 9. Final message

Keep it short: what is in the project, a timeline table of graphics, the finishing steps he still has to do by hand (Enhance voice), a reminder that if he trims footage later the graphics need a re-sync (offer to do it), then checks for Xavvi (transparency shows correctly, the adjustment layer is not grading the graphics, the adjust slider values), backup file names and how to restore, and leftover downloads he can delete.