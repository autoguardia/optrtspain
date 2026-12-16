# Video engineering — current stack and roadmap

## Current workflow (founder-confirmed)
The operator currently uses **OpusClip** for clipping and **CapCut** for final editing. The founder confirmed that this workflow is not taking excessive time. Keep it as the manual control workflow; automation is not an immediate priority. Only adopt a candidate if a measured test proves more approved videos per hour with equivalent or better quality.

## Goal
Increase approved clips per source hour while maintaining context, accurate Spanish captions, rights and human QA.

Flow: authorized source → transcription → candidate moments → edit plan → vertical crop → captions → brand/CTA → review queue → human approval → scheduling/publishing → metrics.

## Candidates reviewed from public GitHub docs

### Shorts — hands-on local editor
https://github.com/MarioRodrigues10/shorts
Windows/macOS/Linux; auto captions, transcript edits, silence/retake removal and vertical export; MIT license. It exports files and does not post directly. Has Windows PowerShell setup. First test with NoVision; do not enable optional face polish before license review.

### AutoClip — clip discovery
https://github.com/artbyjazi/autoclip
Local-first AI clipper, transcription, highlight ranking, vertical reframe and captions; MIT. README says pre-1.0 and that its reframe acceptance bar and clip-selection quality are not fully validated. Windows needs Python 3.11/3.12, Node 20+, full FFmpeg build; GPU optional. Does not publish directly.

### Auto-Editor — silence trimming
https://github.com/WyattBlue/auto-editor
CLI focused on silence/dead-space editing and exports to other editors. Utility, not a full social-content system.

### Remotion — later branded templates
https://github.com/remotion-dev/remotion
Programmatic React video rendering. Repository notes a special license; assess commercial use before deployment.

## Antigravity investigation
Founder reports collaborators use Google's Antigravity agents to edit, create, queue and schedule posts. Before adopting, inspect:
- exact repository/workflow and all scripts;
- whether it calls official platform APIs or uses browser automation;
- credential storage and permissions;
- media storage;
- approval gates;
- retries, duplicate prevention, logs and failure handling;
- license and paid service costs.
Do not share passwords, cookies, tokens or recovery codes. Inspect a sanitized copy before running.

## First pilot
1. Receive original source from Sandra/rightsholder and confirm permitted use.
2. Store source locally, never in Git.
3. Generate transcript and candidate clips.
4. Produce one 9:16 draft with Spanish captions.
5. Correct accents, card names, context and sentence boundaries.
6. Add original explanation/context, not only captions/borders.
7. Add one CTA and presenter/brand credit.
8. Check crop, audio, safe areas and full video.
9. Human approval.
10. Publish manually or via platform draft; record URL and metrics.

Compare current OpusClip+CapCut vs candidate by: time to usable draft, usable clips/source hour, heavy correction rate, subtitle errors, context errors, operator minutes per approved clip and export failures. Winner = approved clips/hour, not raw generated count.

Media folders are local only: 00_Inbox → 01_Authorized_Source → 02_Transcripts → 03_Edit_Projects → 04_Review → 05_Approved → 06_Published.

## Latest reference and decision

See [`18-reference-video-analysis.md`](18-reference-video-analysis.md) for the complete teardown of the supplied 3:50 Virgo reading, including the zodiac header, presenter area, phrase captions, lower CTA variations and the distinction between finished reference footage and clean input for automatic transcription.

See [`19-operating-runbook.md`](19-operating-runbook.md) for the full manual-first workflow, approval gates, content statuses, sales statuses and weekly operating rhythm.
