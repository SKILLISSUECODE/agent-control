![SKILL ISSUE · Agent Control 1.2.0 for Windows](./cover-en.jpg)

[Español](./README.md) · **English** &nbsp; | &nbsp; Windows x64 · Free · English / Spanish interface

## Agent Control for Codex

An **AI agent** uses a model to decide the next step toward a goal, request authorized operations and review the results. **Agent Control** is the local SKILL ISSUE panel for preparing briefs, inspecting logs and configuring the Codex client. It is not the agent that performs the task.

**[Download Agent Control 1.2.0 for Windows x64](https://github.com/SKILLISSUECODE/agent-control/releases/download/v1.2.0/Agent-Control-Windows-x64-v1.2.0.zip)** · [Release and files](https://github.com/SKILLISSUECODE/agent-control/releases/tag/v1.2.0) · [SHA-256](./SHA256SUMS.txt)

| Documentation | English | Español |
|:---|:---|:---|
| Online manual | [Read on GitHub](./GUIDE-1.2.md) | [Leer en GitHub](./GUIA-1.2.md) |
| Instruction manual · 20 pages | [Open PDF](./Manual-Agent-Control-1.2-EN.pdf) | [Abrir PDF](./Manual-Agent-Control-1.2-ES.pdf) |

[![Monitor demo: 5 branches, 2 working, 1 waiting, 2 finished and a peak of 4](./monitor-en.jpg)](./monitor-en.jpg)

*Free edition with fictional data. The lead agent does not count towards the number of subagent slots.*

## Installation and reference

1. **Download the Windows ZIP** and compare it with the current [SHA-256](./SHA256SUMS.txt). GitHub’s automatic “Source code” archives do not include the executable.
2. **Extract all files** into a new folder. Read `README.txt` and the notices in `Licencias`. Keep `Agent Control.exe` next to `_internal`. Microsoft Edge is required; Python is bundled.
3. **Choose EN** in the header. In Monitor, **View guide** describes the current controls. The [instruction manual](./GUIDE-1.2.md) defines agents, subagents and models, indexes the sections and describes the effect of each setting.

If you use 1.1, export important data and close it before starting 1.2. Both versions use the same local port and data locations. For earlier versions, see Updating in the manual.

## Six Monitor views

| View | What to look for |
|:---|:---|
| **Workload** | Recorded branches, parent relationships, waits and overlapping work. A completed branch is not proof of an accepted result. |
| **Continuity** | The last input before compaction and the first input after it. Their difference is not a measure of forgotten information. |
| **Model & usage** | Profile, thread settings, request and any available server data. Cached tokens are already part of input. A dash means information is missing. |
| **PC & storage** | Windows CPU, memory, paging and free space. Pin two readings to compare them. This is **your real PC**, even after the demo. |
| **Manual limit** | Simulate, verify or review a real return to four slots. Saving requires confirmation. Quota resets never change your setting. |
| **Simulator** | Two sets of 16 tasks and 32 even limits from 2 to 64. Durations are assigned, not measured. No agents are launched. |

| Context continuity | Input and cache |
|:---:|:---:|
| [![Comparing two inputs in the demo](./continuity-en.jpg)](./continuity-en.jpg) | [![Profile, client request and input cache in the demo](./model-en.jpg)](./model-en.jpg) |

**To inspect your own work**, open **Monitor → Open logs** and select a single main JSONL file and any related branch logs together. Logs are processed locally in the tab. The app does not search for other chats. It groups only branches that can be linked to the turn. An incomplete reading is not evidence of inactivity.

The separate **Context** inspector reads a single JSONL and can compare 12 event types with a `hooks.json` file. It does not install those hooks. Optional file monitoring checks for changes every 15 seconds while the selected view is visible, where supported.

## Concurrency and dependencies

A queued task can start as soon as a slot is free. A task blocked by a dependency needs the result of another task first. The simulator lets you compare the two states without changing the Codex profile.

[![Simulated delivery timeline, dependencies and task inspector](./simulator-en.jpg)](./simulator-en.jpg)

## Preparing a task and running it are separate actions

- **Team → View prompt:** prepare and download instructions locally. If you choose to run them, you can select up to eight text specialists and an optional final review. **Organization** illustrates nine project roles; it does not list active agents.
- **Projects → Prepare context:** choose relevant notes, export them or add them to your brief. They are not inserted into future conversations automatically.
- **Activity:** inspect and download your latest Team report. A run requires a compatible, signed-in Codex client, internet access and quota. Confirming sends your project name and prepared text to Codex. The review also receives the reports. Each plan confirmation is single-use.
- **Settings:** preview drafts before saving. Codex settings are shared across projects in your Windows account. Changing the context window or concurrency limit does not unlock models, slots or quota.

| Prepare a brief | Inspect context | Review settings |
|:---:|:---:|:---:|
| [![Team with example data](./team-en.jpg)](./team-en.jpg) | [![Context inspector](./context-en.jpg)](./context-en.jpg) | [![Settings in a test profile](./settings-en.jpg)](./settings-en.jpg) |

## Verification and privacy

Open PowerShell in your download folder:

```powershell
Get-FileHash -LiteralPath '.\Agent-Control-Windows-x64-v1.2.0.zip' -Algorithm SHA256
```

Compare all 64 characters with the ZIP entry in [SHA256SUMS.txt](./SHA256SUMS.txt). If they differ, do not run the file. A checksum verifies file integrity, not the publisher's identity. This executable is not digitally signed.

The app uses a dedicated Edge profile and listens on `127.0.0.1:8792`. Local notes are not separately encrypted. Keep credentials and client data out of them. Do not paste logs into Team or attach them to issues. For screen sharing, use **Try demo**. **Recording mode** only filters what is shown in Monitor.

An independent SKILL ISSUE application distributed as a **free binary**, not an open-source release. No subscription, account, credits, paid course or private Factory installation is bundled. This is not an official OpenAI product.

[Report an issue](https://github.com/SKILLISSUECODE/agent-control/issues) · [Earlier versions](https://github.com/SKILLISSUECODE/agent-control/releases) · [Skool community](https://www.skool.com/skill-issue-6457/about) · [Campus](https://skill-issue-campus.pages.dev/) · [Instagram](https://www.instagram.com/skillissue.pro/)

[YouTube walkthrough in Spanish](https://youtu.be/59fYdRGz6BA) · The video shows a different internal edition. For the free download, follow the 1.2 guide above.
