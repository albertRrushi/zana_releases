# Changelog

## 0.6.2

- Restarting to install an update now saves your data and closes Zana straight away, instead of taking its time shutting everything down first. The new version could start while the previous one was still finishing its last save, which could leave the app thinking its database was damaged.
- A leftover journal from an earlier version is now discarded when it cannot belong to the database being opened, instead of being replayed into it and reported as a damaged database.
- Zana can no longer open to a blank window with nothing to act on. If something goes wrong while it starts, it now explains the reason in a message box and saves the details to a log in its data folder, so the problem can be reported instead of guessed at.
- The database no longer stops startup on systems where its fastest journaling mode is not available, such as folders redirected to a network location; Zana falls back to the standard mode and keeps working.
- A startup that stalls now records which step it is stuck on, and window load failures, crashes and unresponsive periods are recorded too.
- The bundled tool server, the local API server and scheduled triggers can no longer take the whole app down if one of them fails to start.

## 0.6.1

- Zana no longer loads its whole database into memory. Changes now write only what changed, startup reads a fraction of the file, and task lists and the memory graph open much faster. The app used to get slower the more history you built up; that cost no longer grows with the database. Existing databases open unchanged, with a backup copy kept beside the database before the switch.
- Calendar plugin views got a visual overhaul: one clean month grid with today marked, all-day and multi-day events drawn as colored bars across the week, and timed events as time-stamped chips inside each day. A panel beside the grid lists the selected day and the rest of the month, and clicking an event opens a spotlight with its time, location and notes plus the plugin's own action. Plugins can color their events and add a description.
- The Done panel shows how long ago each completed task and shell action finished, with the exact date and time on hover, and the In Progress panel keeps the task you most recently started or prompted at the top. Task lists now order by the most recent activity everywhere: in the app, through the API, and for plugins and the assistant.
- Model and agent dropdowns are searchable everywhere, including the new-task dialog, assistant settings, provider defaults, and the routing rule builder and fallback pickers.
- Closing Zana while tasks are still running now asks for confirmation first, naming how many would be interrupted.
- Assistant settings include a Tools panel listing the native tools available on the selected provider, each with a checkbox. Tools Zana keeps off for the assistant, such as shell, file edits and subagents, are shown grayed out. Installed tool servers also appear there and can be enabled or disabled per provider.
- Each project now has a compact memory digest with the highest-confidence preferences, rules, decisions and facts as one short line each. Tasks load it once when they first run, and the assistant loads it once at the start of a new conversation.
- The assistant has its own hidden workspace and memory, a dedicated general-assistant role that remembers your preferences, automatic notifications when its tasks finish, and the ability to create skills and scheduled triggers from chat. Its own work stays out of your task lists and event log. On Claude Agent and OpenCode it can read, search and use the web but cannot edit or write files or create subagents.
- Task details let you switch a task's agent from a searchable dropdown, applying immediately to a running session and from the next turn otherwise, with no save step.
- A project's memory distillation setting now uses the same dropdown as permission approval when adding a project or editing project settings: follow the global switch, always distill, or never distill. Choosing to follow the global switch shows its current state.
- Actions run in the platform's own shell, so the same setup works wherever Zana runs, and plugin actions can say which shell their commands are written for.
- Zana now finds coding tools installed by common package managers or the native installers even when it is started from the desktop rather than a terminal, and macOS gets the standard application, Edit and Window menus.
- Settings has a Changelog section showing the release notes as published, the installer finish page has an option to view the changelog, and task chat headers show readable model names.
- Zana now hosts its tool server inside the app and connects it to tasks automatically, with a new tab in the API Server view, so there is no separate setup step.
- The Marketplace has a clearer layout and real browsing: one status per plugin, a provenance label with the installed version, category and tag filters, sorting, and search that also matches tags and categories. It can also check for plugin updates on demand, list each available update with its old and new version, and install it in one click.
- Permission approval is now an explicit choice between asking every time and approving everything automatically, in Settings and in each project's settings.
- Memory tools now require an explicit project, so a memory search or save never silently reads or writes global memory. Saving a memory requires a short one-line summary, which is what the digest and search results show.
- The memory graph only loads the connections it draws, so the Memories view stays fast as your memory grows.
- Fixed: Zana can no longer lose your data if it is closed or crashes while saving. Changes are saved as they happen and anything still in flight is journaled, so an interrupted save leaves the database at its last complete state instead of a half-written file.
- Fixed: a damaged or unreadable database is no longer silently replaced by an empty one. Zana restores the newest complete copy it can find, keeps the damaged file beside the database, and explains what happened on startup. A silently corrupt file is also caught at startup instead of failing later in the middle of a task.
- Fixed: permission prompts on OpenCode tasks answer correctly, and the approval setting now actually controls those tasks instead of everything being approved.
- Fixed: typing no longer stutters or flickers the chat while a task streams, Settings remembers the automatic-update switch and your disabled tool servers, deleting a project cleans up its history and records, trigger history shows normal dates, and creating an automatically routed task asks the routing model only once.
- Fixed: tasks that launch background subagents stay in progress until all of them finish, show a waiting note, and are stopped when the task is stopped or the app quits. Leftover subagents from a previous run are stopped when the app starts.
- Fixed: a question from the assistant is no longer lost when its panel is minimized or its detached window closed, and a question raised by one running task no longer appears in every other running task.
- Fixed: saving a memory with a link that cannot be found no longer leaves a duplicate behind, and a search by a short memory id stays inside the selected project. Plugin notifications now actually appear, update checks reuse a download that is already running, and old installers are cleaned up.
- Fixed: reasoning sections read as a timeline of thoughts and tool calls, long sections show the latest part, and the reasoning area auto-collapses when the final answer arrives. The new-task form no longer stalls while model and agent lists load, the file opener accepts any application path, and the assistant's tools work on first start.
- Live task streaming has been removed from the API server. Task progress is still available in the app and to external clients by checking a task's details.
- Security: updated core components to clear all reported vulnerabilities.

