# Shorts on Windows — first pilot

Repository: https://github.com/MarioRodrigues10/shorts

This project documents Windows 10/11 support and a PowerShell installer, with auto captions, transcript editing, silence/retake removal and vertical export. Evaluate on the user's machine before relying on it.

## Before installing
- Windows 10/11 and sufficient disk space.
- Keep footage outside GitHub.
- Use only files authorized for editing and commercial use.
- Do not use optional FacePolish; one identity model has a non-commercial research license.
- Never expose cookies, tokens or passwords in terminal output.

## PowerShell
```powershell
cd $HOME\Videos
git clone https://github.com/MarioRodrigues10/shorts.git
cd shorts
powershell -ExecutionPolicy Bypass -File scripts\setup.ps1 -NoVision
```

The script can install FFmpeg, uv and Bun through winget, create Python 3.12 environment, install dependencies, build the UI and add a Start Menu shortcut. Review the script and package prompts before running.

Then run:
```powershell
shorts
```

## One-video test
1. Import one authorized local file.
2. Generate captions and transcript.
3. Correct Spanish accents, names and card terminology.
4. Remove pauses only where meaning is unchanged.
5. Set 9:16 and check safe areas.
6. Export one MP4.
7. Watch the full export with sound.
8. Verify context, subtitles, CTA and rights.
9. Keep source/project/export local, never in Git.

Stop on unknown credential requests, unrelated model downloads or unexpected system changes. Capture last 30–50 lines of error output with private paths/tokens redacted.