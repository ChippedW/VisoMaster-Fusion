# Changelog: five pull requests for VisoMaster Fusion

Based on `dev` 4.1.6. Unless stated otherwise, measured on an RTX 4090, i7-14700KF, 7 threads, Windows 11.

| # | Pull request | What you get | Depends on |
|---|---|---|---|
| 1 | [Faster CPU copies](#1-faster-cpu-copies) | 9.0 to 10.1 fps with the iris colour option | Nothing |
| 2 | [Full speed in the background](#2-full-speed-in-the-background) | 28.6 to 20.9 s for the same recording when another window is in front | Nothing |
| 3 | [TensorRT-RTX provider](#3-tensorrt-rtx-provider) | 9.0 to 14.3 fps with the first one, models ready in seconds | 1 |
| 4 | [Face Sets](#4-face-sets) | Named groups of input photos, loaded with one click | Nothing |
| 5 | [Changing the restorer no longer freezes the window](#5-changing-the-restorer-no-longer-freezes-the-window) | The window no longer freezes, and a text says when a setting is applied | Nothing |

---

## 1. Faster CPU copies

**What you get:** the iris colour option no longer holds up the other threads. 9.0 to 10.1 fps (+12%) with many options on.

### Fixed
- The iris colour option copies the eyes to the processor. With `.cpu()`, the CUDA driver makes the other threads wait until all the work queued before that copy is done.
- The new helper `platform_support.copy_to_cpu()` copies into pinned memory. The copy is queued like any other GPU work, and only the calling thread waits for it.
- It is also used for a copy in the face detector and for the recording preview.

### Result

![CPU copy fix](cpu-copy-speed.png)

| Short 1080p video, many options on | Before | After |
|---|---|---|
| Iris colour on | 9.0 fps | 10.1 fps (+12%) |
| Iris colour off | 10.2 fps | 10.2 fps |

RTX 4090, i7-14700KF, 7 threads, Windows 11, TensorRT provider.

### Good to know
- The picture is unchanged. There is no setting: the fix is always on.
- With the iris option as the only extra option, there is no measurable gain.

---

## 2. Full speed in the background

**What you get:** a recording no longer slows down when another window covers VisoMaster.

### Fixed
- Windows 11 slows down a program whose window is not in front (EcoQoS). It also ignores its timer requests, so the short waits of the frame pipeline last about 15.6 ms instead of 1 ms.
- At startup, `main.py` now asks Windows not to do that for the VisoMaster process (`SetProcessInformation`, `ProcessPowerThrottling`). No system setting is changed, and the request ends with the process.

### Result

![Recording time, window in front or behind](background-speed.png)

| Same 270-frame 1080p recording | Time |
|---|---|
| Window in front | 20.3 s |
| Window behind another one, before | 28.6 s |
| Window behind another one, with the exemption | 20.9 s |

RTX 4090, i7-14700KF, 1 thread, Windows 11.

### Good to know
- These times were measured in October 2026. The exemption was then requested by the API add-on (`tools/vmf_api`), with the same Windows call. This pull request gives it to everyone, without the add-on.
- A minimized window was not timed. Windows treats it like a covered one.
- To keep the Windows behaviour, for example on a laptop battery, set `VISOMASTER_ALLOW_POWER_THROTTLING=1`.
- Windows only. Nothing changes on Linux or macOS. If the call fails, VisoMaster starts normally and prints why.

---

## 3. TensorRT-RTX provider

**What you get:** a new provider based on NVIDIA TensorRT for RTX 1.8. With many options on, recordings go from 9.0 to 14.3 fps (+58%), and models are ready in seconds instead of minutes.

### Added
- `TensorRT-RTX` in the provider list. It is listed only on an RTX 30 series card or newer. Older cards keep the same choices as before.
- 40 models run on TensorRT-RTX. The others stay on classic TensorRT, where they were faster or safer.
- Models are prepared on first use, in their own folder, `tensorrt-rtx-cache`. Existing TensorRT engines are not touched.
- The usual build window opens while a model is prepared.
- Automatic repairs for the models that crashed or gave a wrong picture with it: CodeFormer, GPEN, GFPGAN, VQFR-v2 and the LivePortrait motion extractor.

### Changed, only when TensorRT-RTX is selected
- Each model uses the precision that was tested, fp16 or fp32. The model manager shows it as locked. Your own choices come back with the other providers.

### Speed

![Recording speed](speed-summary.png)

| Many options on | TensorRT, before | TensorRT-RTX | Difference |
|---|---|---|---|
| Short 1080p video | 9.0 fps | 14.3 fps | +58% |
| 3-minute 1080p video | 10.4 fps | 16.1 fps | +55% |
| VR180 video, YOLO 11 VR | 3.3 fps | 4.2 fps | +27% |
| VR180 video, YOLO 12 VR | 3.2 fps | 3.7 fps | +16% |
| Video memory, short video | 9.0 GB | 7.5 GB | -17% |

RTX 4090, i7-14700KF, 7 threads, Windows 11. The TensorRT-RTX figures include the CPU copy fix of the first pull request, which gives +12% on its own on the short video.

<details><summary>Every feature, one at a time</summary>

![Every feature](rtx-all-features.png)

</details>

### Time to prepare the models

The 34 models timed on both sides take 86 minutes with TensorRT and 4.7 minutes with TensorRT-RTX.

<details><summary>Every model</summary>

![Time to prepare each model](rtx-build-times.png)

</details>

### Quality
- 33 features were compared frame by frame, and the worst frames were checked by eye. 30 run on TensorRT-RTX with no visible loss.
- CodeFormer, YOLO 8 and GFPGAN-v1.4 are closer to the original model than with classic TensorRT.
- 3 stay on classic TensorRT: SimSwap512 (the picture changes), YOLO 11 VR180 (a few false faces and missed swaps) and GhostFace-v1 (no gain).

### How it looks

![Model manager](rtx-model-manager.png)

![Build window](rtx-build-window.png)

### Good to know
- It adds one dependency, `onnxruntime-ep-nv-tensorrt-rtx` 0.5.1 (Apache-2.0, about 250 MB installed). Without it, the provider is simply not listed.
- Preparing a model cannot be cancelled. It takes a few seconds per model.
- Changing provider turns the swap off, as before. Click Swap Faces again.
- **Tested on one card only, an RTX 4090.** Tests on RTX 30 and RTX 50 series cards are welcome.

---

## 4. Face Sets

**What you get:** a **FaceSet** tab, next to the embedding tabs. A Face Set is a named group of input photos, loaded on a target face with one click.

![FaceSet tab](face-sets-tab.png)

### Added
- Saving a set copies the photos into its own folder. The originals are never changed, and no embedding is created.
- Photos can be added or removed later. Removed photos and deleted sets go to the recycle bin.
- Each set keeps its own merge method, Mean or Median, without changing the global setting.
- Live preview: in the save and edit windows, changing the merge method or removing a photo updates the picture at once.
- **Folder...** chooses where the sets are stored, and **Open Folder** shows it. A set can be copied to another VisoMaster.
- The folder can be on a network share or a removable disk. When it is missing, VisoMaster starts normally, the tab says so, and **Refresh** reads it again.
- Workspaces and jobs remember the sets they use.
- The user manual describes all of it.

![Edit window](face-sets-edit.png)

### Checked
- A Face Set gives exactly the same picture as the same photos selected by hand, with Mean and Median, with and without the denoiser.

### Good to know
- With one or two photos, Mean and Median give the same picture. With several good photos of the same person, the difference is small. Median mostly helps when one photo does not match the others.
- When a missing folder comes back, click the set again to apply it.
- A real disconnected network share was not tested, only simulated.

---

## 5. Changing the restorer no longer freezes the window

**What you get:** the window keeps answering when you try several face restorers in a row, and a small text tells when the new setting is applied.

### Fixed
- Choosing a restorer released the old model and loaded the new one on the interface thread. The release waits for the picture being computed, and a load takes seconds, so the window froze.
- Trying several restorers quickly loaded every one of them, one after the other.
- The choice is now applied by a background thread, 0.3 s after the last change. Only the last restorer is loaded, and the unused ones are released.

### Added
- A small text over the picture: "Loading GFPGAN-v1.4..." while a model loads, then "Updating the picture...". It disappears once the picture is up to date, and is not shown for work shorter than 0.4 s.

![Loading text](loading-text.png)

### Result

![Time blocked](restorer-freeze.png)

| Time the window was blocked | Before | After |
|---|---|---|
| 4 quick changes, on CPU | 20.2 s | 0.0 s |
| RTX 4090 with TensorRT-RTX | 13.5 s for the first change | 0.1 s at worst over 4 changes |

The graphics card test was limited to the slow cores of the processor, so its times are longer than usual.

### Checked
- After several quick changes, the picture is exactly the one given by the last restorer alone.
- A recording started right after a change is saved.
- Changing the restorer during playback does not stop it.

### Good to know
- Only the face restorers are fixed. Some other options, such as the frame enhancer or the face re-aging, still load their model on the interface thread.
- Not tested on the graphics card with the classic TensorRT provider.