## 0.5.1

- Watch a running task live from connected apps and integrations: output appears as it is generated, and a finished task still returns its saved details.
- Zana now hosts its tool server inside the app and connects it to tasks automatically, with a new tool-server tab, on by default, in the API Server view — no separate setup step.
- Switch a task's agent from a searchable dropdown in the task details; the change applies right away to a running session and from the next turn for Claude Agent and Codex tasks, with no save step.
- The Marketplace has a clearer layout and real browsing: one status per plugin, a provenance label with the installed version, category and tag filters, sorting, and search that also matches tags and categories.
- The Marketplace can check for plugin updates on demand, list each available update with its old and new version, and install it in one click.
- macOS and Linux polish: standard application, Edit and Window menus so copy, paste and the other standard shortcuts work in the composer and every text field, and Zana now finds coding tools installed by Homebrew, npm, bun or the native installers even when it is started from the desktop rather than a terminal.
- Actions run in the platform's own shell — PowerShell on Windows, your login shell on macOS and Linux — and plugin actions can say which shell their commands are written for.
- Reasoning sections now read as a timeline of thoughts and tool calls: long sections show the latest part with an expand toggle, scroll within a capped area, and the reasoning pill collapses completely and auto-collapses when the final answer arrives.
- A question raised by one running task no longer appears in every other running task.
- Update checks no longer restart the download when clicked again, and downloaded installers are cleaned up after an update, with a Clear button in Settings to free the space.
- Follow-up messages sent to a Claude Agent task while it is still working now feed straight into the ongoing work instead of waiting in a queue, and an accepted message is no longer dropped when the turn settles.
- Claude Agent tasks that start background work no longer fail or post host messages as you.
- Revisiting a running Claude Agent or Codex task no longer duplicates the tool-call section, and completed tool calls stay visible while a turn runs.
- The new-task form no longer stalls while Claude Agent's model and agent lists load: the last known lists appear immediately and refresh in the background.
- Fewer freezes and smoother details: tasks no longer freeze the app while reading session files, the assistant's tools work on first start, the file opener accepts any application path, the Done panel remembers its Show older toggle per project, and chat headers show readable model names.
- Security: updated core components to clear all reported vulnerabilities.

