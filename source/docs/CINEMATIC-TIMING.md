# Recover missing cinematic dialogue

A custom voice can work in gameplay and switch back during a cutscene. The same words can exist as an isolated line and as part of a shared recording. A pack that edits one copy leaves the other copy alone.

First check the [loaded pack and role](VOICE-AUTHORING.md#5-check-the-pack-in-the-game). Then pick **one missing line and one nearby line you know works**. Record the scene variant, the speaker, and a short cue for each in your private notes. Compare both against the list of edits actually included in the pack.

| What you find | Next check |
| --- | --- |
| The recording has no edits | Find the bank and time for that variant below. A bank is a container for recorded audio. |
| The bank has other edits | Match this turn to a time and channel. Check rejected takes, alternate performances and silent separation results. |
| The pack includes the right time | Decode the final packed audio. Listen for the intended voice, original speech in other channels and a nearby actor accidentally included in the replacement. |
| The decoded mix sounds right | Restart, replay the same branch, then compare the runtime log with the **archive byte intervals** for that turn. A read may start before an edited interval or cover only part of it. |

This is a method for authors building their own cinematic tools. The [gameplay builder](../voice-pack-tools/buildpack/README.md) accepts finished standalone streams. It does not perform the transcription, alignment, separation or cinematic encoding described here.

## 1. Find the recording

Use the indexed game edition from [step 1 of the walkthrough](VOICE-AUTHORING.md#1-identify-the-speaker-and-the-exact-stream). In the same PowerShell session, this example uses SixNG 0.56.0 and Python to count subtitle rows with a candidate master time. It prints only totals and keeps the catalog in memory.

~~~powershell
@'
import json, subprocess, sys
from collections import Counter

def catalog(*flags):
    cmd = [sys.argv[1], "cutscenes", "--limit", "0", "--quiet", *flags]
    return json.loads(subprocess.check_output(cmd))

masters = {m["id"]: (m.get("bank") or {}).get("bank")
           for m in catalog("--masters")["masters"]}
counts = Counter()
for scene in catalog()["scenes"]:
    bank = (scene.get("audio") or {}).get("bank")
    for cue in scene.get("subtitles") or []:
        times = cue.get("bank_times") or []
        if not bank:
            counts["no scene bank"] += 1
        elif not times:
            counts["scene time only"] += 1
        elif any(masters.get(t.get("master")) != bank for t in times):
            counts["check master or bank"] += 1
        else:
            counts["candidate master time"] += 1
print(dict(counts))
'@ | python -B - $six
if ($LASTEXITCODE) { throw 'Check the SixNG paths and indexes' }
~~~

These counts cover **all speakers**. For a working list, retain each scene name, section, take, subtitle label, speaker, local start and end, scene bank, and every candidate master and bank time. Keep surrounding speakers for alignment. Resolve labels to subtitles from your own matching edition. A matching bank still needs a speaker check. Flag conflicts, missing speaker evidence, and times outside the recording.

Use the archive index to find the bank start and size. Match the center stream ID from the channel metadata to the physical bank header. Confirm the sample rate, channel order and block clocks. Skip a layout you cannot verify. Local subtitle time, bank time in seconds and byte position in the archive are three different measurements.

## 2. Recover a missing clock

1. **Transcribe the original center channel once per bank.** Keep word starts, ends and confidence. The reference pass used faster-whisper large-v3, English, FP16, beam size 5 and word timestamps, with conditioning on the previous segment disabled. Cache each finished transcript by archive identity, bank, channel and recognizer settings. Write a temporary file, validate and flush it, then replace the completed file atomically. Resume from valid files after interruption.
2. **Find the section.** Normalize case, punctuation and contractions consistently. Match distinctive phrases from any speaker in the same scene section. Prefer a few longer phrases to repeated one-word replies. If the bank is unknown, search other transcripts for distinctive sequences of four or more words. Require independent neighboring matches before accepting a new bank. Keep competing takes separate.
3. **Estimate the offset.** For each matched phrase, subtract its local subtitle start from its recognized bank start. Cluster similar offsets for this section only. Use the median of a consistent cluster supported by at least two distinct phrases, including a phrase other than the target. Hold conflicting clusters and implausible durations. Apply the offset to both local endpoints and check the predicted words against the recording.
4. **Listen around the estimate.** Compare against known timed cues in the same bank. Find real speech edges in the waveform, including quiet consonants. Check the preceding and following speakers. If the isolated vocal is silent, listen to the original center before discarding the turn. Use it directly only if the intended voice is already isolated. Keep uncertain speech original.

**Worked example.** Two cues start at 2.00 and 8.00 seconds locally. Their words start at 22.10 and 28.30 seconds in the bank. The offsets are 20.10 and 20.30 seconds. Their median is 20.20 seconds, so a local cue at 4.00–5.30 seconds has an estimated bank window of 24.20–25.50 seconds. Listen on either side before cutting. Recompute the offset when the section or take changes.

## 3. Decide what to edit

Keep separate fields for the estimated window, matched word times, reviewed speech boundaries, and the final packet ranges. Sort by bank, channel and time. Collapse duplicate placements only when they use the same physical speech. Identical words in another take can require a separate edit.

Flag neighboring speech, conflicting speaker tags, overlaps with previous edits, large timing errors and alternate takes. One conservative check looks for at least 70 ms of quiet on both sides and compares **all** words inside those gaps with the expected phrase. Even a perfect text match can include another actor's breath, a click or a room effect. Listen to the material that would be removed and to the audio that would remain.

In one small test, 42 of 59 speech candidates had a supported clock estimate. A separate control returned estimates for 21 of 23 known cues, with a median start error of 200 ms early. These tests show why a timing estimate needs review. Do not apply a fixed 200 ms correction to other recordings.

## 4. Verify the repair

Return to [separation and audition](VOICE-AUTHORING.md#map-separate-and-audition). Keep a copy of the previous pack and its accepted edits. Rebuild from the verified gameplay pack with the complete set of approved cinematic swaps. When adding to an edited bank, reconcile the old and new changes on the original timeline. Preserve unchanged packets even in short gaps between nearby edits.

After [merging](VOICE-AUTHORING.md#rebuild-and-merge), compare old and new payload bytes by archive offset and length. Confirm that each intended change survived packing and that unrelated ranges and channels stayed intact. Decode from the **finished pack** and compare the remix and neighboring dialogue before installing. Restart and replay the missing line and the known working line.

A pack can pass every checksum while omitting a scene. Track which takes were included, held, left original or never located. Report coverage per performance separately from the number of subtitle rows, byte ranges or logged reads.
