# FrameSlate v0.1.0

A local, read-only editorial camera report and contact-sheet tool. FrameSlate processes explicitly selected files, records the media's actual FFprobe-reported technical data, and allows a filmmaker to supply scene/shot/take/camera/operator/notes. It is not a drive catalogue or duplicate finder (FrameDepot), transfer/backup tool, or VFX renderer.

## Working functional release candidate

Python 3.10+; no third-party Python dependencies. Install FFprobe and FFmpeg on PATH for real metadata and decoded previews. The program does not fetch anything, scan whole drives, modify originals, guess metadata, rename clips or overwrite reports. In this functional-first release, no desktop GUI, visual branding, icon or installer is included.

From the extracted source directory:

```sh
python -m frameslate --version
python -m frameslate scan "D:/Camera/A001.mov" "D:/Camera/A002.mov" --output "C:/Reports/Today_001"
```

Replace example paths; report parent must already exist. On macOS/Linux, use conventional paths such as `/Volumes/CAMERA/A001.mov` and `~/Reports/Today_001`. Output must be a **new folder**. Source files stay untouched (normal operating-system read access may update atime).

Optional editable labels: save a UTF-8 JSON file mapping exact source paths to label objects. Relative paths are resolved from that JSON file's directory. All labels are strings, all are optional, and unknown fields or paths not selected are rejected to prevent accidental mislabeling.

```json
{
  "D:/Camera/A001.mov": {
    "scene": "12A",
    "shot": "Wide",
    "take": "03",
    "camera": "A",
    "operator": "Camera operator",
    "notes": "Director-selected take"
  }
}
```

```sh
python -m frameslate scan "D:/Camera/A001.mov" "D:/Camera/A002.mov" --labels "C:/Reports/labels.json" --output "C:/Reports/Today_002"
```

Each run creates `camera_report.json`, `camera_report.csv`, `camera_report.html`, `contact_sheet.html`, and an actual PNG first-decoded-frame thumbnail per selected, decodable video stream. Both HTML reports embed the previews and are readable offline; open locally in a browser and use Print/Save to PDF (A4 landscape print styling). No externally loaded fonts, scripts or media. An unavailable thumbnail is explicitly labeled, not replaced by generated imagery. CSV protects text starting with spreadsheet formula characters. JSON preserves actual strings.

Use `--no-thumbnails` when thumbnails aren't needed. Exit codes: 0 complete without warnings or errors; 1 report created with warnings or file inspection failures; 2 invalid input/output; 130 cancellation. A disk-write failure may leave a partial newly created output folder; never overwrite or delete it automatically. Re-run into a different output folder to retain previous evidence.

## Metadata accuracy

- Duration is reported from the container or, if unavailable, the selected video stream, with provenance. Raster/codec/audio data are from FFprobe, not from the filename.
- `native_fps_declared` is the selected stream's declared `r_frame_rate`; `average_fps_declared` is its declared `avg_frame_rate`. These are not independently measured frame cadence and may differ for variable frame rate files. No fabricated nominal FPS is used.
- Timecode is extracted only from a timecode metadata tag, including format/stream tags. Missing tags remain `unknown`; conflicting values are retained with source/tag provenance and `conflicting` status. No fallback to generated 00:00:00:00 or filesystem times. It does not claim to decode timecode from every proprietary ancillary stream.
- Camera/file tags are retained with exact original tag name, value, and origin. The allowlist covers common camera make/model/lens/serial/date/encoder tags; an absent or unsupported proprietary tag is not guessed. User-entered camera labels are separate from recorded metadata.
- The first non-attached-artwork video stream is inspected; multiple video streams are counted but not individually catalogued. PNGs are the actual first decoded frame of this stream; some start black. Images may have container-declared nominal FPS; this tool is intended for camera clips.
- Corrupt/proprietary/unsupported files may yield technical errors. FFprobe/FFmpeg are external applications and have network protocols disabled here, but are not a sandbox: use trustworthy local media and current binaries. Source metadata changes during inspection invalidate the associated data and thumbnail. Not designed to defend against malicious concurrent filesystem replacement.
- Reports contain full paths and recorded tags, possibly including camera serials. Keep those reports private unless deliberately sharing. The shipped source archive contains no user project files or outputs.

## Test

```sh
python -m unittest discover -s tests -v
```

Fixtures are generated locally using synthetic color frames and silence. FFmpeg-specific tests skip if executable is absent. A Windows/Ubuntu Python 3.10/3.12 CI workflow is included; hosted CI and physical camera-card testing are not represented as completed by local tests.

Copyright © 2027 Kruthik Rathod. No open-source licence has been granted in this package. Public visibility alone does not grant redistribution rights.