## 0.5.0

- New Gateway view that automatically sends each new task to the best provider, voice, and helper for the job, with a plain-language explanation of why that choice was made.
- Savings view showing projected cost savings from automatic routing, with totals across all routed tasks.
- Custom routing rules: pin specific kinds of work to a preferred provider, or narrow down the allowed choices, using flexible condition blocks (all / any / none logic, nested groups) that can skip questions already answered.
- Gateway test area to try routing rules and preview the chosen provider and reasoning before running a real task.
- Optional automatic decision helper behind Gateway routing that can be switched on or off; pinned rules keep working even when it is off.
- Per-provider reasoning strength control, available in settings, the assistant, new-task setup, and automatic routing.
- Claude Agent improvements: live model and helper lists with display names, a refresh button, a single default entry, and follow-up messages that steer the ongoing work directly in both task and assistant views.
- Smoother dictation and voice: microphone recording moved off the main thread for reliability, voice features now grouped behind one opt-in switch, listening and dictation buttons appear only when their feature is enabled.
- Clearer task flow: the Run button shows only for brand-new tasks and the first message starts the task; the Done list shows the last 2 days with older items behind a switch.
- API Server view: call history is now a terminal-style log with request and response previews, capped for size.

## 0.4.0

- New live progress for connected apps and integrations: you can now watch a running task as it happens, with text appearing as it's generated and a clear signal when the task finishes. Checking on a finished task works just as before, returning its saved details.
- Smoother follow-ups with Claude Agent tasks: messages you send while a task is still working now feed straight into the ongoing work, instead of piling up and arriving late.
- More reliable background work with Claude Agent tasks: tasks that kick off things in the background no longer fail or mix up their replies because of it.
- Security upkeep: updated core components to clear all reported vulnerabilities.

## 0.3.0

- New Voice view: offline text-to-speech reads assistant replies aloud through a Listen button under each reply; voices download on demand and work fully offline afterwards.
- Optional auto-read: when enabled in Voice defaults, the last reply is read aloud automatically when a task you are viewing finishes, and when the assistant chat finishes responding. Background completions stay silent.
- Voice defaults (voice, speed, speaker, auto-read) are edited locally with explicit Save/Reset buttons.
- New Dictation section in the Voice view: offline speech-to-text with downloadable engine and models; includes a test pad with live transcription and copy.
- Mic button in chat inputs and the Add Task dialog: dictation transcribes live as you speak and inserts the text at the cursor; pausing auto-sends the message when auto-send is enabled, otherwise you press send yourself.
- Auto-send for dictation is a Voice-view setting (on by default); recordings are transcribed on the fly and never stored.

## 0.2.8

- Fixed OpenCode failing to start automatically on Windows after reboot.

## 0.2.3

- Removed Antigravity as a provider option.
- Replaced the per-project delete button with a settings gear that spins on hover; it opens a Project settings popup showing the project name as read-only, with deletion moved into a confirming Danger zone.
- Project settings now allow renaming the alias, and memory distillation plus permission auto-approval can each follow the global Settings or be overridden per project — leaving override off follows the global value including future changes, while turning it on reveals the per-project choice.
- The Add Project dialog offers the same follow-global-or-override choices at creation time.
- Toned the settings gear to a muted color that turns primary on hover.

## 0.2.0

- Migrates the OpenCode provider to OpenCode 2.0-only (`@opencode/client` 2.x, shared service model). OpenCode 1.x is no longer supported — users must have OpenCode CLI 2.0+ installed.
