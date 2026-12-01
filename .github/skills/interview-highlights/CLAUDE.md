# Interview Highlights - Claude Code Instructions

This file provides instructions for using the Interview Highlights workflow with Claude Code. Place this file in your project root or reference it when starting a session.

> If you're using GitHub Copilot CLI or VS Code Copilot, use the `SKILL.md` file instead - it uses the Copilot skill format.

---

## What this does

Turns recorded user interviews (video + transcript) into shareable deliverables:
- **Module A**: Video highlight reel with title cards and burned-in subtitles
- **Module B**: Structured Word notes doc with themed findings and verbatim quotes
- **Module C**: Plain text TL;DR for pasting into Slack/Teams/messaging
- **Module D**: Cross-interview highlight reel combining clips from multiple interviews by theme

## Prerequisites

Before first use, install these dependencies:

```bash
# FFmpeg with subtitle support (macOS)
brew tap homebrew-ffmpeg/ffmpeg
brew install homebrew-ffmpeg/ffmpeg/ffmpeg

# Python packages
pip3 install python-docx Pillow numpy

# Verify subtitle support
ffmpeg -filters 2>&1 | grep subtitles
# Should output: .. subtitles  V->V  Render text subtitles...
```

> On Linux or Windows? Ask Claude to adapt these install commands for your OS.

## How to use

Start a Claude Code session and give it an instruction like:

```
I have an interview recording and transcript. Please follow the instructions 
in CLAUDE.md to create a highlight reel and notes doc.

Video: /path/to/interview.mp4
Transcript: /path/to/interview.vtt
```

Claude will walk you through the process interactively, asking about study context, themes, and which modules you want.

---

## Detailed workflow

### Step 0: Gather context

Before analysis, Claude should ask:
1. What was this interview about? (study name, research questions, participant context)
2. Which modules? (A: highlight reel, B: notes doc, C: TL;DR, D: cross-interview reel)
3. Participant code (e.g., P1, P2). Never use real names in outputs.
4. For Module A: target length (default: under 10 min), number of clips (default: 10-15), and whether the researcher will provide themes or Claude should surface them.
5. For Module D: which previously analyzed interviews to include, what theme(s) to organize by.

### Step 1: Parse the transcript

1. Read the VTT file and parse into (timestamp, speaker, text) entries
2. Merge consecutive entries from the same speaker
3. Report: total duration, speaker count, utterance count

### Step 2: Identify themes and quotes

**Agent-led flow**: Read the full transcript and identify the strongest moments:
- Vivid language, metaphors, strong opinions
- Specific examples and stories (not generalities)
- Pain points, workarounds, unmet needs
- Moments of surprise, emotion, emphasis
- Unprompted feedback or feature requests

Group quotes into themes with exact VTT timestamps and contextual card questions.

**Researcher-led flow**: The researcher provides themes/quotes; Claude finds timestamps and proposes any additional strong moments they may have missed.

**Present a clip guide** as a markdown table:

| # | Theme | Card question | Quote snippet | Start | End | Duration |

**Wait for the researcher to review and approve before proceeding to video work.**

### Step 3: Validate video file

Run `ffprobe` to check resolution, fps, codec, duration. Confirm it matches the transcript duration.

### Step 4: Cut clips (Module A)

- Never cut mid-sentence - extend to the next sentence boundary
- Pad endings with 1-2 seconds of silence
- Pad beginnings to the start of the sentence if the quote starts mid-utterance
- Use `ffmpeg -ss [start] -to [end] -i [source] -c copy` for fast cuts
- Check total duration against target; flag clips to trim if over budget

### Step 5: Generate title cards (Module A)

3-second title cards before each clip:
- Card questions must be contextual (reflect what the participant is actually answering)
- **Styling**: Dark charcoal background (#1E1E2E), off-white text (#F5F5F5), indigo accent bar (#6366F1, 6px), header line showing study name and participant code
- Font: Helvetica Neue Bold 48pt (or your system sans-serif)
- Generate card images with PIL, convert to 3-second video with silent audio matching clip specs

### Step 6: Generate subtitles (Module A)

- Extract VTT entries for each clip's time range
- Convert to SRT with timestamps relative to clip start
- Replace real names with participant codes

### Step 7: Encode clips with subtitles (Module A)

Single FFmpeg pass for scaling + subtitle burn-in:
```bash
ffmpeg -y -i clip.mp4 \
  -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2:black,subtitles=clip.srt:force_style='FontName=Helvetica Neue,FontSize=24,PrimaryColour=&H00FFFFFF,OutlineColour=&H40000000,BackColour=&H80000000,BorderStyle=4,Outline=1,Shadow=0,MarginV=30'" \
  -c:v libx264 -preset fast -crf 23 \
  -c:a aac -b:a 32k -ar {audio_rate} -ac 1 \
  -r {fps} -pix_fmt yuv420p output.mp4
```

### Step 8: Assemble highlight reel (Module A)

Alternate title cards and clips in a concat file, then:
```bash
ffmpeg -f concat -safe 0 -i concat.txt -c copy highlight_reel.mp4
```

### Step 9: Structured notes doc (Module B)

Word document (python-docx) with:
- Themed sections with narrative explanations
- Full verbatim quotes with timestamps in callout boxes (indigo left border bar)
- Callout style: indigo left border bar (#6366F1), light gray background (#F5F5F5)
- No PII - participant codes throughout

### Step 10: TL;DR (Module C)

Plain text file:
- Plain dashes for bullets (no markdown formatting)
- Lead with the most surprising finding
- Each bullet: one insight + short verbatim quote
- End with "Biggest opportunities" section (3-5 bullets)

### Step 11: Cross-interview highlight reel (Module D)

Requires individual interviews already processed through Module A:
1. Review clip_guide.md from each interview to inventory available clips
2. Present combined inventory; researcher curates selection and groups by theme
3. Generate title cards showing participant codes so viewers know who's speaking
4. Add section divider cards between themes (4 seconds, centered theme name)
5. Re-encode clips to matching specs if they differ across interviews
6. Assemble with FFmpeg concat

---

## Output file structure

```
{output-dir}/
  highlight_reel_{participant}.mp4
  {participant}_interview_notes.docx
  slack_tldr.txt
  cross_interview_reel_{study}.mp4
  clip_guide.md
  clips/
  clips_final/
  cards/
  subs/
```

## Customization

Default colors and fonts can be changed by editing this file:

| Element | Default | What it controls |
|---------|---------|-----------------|
| Card background | #1E1E2E | Title card background |
| Card text | #F5F5F5 | Title card text |
| Accent | #6366F1 | Accent bars, headings |
| Body text | #333333 | Document text |
| Font | Helvetica Neue | All text |
