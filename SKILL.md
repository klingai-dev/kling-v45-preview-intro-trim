---
name: kling-v45-preview-intro-trim
version: "1.0.0"
description: Check the opening of a Kling 4.5 Preview multi-image reference video. Use when the user already has the original video and needs to inspect the opening frame by frame, extract the opening frames, or trim away the reference sheet that flashes at the beginning and verify the finished video.
---

# Checking and Trimming the Opening of a Kling 4.5 Preview Multi-Image Reference Video

Kling 4.5 Preview can extract visual information about characters, clothing, props, scenes, and more from different regions of the reference sheet used as the first frame. But sometimes the video shows the reference sheet for a few frames at the beginning before jump-cutting to the full-screen final cut.

Use the original video provided by the user directly. **The number of frames for which the sheet stays on screen varies from video to video. First confirm the actual cut point frame by frame, then trim.** Keep the original video. Do not overwrite the source file.

Choose available video tools or libraries based on the current environment, or write equivalent code. The commands at the end are for reference only. Installing FFmpeg or ffprobe is recommended but not required. If a tool is missing, give priority to completing the task with equivalent capabilities already available.

## 1. Extract Frames to Check the Opening

Inspect roughly the first 7–12 frames one by one in their original order, recording frame numbers or timestamps. If the final cut has not yet begun, continue checking subsequent frames.

- If the first frame already shows the final cut in full screen with no trace of the sheet, no trimming is needed. Deliver the original video directly.
- If traces of the sheet remain at the beginning, locate the first full-screen frame of the final cut with no trace of the sheet at all (frame `X+1`). Count all preceding sheet frames and transition frames toward `X`, and keep two screenshots for comparison, one immediately before the cut and one immediately after.
- If you cannot distinguish traces of the sheet from an intentional split screen in the final cut, first show the candidate screenshots and ask the user to confirm the cut point. Do not guess based on the frame count.

If the user only asks for detection or frame capture, deliver the inspection results and the requested screenshots, and stop here.

## 2. Trim the Opening Cleanly at the Actual Cut Point and Re-encode

**You must decode, trim by frame, and re-encode. Do not use stream copying or merely change the playback start point**, or other tools may still be able to read the opening. Trim away the first `X` frames, keep the footage starting with frame `X+1`, reset the timestamps to zero, and save as a new file.

If there is an audio track, trim the corresponding duration `t` from it in sync: for a constant frame rate, `t = X / fps`; for a variable frame rate, use the difference between the timestamps of the first clean frame and the first frame of the original video.

## 3. Verify and Deliver After Trimming

Decode the first few frames again from the trimmed version and compare them with the first clean frame of the original video. For MP4, also extract frames a second time with the edit list ignored. Both sets of screenshots must start with the first clean frame of the final cut, with no traces of the sheet, black frames, or image corruption. If verification fails, go back to the original video to reconfirm the cut point, re-encode under a new filename, and verify again.

Play the opening to confirm that the first frame is clean and the footage flows naturally without abrupt jumps. If there is sound, check that the audio and video are in sync. After verification passes, deliver the path to the finished video and the comparison screenshots from either side of the cut. Briefly state the number of frames removed, the duration removed, and the verification results.

If you cannot confirm the cut point, re-encode, or complete verification, provide only the original video and the screenshots already obtained, and explain which steps remain incomplete. Do not apply the example cut point without verifying the actual cut point. Do not substitute stream copying for re-encoding or deliver an unverified file as a finished video with the opening cleanly trimmed.

## FFmpeg Example: Frame Extraction, Frame-Accurate Trimming and Re-encoding, and Verification

Work in a separate directory and replace `raw.mp4` with the actual path to the original video. You can use `ffprobe` to read the frame rate, or directly check the `pts_time` timestamps in the `showinfo` output without running `ffprobe` first. In the log, `n=0` corresponds to `frame_01.png`, and the `n` of the first clean frame is the number of frames `X` to trim away.

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=r_frame_rate -of default=nw=1:nk=1 "raw.mp4"
ffmpeg -n -i "raw.mp4" -vf showinfo -frames:v 12 -fps_mode passthrough "frame_%02d.png"
```

The following is only an example at 24 fps, keeping the footage starting with the 8th frame (`X = 7`, `t ≈ 0.291667` seconds). When running the command, substitute the actual measured frame count and time. If there is no audio track, omit `-af` and `-c:a` and their arguments.

```bash
ffmpeg -n -i "raw.mp4" -vf "trim=start_frame=7,setpts=PTS-STARTPTS" -af "atrim=start=0.291667,asetpts=PTS-STARTPTS" -fps_mode passthrough -c:v libx264 -crf 18 -preset fast -c:a aac "trimmed.mp4"
```

Extract frames for verification twice, once with the default settings and once with the MP4 edit list ignored. Replace `trimmed.mp4` with the actual file to verify, and use a different screenshot prefix for each verification run.

```bash
ffmpeg -n -i "trimmed.mp4" -frames:v 5 -fps_mode passthrough "check_%02d.png"
ffmpeg -n -ignore_editlist 1 -i "trimmed.mp4" -frames:v 5 -fps_mode passthrough "check_raw_%02d.png"
```
