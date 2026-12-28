# SKILL ISSUE · Agent Control 1.2.0

Free edition for Windows x64 · [Guía en español](./GUIA-1.2.md) · [Official download on GitHub](https://github.com/SKILLISSUECODE/agent-control/releases/tag/v1.2.0)

**When does it help to split work among more agents?** Try **Monitor → Simulator**. It works without an account and uses no quota. You can leave your private conversations closed. If you have a task in mind, start with **Team**. You can review and download your instructions before deciding whether to send them to Codex.

SKILL ISSUE develops this app independently. It is not an official OpenAI product. The download includes the free panel for Codex, not the Codex client, an account, models, credits, other panels or the paid course. You don't need to join a community to try the examples.

## 1. Download, verify and open the app

1. Download `Agent-Control-Windows-x64-v1.2.0.zip` from the **v1.2.0** release. GitHub's *Source code* archives do not contain the Windows app.
2. Find the line for that ZIP in `SHA256SUMS.txt`. Open PowerShell in your download folder and run:

   ```powershell
   (Get-FileHash -LiteralPath '.\Agent-Control-Windows-x64-v1.2.0.zip' -Algorithm SHA256).Hash
   ```

3. Compare all 64 characters of the hash, ignoring letter case. If the hashes differ, **do not run the file**. Matching hashes let you compare files but do not prove the publisher's identity. The executable is unsigned. Keep Windows security protections enabled.
4. Choose **Extract All** and use a new folder. Don't run the app from inside the ZIP. Read `README.txt` and the terms in `Licencias`, including Microsoft's additional conditions in `Python-3.14.8.txt`. If you don't accept those terms, don't use the package.
5. Open `Agent Control.exe` with `_internal` and `Licencias` alongside it. You do not need to install Python. The panel uses Microsoft Edge with a separate profile and listens on `127.0.0.1:8792` by default.
6. Select **EN** or **ES** in the header before you type. Switching languages reloads the panel and may discard unsaved text.

**Upgrading from 1.1?** Download your Activity report, export any important notes and close the old version first. Version 1.2 uses the same locations for projects, the window profile and undo records, and the same port. Don't copy the old `_internal` folder over the new one.

**Coming from 1.0?** Keep that copy to access your data. In its **Proyectos** section, select your notes and use **Preparar contexto → Descargar .md** (prepare context and download the selection). Free edition 1.2 doesn't automatically import your 1.0 notes or teams. Markdown preserves the text but won't restore the database. Use 1.0 to undo changes you made with it. Both versions can change the same Codex configuration.

## 2. First exercise: compare two ways to divide the work

1. Open **Monitor → Workload → Try demo**. The fictional example has five branches, but only four overlap at the peak. Switch to **Continuity** and compare the bars: 106,000 input tokens before compaction and 28,400 after. No agents have started.
2. In **Simulator**, choose **Deliver an app**. Try the **4**, **8** and **16** buttons. Select **Go to peak** and choose a task to see which other tasks it depends on.
3. Switch to **16 independent reviews** and repeat. The selector offers **32 even limits, from 2 to 64**. Compare total time and the peak number of tasks running at once:

| Simulated slots | Deliver an app | 16 independent reviews |
| --- | --- | --- |
| 4 | 30 min · peak 4 | 33 min · peak 4 |
| 8 | 28 min · peak 7 | 19 min · peak 8 |
| 16 | 28 min · peak 7 | 10 min · peak 16 |
| 64 | 28 min · peak 7 | 10 min · peak 16 |

**What to check:** increasing the limit from 8 to 16 doesn't shorten the app project. A task waiting for another task's output cannot start, even with slots to spare. The reviews can start together, but 16 slots already accommodate them all. The times are fictional. They don't predict your PC's performance, the cost of a run or the quality of Codex's work.

You can stop here. Return to **Workload → Clear** to remove the sample. Simulating a limit doesn't save it to Codex.

## 3. Monitor: choose a view and read your logs

Select **View guide** in any of the six views for three steps in your chosen language. You can read them before choosing a file. The demo and simulator do not open personal logs.

| View | What you can check |
| --- | --- |
| **Workload** | Which branches of work appear in the sample and what the log says about their status. A missing end event doesn't prove that a branch is still running. |
| **Continuity** | How input changed around a compaction marker. Compare the before and after bars. An estimate, when available, is a separate reference. |
| **Model & usage** | The model and input, output and cached token counts reported in the log. Cached tokens are part of the input: don't add them again. A partial reading is not an account balance. |
| **PC & storage** | Local Windows measurements you request on your PC. They show system-wide usage, not the share attributable to each agent. They aren't sent to Codex. |
| **Manual limit** | The configured limit for subagents in a chat, not how many are working. Returning to 4 requires reviewing and confirming a real change. Use **Settings** for any other value. |
| **Simulator** | How dependencies and available slots affect two fictional cases, regardless of which logs you open. |

### Read once or follow a file

1. Open `%USERPROFILE%\.codex\sessions` in File Explorer. If you set `CODEX_HOME`, open the `sessions` folder inside it. Look for the year, month and day of the conversation. Use uncompressed `.jsonl` files.
2. In **Monitor → Workload → Open logs**, select exactly one main log with a `session_meta` header and, to include subagents, up to 64 child logs in the same selection. The reader checks the headers and how each branch relates to the main turn. A shared date or folder is not enough. For a nested branch, include its intermediate parent as well. Avoid duplicate copies.
3. Switch between **Workload**, **Continuity** and **Model & usage** to examine the same sample. Besides checking the header, the reader analyzes at most the last **16 MiB of the main log** and **512 KiB per child log**. Earlier events may fall outside this range. If a link to a child cannot be verified, its activity is excluded from the group.
4. To follow a single main log, select **Monitor file** if available. Choose the file and keep one of those three views visible. The reader checks it every **15 seconds**. Switching to any other Monitor view stops file monitoring. If the option isn't available, reopen the log for a fresh reading.
5. **Stop monitoring** keeps the last reading. **Clear** or leaving Monitor removes the log sample without deleting the original file. Stopping the reader doesn't stop the conversation. You can't direct, launch or cancel chats from Monitor.

For screen sharing, the fictional demo is the safest choice. **Recording mode** reduces what Monitor displays. It doesn't record a video or protect other tabs, windows or the file picker. Check what's visible before sharing.

### Interpret the results

- **Workload:** the peak counts tasks that overlapped. Four branches completed one after another don't count as four running at once. Choose a branch to check its last signal. A wait doesn't prove the branch failed.
- **Model & usage:** distinguish the saved profile, thread settings, client request and what the server reports. If the server doesn't identify the model, leave it unconfirmed. Neither the selected profile nor response speed proves which model answered. In the demo's latest request, the 31,220 cached tokens are already part of the 45,330 input tokens. Output is 356 tokens.
- **PC & storage:** with the first reading on screen, select **Mark start**, wait at least 2 seconds, select **Refresh**, then **Mark end**. Average CPU usage requires two samples. You can compare available RAM and free disk space. **Every 15 s** toggles automatic sampling while this view is visible. The panel keeps up to 48 samples in memory while it runs. These are measurements of your actual PC, even if you previously tried a fictional log.

## 4. Context: check a specific compaction

When Codex summarizes part of a conversation to carry on working, it may leave a compaction marker in the log. **Context** lets you examine a single file in more detail. It has its own file selection, independent of Monitor.

1. Choose **Try demo** or **Open JSONL**. In **Latest input**, compare the input for one request to the window reported in the log. In the demo, 68,400 out of 120,000 tokens is **57%**. The estimated remaining space is not your remaining quota.
2. In **Compactions**, choose a marker. The demo shows **106,000 before**, an **estimate of 32,000** and **28,400 after**. The change is 28,400 − 106,000 = **−77,600 tokens**. It compares the last input before the marker to the first distinct measurement afterwards, not to the estimate.
3. A dash means a value is missing, not zero. A drop without an explicit marker doesn't prove a compaction occurred. The change doesn't measure lost information or actual savings. To check whether a decision carried over, look for it in the result.

This view also reads up to the last **16 MiB**. Where available, **Monitor file** checks for changes every 15 seconds while the view is visible. **Stop monitoring** keeps the last reading. **Clear** or leaving Context removes it.

**Codex events** is optional. With a log open, choose **Check hooks.json** and select your file, up to **512 KiB**, to compare 12 event types. “Declared” means an entry exists in the file, not that it has permission to run. A recorded event doesn't prove the action succeeded, either. The inspector doesn't install, authorize or run these hooks.

## 5. Team: explain what you need without sending it

Open **Team → Use example**. The fictional Estudio Contraluz brief selects Sales, Content and Quality. Choose **View prompt → Download TXT** and open the text. Check that it distinguishes ten slots in total from the number still available. You don't need an account to prepare, copy or download the prompt.

For your own task, write in **Goal and context** as you would to a colleague. Say what you need, which facts are reliable, what to avoid and how you'll check the result. There's no required template. For example:

> Review these instructions for someone opening the app for the first time. Use only the text I provide. Put the steps in order, identify the first one a reader can't complete and explain what's missing. Don't invent buttons or assume the app is installed.

If you spot a mistake later, a one-sentence correction can be enough: “The reader already downloaded the ZIP. Start by checking it and keep the rest of the steps.” Include that correction in the brief before running it again: Team sessions are independent.

- **Add text** inserts the contents of a TXT, Markdown, CSV or JSON file up to 32 KB. The complete brief can contain up to 8,000 characters. The project name is a label, not a folder the agents will open.
- **Suggest** proposes roles based on your goal. Of the eight available, choose only those that add a distinct perspective. **Save team** stores the roles, models, limits and review settings in the local profile, not the brief. Retrieve them in **My teams**.
- **Organization** is an illustrated map of nine project roles. Try **Audit websites** and select a role to see what it does. Viewing the map doesn't install agents or run tasks. The eight Team roles analyze text; they don't edit your folders or publish changes.

## 6. Projects: carry a decision into your next brief

1. Create or open a project. Save two separate entries: **Knowledge** → “Capacity: ten sessions” and **Next step** → “Check the calendar to confirm availability.” The source is an optional text reference.
2. If you choose **Decision**, the proposal stays pending. Use **Approve decision → Confirm approval** before you can select it. Restore an archived entry first if you need it.
3. Select the active entries you need and choose **Prepare context**. Review the text. You can **Copy**, **Download .md** or **Add to brief**. The last option takes your selection into Team without starting a session.
4. Check that the brief is for the same project and doesn't repeat information. If the panel rejects a selection because of a different name, duplicate text or length, review the existing brief before adding more.

Other conversations don't automatically receive your notes. To resume work in a different chat, share just the excerpt you've reviewed.

## 7. Run the team and retrieve reports

Plan confirmations are single-use and expire after five minutes. Review the run again if the confirmation expires. If the connection dropped while confirming, check **Activity** first to avoid starting a second batch by mistake.

This step is optional. You need a compatible local client (`codex.exe` on your `PATH` or in your local Codex installation), a signed-in session, an internet connection and available quota. Reopen Agent Control after setting up the client.

| Team control | What it limits |
| --- | --- |
| **Parallel sessions** | From 1 to 8 at a time, never more than the number of specialists you selected. |
| **Cross-review** | Adds a final session if all specialist reports are ready and the budget allows it. |
| **Models and budget → Session limit** | From 1 to 9 overall, including the review. Choose an available model per role or leave selection on automatic. |
| **Token threshold** | Stops new sessions from starting once reported usage reaches the threshold. Active sessions can exceed it. With a threshold set, missing usage data may cause pending sessions to be skipped. |

With three specialists, cross-review and two parallel sessions, the plan calls for **four sessions in total**, not four at once.

1. Select **Review run** and check the project, text, roles and budget. If all you wanted was a preview, close the dialog.
2. **Start team** confirms sending the project name and the text you provided to Codex. The review also receives the reports. Sessions can use your quota.
3. In **Activity**, check results from this panel's latest run. To interrupt it, select **Stop → Stop now**. This stops active and queued tasks but doesn't undo usage already incurred.
4. Choose **Download report** before closing the panel or starting another run. Open the Markdown file and distinguish complete reports from skipped or failed ones. If a result is missing, check why before submitting the brief again.

## 8. Settings: compare, save and undo

**The subagent limit per conversation is separate from the Team session count.** The lead agent doesn't count towards this limit. A limit of 8 means up to 8 subagents. Codex can use fewer, and your quota stays the same. Existing chats may retain a different limit.

1. Open **Settings** and check the saved value. To try a change, pick a different limit. Shortcuts prepare a draft. **Auto** leaves the choice to the client; **Base** proposes 4. A high setting can increase memory and quota usage.
2. Select **Preview changes** and compare the old and proposed values. Check for additional model or context edits. To leave without applying anything, close the preview and select **Discard**.
3. Only confirm **Save to Codex** if you intend to change the shared Codex configuration for your Windows account. This can affect other projects.
4. **Verify in Codex** checks what the local client reads in an empty folder without starting a conversation. It doesn't prove what an existing chat uses. If necessary, restart Codex and check a new session.
5. To revert the last compatible save, discard pending edits and select **Undo save → Restore settings**. If the configuration or catalog has changed, the restore may be canceled. Choose **Reload** and review the current state. Don't overwrite other changes blindly.

**Two different controls in Monitor → Manual limit.** **Simulate 16 → 4** only changes the example number. To change the actual limit, check for unfinished work first and resolve any draft in Settings. If the saved value isn't 4 and the reading allows changes, select **Review return to 4 → Save limit only**. This doesn't change the context window or Team sessions. You can undo it in Settings.

**Models and context.** The window is context capacity, not a token allowance. A global window must be compatible with the models and can prevent editing individual windows. Changing the name or window doesn't unlock a model. With a custom catalog, **Sync cache** lets you review changes in the local cache. **Restore catalog** is not the same as undoing your last save. Check the preview before confirming.

## 9. Where your data goes

| Data | Location or scope |
| --- | --- |
| Projects and notes | `%LOCALAPPDATA%\SkillIssueAgentControl\Free\projects.sqlite3`, with no app-level encryption. Archiving doesn't delete the data. |
| Teams, shortcuts and language | The panel's Edge profile at `%LOCALAPPDATA%\SkillIssueAgentControl\Free\Window`. |
| Configuration and undo | By default, `%USERPROFILE%\.codex\config.toml` and `%USERPROFILE%\.codex\agent-control-free`. If you use `CODEX_HOME`, look for both there. |
| Context and Monitor logs | Analyzed locally. Opening them doesn't attach them to a brief, save them in Projects or send them to the model. |
| Downloads and clipboard | Exported text, notes and reports are separate copies. Clearing a reading doesn't remove them. |

Leave credentials and personal information out of names, notes and tasks. A log can contain private conversations even if you see only metrics on screen. Don't paste it into Team or attach it to an issue.

## 10. Troubleshooting

| Symptom | What to try |
| --- | --- |
| A file is missing or the window won't open | Extract the whole ZIP to a new folder. Check Microsoft Edge and whether another instance of Agent Control is already using port 8792. |
| Branches, model or compactions are missing | Try the demo. Check the date and main log. The sample may be partial or lack the signals you need. |
| A file isn't updating | Make the view visible, wait 15 seconds and select the file again if it moved. A one-time reading doesn't update on its own. |
| You can't start a run or a model is missing | Check the client, sign-in and quota. Open the Codex model list to refresh the cache and reopen the panel. You can still use **View prompt**. |
| The review is missing | Check whether every specialist finished, the threshold was reached or usage data is missing. Export what you have before retrying. |
| You can't undo a change | Discard unsaved edits, reload settings and check that you're using the same profile and Codex folder. Only a compatible state can be restored. |

If you need to [report an issue on GitHub](https://github.com/SKILLISSUECODE/agent-control/issues), include your Windows version, Agent Control 1.2.0, interface language, steps, expected result and actual result. Try reproducing it with the fictional demo. Leave out logs, configuration files and screenshots with private data.
