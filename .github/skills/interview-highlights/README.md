# Interview Highlight Reel

Turn recorded user interviews into shareable highlight reels, structured notes, and team-ready summaries - in minutes instead of hours.

> Tested on macOS. Linux and Windows should work with adapted setup steps (see below).

---

## Why this exists

After a user research interview, the real work begins: reviewing the recording, finding the best quotes, cutting clips, writing up findings, and sharing them with your team. This typically takes 2-4 hours per interview.

This skill automates the tedious parts. Give it a video recording and transcript, and it produces:

- **A highlight reel** with title cards and burned-in subtitles - ready to share with stakeholders who'll never watch the full hour
- **Structured notes** in a Word doc with themed findings and verbatim quotes - ready for your research repository
- **A TL;DR summary** in plain text - ready to paste into Slack or Teams
- **Cross-interview reels** that pull the best clips from multiple interviews into a single thematic video

The result: your team sees the most impactful moments from your research within hours of the interview, not weeks.

### Why not just use Dovetail / Grain / Reduct?

Those are great tools. But:
- **Privacy**: This runs entirely on your machine. No interview recordings are uploaded to third-party servers. For sensitive research (enterprise customers, internal employees, regulated industries), that matters.
- **Cost**: This is free and open source. Commercial tools cost $30-100+/seat/month.
- **Customizable**: The skill file is plain text. You can tweak how it identifies themes, styles the title cards, formats the notes doc - whatever fits your workflow.

---

## What you need

- **An AI coding assistant** that supports custom skills or instructions. Currently tested with:
  - [GitHub Copilot CLI](https://github.com/github/copilot-cli) (use `SKILL.md`)
  - [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (use `CLAUDE.md`)
- **FFmpeg** with subtitle filter support
- **Python 3** with a few packages
- A recorded interview as an **.mp4 video** and **.vtt transcript** (most video conferencing tools can produce both)

---

## Setup (macOS)

```bash
# 1. Install FFmpeg with subtitle support
brew tap homebrew-ffmpeg/ffmpeg
brew install homebrew-ffmpeg/ffmpeg/ffmpeg

# 2. Install Python packages
pip3 install python-docx Pillow numpy

# 3. Verify subtitle support works
ffmpeg -filters 2>&1 | grep subtitles
# Should output: .. subtitles  V->V  Render text subtitles...
```

> **On Linux or Windows?** Ask your AI agent to adapt these setup steps for your OS. The core dependencies (FFmpeg with subtitle support, Python 3, python-docx, Pillow, numpy) are available on all platforms.

### Install the skill

**For Copilot CLI / VS Code Copilot:**
```bash
# Copy SKILL.md to your skills folder
cp SKILL.md ~/.copilot/skills/interview-highlights/SKILL.md
```

**For Claude Code:**
```bash
# Copy CLAUDE.md to your project root
cp CLAUDE.md /path/to/your/project/CLAUDE.md
```

---

## How to use

### Basic flow: single interview

1. Have your interview recording (.mp4) and transcript (.vtt) ready
2. Start a session with your AI agent and tell it you want to analyze an interview
3. The agent will ask about study context, participant code, and which outputs you want
4. It reads the transcript, surfaces the best quotes, and presents a clip guide for your review
5. You review, reorder, and approve the clips
6. It cuts the video, generates title cards, burns in subtitles, and assembles the highlight reel
7. You get a highlight reel, notes doc, and/or TL;DR summary

### Cross-interview reel (Module D)

After analyzing multiple interviews individually:
1. Tell the agent you want a cross-interview highlight reel
2. Point it to the folders containing your individual interview outputs
3. It inventories all available clips across interviews
4. You curate which clips to include and how to group them by theme
5. It assembles a single reel with section dividers and participant labels

### Getting started tip

Try it first on an interview you've already analyzed manually. You'll quickly see if the skill surfaces the same insights you did, and you can tweak the instructions from there.

---

## What it produces

```
your-output-folder/
  highlight_reel_P1.mp4              # Video highlight reel with title cards + subtitles
  P1_interview_notes.docx            # Structured notes doc with themed findings
  slack_tldr.txt                     # Plain text summary for messaging
  cross_interview_reel_study.mp4     # Combined clips from multiple interviews
  clip_guide.md                      # Reference table of all clips
  clips/                             # Individual video clips (raw cuts)
  clips_final/                       # Clips with subtitles burned in
  cards/                             # Title card images and videos
  subs/                              # SRT subtitle files
```

---

## Modules

| Module | What it produces | When to use |
|--------|-----------------|-------------|
| **A** - Highlight reel | Video with title cards + subtitles | Share the best moments with stakeholders |
| **B** - Notes doc | Word document with themes + quotes | Add to your research repository |
| **C** - TL;DR | Plain text summary | Paste into Slack/Teams immediately |
| **D** - Cross-interview reel | Combined video from multiple interviews | Show patterns across participants |

You can run any combination. Module D requires Module A to have been run on each individual interview first.

---

## Customization

The skill uses a neutral visual theme by default (dark charcoal cards, indigo accents). To use your own branding:

1. Open SKILL.md (or CLAUDE.md)
2. Find-and-replace the default color values:

| Element | Default | What it controls |
|---------|---------|-----------------|
| Card background | `#1E1E2E` | Title card background |
| Card text | `#F5F5F5` | Title card text |
| Accent color | `#6366F1` | Accent bars, doc headings |
| Body text | `#333333` | Document body text |
| Font | Helvetica Neue | All text elements |

3. Replace with your own brand colors and preferred font

---

## Sharing your outputs

You can further automate this process with the use of MCPs. For instance:
- Post the TL;DR to Slack (if you have a Slack MCP configured)
- Upload the highlight reel to Google Drive and share the link (using Google Drive MCP)
- Create a Notion page with the findings (using Notion MCP)

---

## Roadmap

- **Face blurring**: Automatic participant face blurring for privacy-sensitive research. In the meantime, you can use speaker-view recordings (where only the interviewer's screen shares or camera shows) or ask your AI agent to help apply face detection and blurring with Python's OpenCV or mediapipe libraries after generating clips.

---

## Contributing

Found a bug or have an idea? Open an issue. Pull requests welcome.

If you make improvements to the skill instructions that produce better results, please share them - the whole research community benefits.

---

## License

MIT - see [LICENSE](LICENSE)
