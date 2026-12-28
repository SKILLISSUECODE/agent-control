# Agent Control 1.2.0 · Instruction manual

Reference for the concepts, features and controls in the free Windows x64 edition.

[Español](./GUIA-1.2.md) · [PDF manual](https://github.com/SKILLISSUECODE/agent-control/releases/download/v1.2.0/Manual-Agent-Control-1.2-EN.pdf) · [Official download](https://github.com/SKILLISSUECODE/agent-control/releases/tag/v1.2.0)

## Contents

1. [AI agent](#ac-01)
2. [Agent Control and Codex](#ac-02)
3. [Installation and startup](#ac-03)
4. [Team and Organization](#ac-04)
5. [Projects and notes](#ac-05)
6. [Context and tokens](#ac-06)
7. [Events and hooks](#ac-07)
8. [Monitor: reading logs](#ac-08)
9. [Workload](#ac-09)
10. [Continuity](#ac-10)
11. [Model & usage](#ac-11)
12. [PC & storage](#ac-12)
13. [Manual limit](#ac-13)
14. [Simulator](#ac-14)
15. [Runs and Activity](#ac-15)
16. [Concurrency settings](#ac-16)
17. [Models and global window](#ac-17)
18. [Data and troubleshooting](#ac-18)

<a id="ac-01"></a>

## 01. AI agent

An AI agent is a system that uses a model to decide which steps to take toward a goal. It can request actions, observe the results and adjust its next step.

**Goal → Decision → Permitted action → Result**

### 01.1 Language model

The model processes instructions and the available context. It generates text or proposes an action. The model alone has no access to the computer, accounts or files.

### 01.2 Runtime

The runtime sends the input to the model, interprets its response and checks permissions. It can perform an action only if the required tool is available and the operation is authorized.

### 01.3 Tools

Tools are functions the runtime makes available to the agent. They return data, a result or an error. Being able to propose an action is different from being allowed to carry it out.

### 01.4 Agent loop

The runtime includes the result in the context, the information given to the model in the next step. The agent can continue, correct a failure, request information or finish. A final response does not guarantee that an external operation succeeded.

> **Key distinction.** The model generates a response. The agent uses that response to decide whether to act, check the result or finish.


<a id="ac-02"></a>

## 02. Agent Control and Codex

Codex is OpenAI’s coding agent. Its client starts sessions. Agent Control is the local SKILL ISSUE panel for preparing briefs, inspecting logs and configuring the client. It is neither the agent nor the model.

**Request → Lead agent → Subagents → Integration**

### 02.1 Lead agent

The lead agent receives the user request, keeps track of the objective and decides whether to delegate. It combines results and responds. It may complete the task without starting any subagents.

### 02.2 Subagent and branch

A subagent is an agent assigned part of the task by the lead agent. Its branch has its own working context. It receives what the system passes to it; it does not automatically share every change to the main thread.

### 02.3 Orchestration

Orchestration is the coordination of work: splitting tasks, handling dependencies, collecting results and checking the output. It is a function, not another model. Information returns through messages or shared results.

### 02.4 Role and session

A role defines a specialty and its instructions. A session is a work instance with its own state. Available roles and a configured concurrency limit do not mean work is in progress.

> **Two separate systems.** Team runs independent text analysis sessions. Monitor reads Codex logs; it does not control branches in an open chat.


<a id="ac-03"></a>

## 03. Installation and startup

Free edition 1.2.0 runs on Windows x64. It uses a dedicated Microsoft Edge profile and a local server. Python is bundled, but a Codex client, account and credits are not included.

### 03.1 Windows download

On the GitHub release page, download Agent-Control-Windows-x64-v1.2.0.zip. The automatic “Source code” archives do not include the executable. The footer link opens the project release page.

### 03.2 File verification

In PowerShell, use Get-FileHash on the ZIP with the SHA256 algorithm. Compare all 64 characters of the result with the ZIP entry in SHA256SUMS.txt. If they differ, do not run the file. The executable is unsigned.

### 03.3 Extraction and launch

Select **Extract all** and choose a new folder. Read README.txt and the notices in Licencias. Keep Agent Control.exe alongside _internal and Licencias. Double-click the executable. The panel listens on 127.0.0.1:8792.

### 03.4 Language and navigation

Select **ES** or **EN** before typing. Switching languages reloads the window and can discard unsaved text. The top tabs switch sections. **How it works** opens general help.

### 03.5 Updating

Close the previous version before starting the new one. Version 1.2 uses the same data locations and port as 1.1. Version 1.0 stores its data separately; export any required notes from that installation.

> **Run requirement.** To start Team sessions, install a compatible Codex client, sign in and check connectivity and available quota.


<a id="ac-04"></a>

## 04. Team and Organization

Team prepares the text you provide for analysis. Each specialist works in a separate Codex session. Organization maps roles and working relationships. Opening the map does not create or install agents.

### 04.1 Project and brief

**Project** is an optional label of up to 120 characters, not a folder. **Goal and context** contains the required result, facts and constraints. This field accepts 8,000 characters including any inserted text.

### 04.2 Prompt and files

A prompt is the instruction sent to the model. **Add text** inserts the contents of a TXT, Markdown, CSV or JSON file up to 32,000 bytes. **View prompt** lets you inspect, copy or download the text without running it.

### 04.3 Specialists and selection

Choose from Strategy, Web, Design, Sales, Automation, Community, Quality and Content. Presets group roles. **Suggest** uses keywords in the brief without calling an AI model.

### 04.4 Save team and My teams

**Save team** stores roles, models and limits in the local browser, not the brief itself. Assign a name of up to 60 characters. **My teams** lets you retrieve or delete saved selections.

### 04.5 Organization

The map groups nine roles under Development, Business and Audit. Select a role to read its responsibilities. Filters highlight relationships without changing the selected team.

> **What the controls do.** Viewing a prompt does not send the text. **Review run** opens a confirmation. Only **Start team** starts the sessions.


<a id="ac-05"></a>

## 05. Projects and notes

A project is a local collection of entries that can be selected to prepare context for another brief. Saving a note does not add it to Codex chats.

### 05.1 Create, open and refresh

Enter a unique name of up to 120 characters in **New project** and select **Create**. **Open project** changes the active project. **Refresh** reloads saved data and clears the entry selection.

### 05.2 Entry types

**Knowledge** stores reference information. **Evidence** records a check or source. **Next step** describes outstanding work. **Decision** records a proposal that needs approval before use.

### 05.3 Saving and approval

Text accepts 4,000 characters and the optional source 240. Select **Save entry** or, for a decision, **Save proposal**. Select **Approve decision** and then **Confirm approval** to make the decision selectable.

### 05.4 Prepare context

Select only current entries and choose **Prepare context**. Review the result. **Copy** sends it to the clipboard. **Download .md** creates a Markdown file. **Add to brief** transfers it to Team without starting sessions.

### 05.5 Archiving and recovery

**Archive** removes an entry from the active set without deleting it. Open **Archived** and select **Restore** to use it again. The limit of 250 entries per project includes archived entries.

> **Export scope.** A Markdown file contains the selected text. It is not a database backup and does not restore projects from another installation.


<a id="ac-06"></a>

## 06. Context and tokens

Context is the information the model receives to generate a response. The context window limits how many tokens the input and response can use together. The client may reserve part of that capacity for output.

### 06.1 Token

A unit of text or data processed by a model. It may represent a word, part of a word or punctuation. Character length alone does not determine the exact token count.

### 06.2 Input, cache and output

Input is the information sent in a request. Cached tokens are the portion of input that was reused. They are already included in total input. Output counts the tokens generated in response to that request.

### 06.3 Open JSONL

The **Context** tab reads a local file with one JSON record per line. Select **Open JSONL** and choose the file. The reader inspects up to the last 16 MiB. This selection is independent of Monitor.

### 06.4 Latest input and headroom

Compare the latest recorded input with the window reported in the file. The percentage uses that window as its reference. Headroom is a theoretical difference, not remaining account quota.

### 06.5 History and compactions

Compaction reduces context to continue working. The reader retains up to 64 inputs and 100 compaction markers. The chart plots up to 12 inputs. Select a marker to compare readings on either side.

> **Independent windows.** A branch may compact its context at a different time from the lead agent. Their capacities do not combine into one window.


<a id="ac-07"></a>

## 07. Events and hooks

An event is a signal recorded at a stage of work. A hook is an action configured to respond to an event. Agent Control compares declarations and signals; it does not install or run the hooks.

### 07.1 Check hooks.json

In **Context**, open the JSONL first. Then select **Check hooks.json** and choose the configuration file, up to 512 KiB. Select the configuration again after replacing the log.

### 07.2 Declared, records and last signal

**Declared** means a definition was found in the selected file. **Records** counts recognized signals. **Last signal** is the most recent available time. A dash indicates missing information.

### 07.3 Session and submission

**SessionStart** marks a session start or supported resumption. **UserPromptSubmit** corresponds to a submitted instruction. **Stop** signals the end of a response and **Interrupt** an interruption.

### 07.4 Model and tools

**PreModelRequest** and **PostModelRequest** correspond to the periods before and after a model request. **PreToolUse** and **PostToolUse** correspond to the use of a tool.

### 07.5 Branches and compaction

**SubagentStart** and **SubagentStop** identify the start and stop signal of a branch. **PreCompact** and **PostCompact** delimit compaction when both signals are available.

> **Declaration and execution.** A declaration does not prove permission or execution. A later signal does not certify that the result was correct.


<a id="ac-08"></a>

## 08. Monitor: reading logs

Monitor has six views. Workload, Continuity and Model & usage share the selected logs. PC & storage shows Windows resource usage, Manual limit reads the profile and Simulator calculates a separate schedule.

### 08.1 Open logs

Select one main JSONL and up to 64 branch logs in the same operation. Find them under %USERPROFILE%\.codex\sessions or the sessions folder in CODEX_HOME. Files are organized by date.

### 08.2 Session identification

The session_meta header identifies the thread. The reader checks its relationship to the main turn. When selecting files, include the logs for intermediate branches too. Logs without a verified relationship are not attributed to the group.

### 08.3 Partial reading

Workload and Model & usage inspect up to the last 16 MiB and 12,000 lines of the main log; each child is limited to 512 KiB and 4,096 lines. Records are limited to 256 KiB per line. A signal may fall outside the reading.

### 08.4 Monitor file and stop monitoring

Where supported, select one main log to read it every 15 seconds while the view is visible. Switching views stops monitoring. **Stop monitoring** preserves the last reading without interrupting Codex.

### 08.5 Clear and recording mode

**Clear** or leaving Monitor removes the log reading from the tab, not from disk. **Recording mode** hides selected Monitor fields. It does not record video or protect other windows or the file picker.

> **View guide.** This button opens instructions for the selected view. It does not change settings or start AI sessions.


<a id="ac-09"></a>

## 09. Workload

A branch represents work delegated to a subagent. Workload reconstructs observed activity from signals in the latest identifiable turn in the selected logs.

### 09.1 Lead agent and observed branches

The main row identifies the coordinating agent. Each child row shows the latest identified task in that branch. The branch count records what was found, not how many tasks ran simultaneously.

### 09.2 Working and waiting

**Working** indicates a recent work signal. **Waiting** indicates a recorded wait. Both states require a signal within 120 seconds of the reading. They do not prove continuous model activity.

### 09.3 Finished, interrupted and unconfirmed

**Finished** means an end event was found. **Interrupted** identifies a recorded cancellation or failure. **Unconfirmed** means there is not enough recent or reliable information to determine the state.

### 09.4 Timeline and inspector

Select a row to inspect the delegating agent, start, last signal and recorded end. The inspector identifies a branch being waited on only when the log contains an explicit, valid reference.

### 09.5 Peak overlap and reference limit

Peak overlap is the largest number of concurrent child tasks in the observed interval. The limit is a capacity setting. A peak may have been recorded under a previous configuration.

> **Interpretation.** The peak excludes the lead agent and does not prove simultaneous inferences. Runs started from Team are tracked in Activity.


<a id="ac-10"></a>

## 10. Continuity

Compaction reduces the context the system needs to retain to continue working. It may preserve a summary and recent information. It does not mean the chat was deleted or a different task started.

**Prior input → Compaction → Next input → Continuation**

### 10.1 Transition selector

Select a marker in the main log. The reader requires an explicit compaction signal. A lower token count alone is not treated as a transition.

### 10.2 Before and after

**Before** is the last input recorded before the marker. **After** is the first distinct reading that follows it. The bars use the larger available input as their scale.

### 10.3 Estimate and change

The estimate is an intermediate value, not the measured input after compaction. Change equals the later input minus the earlier input. If either measurement is missing, the difference is unavailable.

### 10.4 Context loss

Context loss occurs when needed information is no longer available or is used incorrectly as work continues. To check for it, compare the current instruction, corrections and work state with the delivered result.

> **Measurement limit.** The change in tokens does not measure loss of meaning, summary length or money saved.


<a id="ac-11"></a>

## 11. Model & usage

This view separates local configuration from data in the log. Profile, thread and request information may refer to different points in time.

### 11.1 Saved profile

Shows model, context window, effort and service speed when available in local settings. Effort is the requested reasoning level. Speed is a separate service setting.

### 11.2 Thread and turn

The thread is the conversation. A turn is the work associated with one request. Compare thread settings with the latest turn context. A difference in effort does not prove a model change.

### 11.3 Request and server

The request shows the model identifier recorded by the client. The Free reader cannot certify which model the server ran or rule out a reroute. Response speed does not identify a model.

### 11.4 Request tokens

Read total input, the cached portion and output. Adding input and output does not require adding cached tokens again. A thread counter without a matching request may repeat a previous reading.

### 11.5 Timing and capacity

Latency refers to an individual request. Turn duration covers the recorded work as a whole. Time to first token measures the initial wait. The observed window is capacity, not cumulative usage.

> **Quota and billing.** The Free edition does not confirm the account balance or billed amount. A missing reading does not mean the quota has run out.


<a id="ac-12"></a>

## 12. PC & storage

This view takes actual Windows measurements. They describe the entire computer, not one agent, conversation or process.

### 12.1 Free space and chart

Select a fixed drive. The chart shows its available space readings and the interval's extremes. Each point represents a measurement. Spacing between points does not represent elapsed time.

### 12.2 CPU, RAM and paging

CPU shows average processor use between readings. Available RAM is physical memory Windows can allocate. Paging distinguishes space in use from disk space allocated for that purpose.

### 12.3 Compare a batch

Select **Mark start**. Wait at least two seconds and select **Refresh**. After the second reading, select **Mark end**. The start and end buttons pin the latest available sample; they do not force a new measurement.

### 12.4 Interval and history

**Start** and **End** select two samples. **Latest pair** restores the most recent pair. **Every 15 s** starts or stops sampling while the view is visible. The server keeps up to 48 readings in memory.

### 12.5 Size by source

Logical size is file length. Allocated size is space reserved on disk. The panel checks metadata for its local data, Codex indexes and interface files without traversing subfolders.

> **Scope.** Up to 96 entries and 32 direct files per source are inspected. A change does not identify its cause. No files are deleted.


<a id="ac-13"></a>

## 13. Manual limit

Concurrency is the number of tasks that can be in progress at once. The subagent limit sets a maximum per conversation. The lead agent is counted separately.

### 13.1 Saved and base setting

**Saved** is the limit written to the configuration. **Auto** leaves the choice to the client. The Agent Control base setting is four subagents. A dash means no numeric reading was available.

### 13.2 Global window

Shows the globally configured context capacity. Increasing the number of subagents does not extend the lead agent's window. The limit does not require all available slots to be used.

### 13.3 Verify in Codex

Request a fresh reading from the local client and compare it with the saved value. Verification does not start a conversation or establish which limit an already open thread retained.

### 13.4 Review return to 4

When the limit differs from four and is editable, resolve any pending drafts. Select **Review return to 4**. Check the difference and confirm with **Save limit only** to apply it to your Windows profile.

### 13.5 Other limits and undo

**Open Settings** lets you choose another capacity or undo the last compatible save. Simulation controls do not write to the configuration. Quota resets do not change the limit.

> **Effect of saving.** Returning to four does not change the model, hooks, context or Team. It does not cancel tasks. Review pending work before saving.


<a id="ac-14"></a>

## 14. Simulator

The simulator schedules tasks with predefined durations and dependencies. It runs locally. It does not start sessions, use quota or measure actual Codex speed.

### 14.1 Workload and simulated limit

**Workload** selects the task set. **Simulated limit** sets the number of available slots. The selector offers even numbers from 2 to 64, with shortcuts to 4, 8 and 16. It does not change the saved limit.

### 14.2 Work minute

Move the time slider to inspect each task. **Start** displays the beginning of the plan. **Go to peak** moves to the first point of maximum activity. **End** shows the completed plan.

### 14.3 Task states

**Running** means a task occupies a slot. **Queued** means it is ready but no slot is free. An unmet dependency prevents a task from starting even when slots are available. **Done** means its assigned duration has elapsed.

### 14.4 Task inspector

Select a row to inspect the owner, prerequisites, execution interval, acceptance criterion and expected evidence. The criterion defines the condition the result must satisfy.

### 14.5 Total time and peak

Total time runs from the start to the last delivery. Overlapping intervals are not added together. The peak is the highest number of simultaneous tasks in the plan. The table compares both measures across limits.

> **Interpretation.** The calculation excludes actual latency, tool saturation and coordination costs. It does not recommend an automatic setting.


<a id="ac-15"></a>

## 15. Runs and Activity

A Team run is a batch of Codex sessions that analyze the supplied text. Activity shows the status and results of the latest batch on this server.

### 15.1 Parallel sessions

In **Team**, choose one to eight concurrent sessions. Actual concurrency cannot exceed the number of selected specialists. When a slot becomes available, another pending session may start.

### 15.2 Models and budget

Select a model for each role or keep automatic assignment. **Session limit** allows one to nine sessions in total. If the plan exceeds that limit, the panel blocks both the prompt preview and the run.

### 15.3 Cross-review and token threshold

Cross-review adds a final session if all reports are available. With a threshold set, reaching it or missing usage data may prevent new launches. Sessions already running can exceed the threshold.

### 15.4 Review run and start team

Check the budget before opening the confirmation. Review the text, roles and planned sessions. **Start team** sends the project name and the brief to Codex. The review also receives the reports. Confirmation is single-use and expires after five minutes.

### 15.5 Stop and download report

In **Activity**, select **Stop** and confirm with **Stop now** to interrupt the batch. **Download report** saves the available text in Markdown, even if incomplete. Export it before closing or starting another run.

> **Account usage.** Interrupting a run does not restore used quota. If the connection drops, check Activity before confirming another submission.


<a id="ac-16"></a>

## 16. Concurrency settings

Settings lets you prepare, review and save changes to Codex configuration for your Windows account. The panel draft, the saved file and an open chat's settings can differ.

### 16.1 Global configuration

Inspect the saved model, subagent limit, configured context and estimated usable capacity. **Reload** reads the files again. Review pending changes before replacing your draft.

### 16.2 Manual boost

**Base** proposes 4 slots, **Boost +2** proposes 6 and **Boost +4** proposes 8. The list offers even numbers from 2 to 64. The manual field accepts other positive integers. Leave it blank for **Auto**. The client may allow fewer slots.

### 16.3 Parallelism and context

Daily, Project and Audit combine a limit and a window. **My settings** saves that pair under a local name of up to 50 characters. Selecting a shortcut prepares a draft without applying it.

### 16.4 Preview and save

Select **Preview changes** or press Ctrl+S and inspect every difference. **Save to Codex** applies the draft. If the review expires or the file changes, reload it and create a new preview.

### 16.5 Discard and undo

**Discard** drops the draft. To reverse the last compatible save, discard pending edits, select **Undo save** and confirm **Restore settings**. Restoration is canceled if the current state no longer matches.

> **Scope of the change.** Saving may affect other projects. The per-conversation limit does not replace the Team session budget.


<a id="ac-17"></a>

## 17. Models and global window

The catalog is the list of models known to the Codex client. The panel shows their limits and lets you prepare local settings. Service availability still depends on the account.

### 17.1 Models and display name

Use the search field or Ctrl+F in Settings. **Show hidden models** expands the list. Selecting a model displays its identifier and properties; it does not activate it in a chat. The display name is a label.

### 17.2 Context window

Context size is expressed in tokens. The suffix K denotes thousands. The maximum comes from the catalog. Usable capacity is estimated only when the catalog provides a valid percentage. Reserved capacity may vary.

### 17.3 Context window for all models

A global value must be compatible with all included models, including hidden ones. Individual windows cannot be edited while it is active. To edit one, remove the global limit first and review the change.

### 17.4 Sync cache

Compares the custom catalog against recent client data. It can add or remove models and reduce windows that exceed current maxima. Inspect the preview before confirming.

### 17.5 Reset model and restore catalog

**Reset model** restores the selected model's values in the draft. **Restore catalog** proposes a return to the automatic catalog. Neither action is equivalent to undoing the last save.

> **Capacity and permissions.** Changing the window does not grant model access or increase quota. The panel preserves the configured compaction threshold.


<a id="ac-18"></a>

## 18. Data and troubleshooting

The app stores local projects and preferences separately from Codex settings. Logs selected in Context and Monitor are not included in the Team brief.

### 18.1 Projects and preferences

Notes are stored without separate encryption at %LOCALAPPDATA%\SkillIssueAgentControl\Free\projects.sqlite3. The window profile is in the Window subfolder. Language, teams and shortcuts depend on that local profile.

### 18.2 Configuration and rollback

The default directory is %USERPROFILE%\.codex. The config.toml file holds settings and agent-control-free stores rollback data. When CODEX_HOME is set, the panel uses that location.

### 18.3 Window does not open

Check that the entire folder was extracted, Microsoft Edge is installed and local port 8792 is not occupied by another instance. Do not mix files from different versions.

### 18.4 Missing or stale readings

Check that the correct log was selected and is still available. A one-time reading does not refresh automatically. A missing marker in the inspected portion does not prove that the event never occurred.

### 18.5 Run does not start

Verify that codex.exe is available, you are signed in, and network access and quota are available. Check the session limit. Reopen the panel after installing the client. **View prompt** does not require running the team.

> **Data protection.** Never share logs, credentials or configuration files in an issue. Report the version, section and observed failure.
