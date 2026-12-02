# ChatGPT + CapCut skills

Four reusable video editing workflows from mAInstay Studios. Readable instructions, no scripts to run.

## Give this to your AI

> Read https://github.com/Offtheorgchart/mainstay-capcut-skills and open all four linked SKILL.md files. Check their instructions, then use them for my video work. If this environment supports skill installation, use its supported installer with this repository and the four skills/ paths. Otherwise use the files as reference instructions in this chat and say that they are not installed. Confirm the four names, tell me whether you can actually control CapCut, and start with one question about my first video. Do not edit anything yet.

The AI needs web or repository access to retrieve the files. If it cannot open GitHub, download the four files below and attach them to your project. Reference files do not necessarily carry into another chat; keep them in project sources or use your host's supported skill installation.

## The four skills

| Skill | Use it for | Read the file |
| --- | --- | --- |
| `video-story-plan` | Turn rough words into a spoken story | [SKILL.md](skills/video-story-plan/SKILL.md) · [Plain text](https://raw.githubusercontent.com/Offtheorgchart/mainstay-capcut-skills/main/skills/video-story-plan/SKILL.md) |
| `footage-match` | Match B-roll to the narrated action | [SKILL.md](skills/footage-match/SKILL.md) · [Plain text](https://raw.githubusercontent.com/Offtheorgchart/mainstay-capcut-skills/main/skills/footage-match/SKILL.md) |
| `capcut-preserve-edit` | Edit without breaking timing or animated captions | [SKILL.md](skills/capcut-preserve-edit/SKILL.md) · [Plain text](https://raw.githubusercontent.com/Offtheorgchart/mainstay-capcut-skills/main/skills/capcut-preserve-edit/SKILL.md) |
| `video-final-review` | Check the actual export and final handoff | [SKILL.md](skills/video-final-review/SKILL.md) · [Plain text](https://raw.githubusercontent.com/Offtheorgchart/mainstay-capcut-skills/main/skills/video-final-review/SKILL.md) |

## If you use a local Codex project

Place each skill folder inside your project's `.agents/skills/` directory:

```text
.agents/skills/
  video-story-plan/SKILL.md
  footage-match/SKILL.md
  capcut-preserve-edit/SKILL.md
  video-final-review/SKILL.md
```

Or ask the supported skill installer to retrieve the four `skills/<name>` folders from this repository. Verify that the skill names appear before relying on automatic discovery.

## Try it

- **Story:** "Use video-story-plan. My point is [point], my audience is [audience], and my rough words are [words]. Give me one spoken draft."
- **Picture:** "Use footage-match. Match these clips to my narration. Flag anything you cannot inspect."
- **Edit:** "Use capcut-preserve-edit. Move only [selected captions]. Preserve the template, animation and word timing. Back up first."
- **Review:** "Use video-final-review. Check the actual export and tell me what you watched, heard or could not verify."

## Before editing

Skills provide instructions. They do not grant file access or control of CapCut. Direct editing requires a compatible tool-enabled setup and app permissions. Confirm access with a read-only inspection, then test one change on a disposable project with a recoverable backup.

These workflows have been reviewed as instructions. Compatibility with your device, editor version and assistant tools still requires a real trial.

[Official skill setup](https://learn.chatgpt.com/docs/build-skills) · [Computer Use setup](https://learn.chatgpt.com/docs/computer-use)
