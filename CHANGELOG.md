# Changelog

## 0.34.5

- **Dependency updates follow DevSpec's current rules.** When your agent handles a dependency update, such as a Dependabot or Renovate pull request, it now follows the dependency rules DevSpec serves rather than an older summary of them kept in the plugin, so it keeps up when those rules change.
- Start a new `cursor-agent` session to pick this up.

## 0.34.4

- **A check-in that DevSpec could not actually complete is retried, not trusted.** When DevSpec answers "nothing new" but could not read the room to be sure (it now says so), the agent treats that like a failed check-in and tries again after its short back-off, so a message waiting for it is not left until the next routine check 45 seconds later. Older DevSpec servers that do not report this are treated exactly as before.
- **A message is only counted as seen once everything that came with it was saved.** If a reply from DevSpec carries a room message together with an automation run or a check that the agent could not accept or save, the agent checks again shortly instead of treating the room as read.
- Start a new `cursor-agent` session to pick this up.

## 0.34.3

- **A message sent while your Cursor agent is catching up on a busy room is picked up straight away.** When the agent joins or resumes a room with plenty of earlier conversation, it reads that history in several steps. A message sent during those steps used to be noticed and then forgotten by the next step, so the agent sat on "Waiting" for up to 45 seconds after it finished catching up. It now keeps the message in mind until it has actually looked for new messages, and looks the moment it has caught up.
- **A check-in that fails is retried after a short pause.** If one of the agent's quick check-ins with DevSpec failed or timed out, it went back to sleep until its next routine check, up to 45 seconds later. It now retries after its usual short back-off (2 seconds at first, growing to at most 30 seconds while DevSpec stays unreachable). An agent with nothing to do checks in exactly as often as before, so this costs no extra model requests.
- Start a new `cursor-agent` session to pick this up.

## 0.34.2

- **Inventory Map connections are now recorded directly as live editable links.** Updated Cursor's DevSpec rule to use `devspec__manage_inventory_connections` with `action: "record"` (with codebase/config evidence) so verified connections appear directly on the Inventory Map without a confirmation step.
- Start a new `cursor-agent` session to pick this up.

## 0.34.1

- **Your Cursor agent can now propose and manage Inventory Map connections with proper request attribution.** Added `manage_inventory_connections` to request-attribution hooks and added concise Inventory guidance covering plain human-readable names, accurate resource types, curated `profile_fields` lookups, companion Document/Memory links, duplicate previews (`preview_ack`), and verified connections with code or config evidence.
- Start a new `cursor-agent` session to pick this up.

## 0.34.0

- **Browser sign-in only.** Removed the legacy `DEVSPEC_MCP_TOKEN` environment-variable fallback from the plugin and its docs. Both Cursor's DevSpec tools and background features sign in through browser approval (with the copy-a-code flow over SSH).
- **Accurate live model reporting after switching models.** Fixed stale tool hooks overwriting the active model on DevSpec's Agents page after you switch models mid-session.
- **Clearer Cursor CLI documentation and transparent data handling.** The README and plugin manifests now name and describe the plugin consistently as **DevSpec for Cursor CLI** for developers who already have a Cursor subscription, explain plainly that the Cursor editor is not supported, call out selecting `Devspec-cursor (plugin)` in `/mcp` when Claude Code's DevSpec plugin is also installed, and document everything the plugin sends to DevSpec when connected — including typed prompts, shell commands and output, file edits, agent thinking, telemetry, and commit tracking.
- **Package cleanup.** Aligned author, owner, and description metadata across all manifest files and removed developer-only sync scripts from the plugin package.
- Start a new `cursor-agent` session to pick this up.

## 0.33.0

- **The plugin reads DevSpec's answers correctly while your project is paused or your organisation is out of funds.** In those cases DevSpec adds a short notice after its answer, as it does when an agent uses DevSpec without the plugin. The plugin read the answer and the notice together as one, so it could read neither: connecting remote control failed as though DevSpec had not answered, and the conversation did not take the project you chose. The plugin now reads DevSpec's answer on its own and keeps the notice beside it, so a notice is never dropped and a refusal is still a refusal.
- **Ending your agent from DevSpec now stops the commands it was running too.** When you press End, the plugin closes Cursor, but a command Cursor had started, such as a long test run or a server, kept running on your computer afterwards. Now every command that Cursor process started is asked to stop, and anything still running five seconds later is stopped outright. Nothing else on your computer is touched, and End still closes only the Cursor session that was connected, and only when you press End.
- **Cursor no longer logs the plugin's hooks as failed.** Cursor counted a hook that had nothing to say as a failure, so its hook log filled with hundreds of them a session; every hook now gives Cursor an explicit answer. If your shell is zsh (the default on macOS), the hooks that check for waiting work also failed outright after every tool call whenever nothing was waiting; they now behave the same in every shell.
- Start a new `cursor-agent` session to pick this up.

## 0.32.0

- **Your Cursor agent keeps hearing from DevSpec however long its session runs.** Cursor stops telling the agent about a background command once that command has printed a thousand matches of what the agent asked to be told about. The command the agent keeps running to hear about your messages from a room, DevSpec's notices and the checks it asks the agent to rule is one of those, so after about a thousand of them in one session the agent stopped hearing about anything new, and nothing anywhere said so. The plugin now hands over to a new command before Cursor's limit: from halfway there, each time the agent reads what has arrived it is asked to start a new one, which takes over, and the old one stops by itself just short of the limit, after which the agent is told to start the new one straight away.
- **Nothing is missed or handed over twice across the switch.** Whatever arrives while the new command starts is announced by the new one, nothing the old one announced is announced again, and the two never run at once.
- When several things arrive within a few seconds, Cursor tells the agent once and names only the last of them. The agent reads everything that has arrived each time it is told, so nothing is missed this way either.
- Start a new `cursor-agent` session to pick this up.

## 0.31.0

- **A long message you send your Cursor agent from a DevSpec room is no longer cut when it arrives alongside another.** When the agent was told something had arrived from DevSpec, it read everything the plugin had received since it connected from one file. Each delivery fitted what Cursor shows the agent from one command, but two of them together, such as a long message and the line pointing to its project records, could add up to more than that, and Cursor then left out the middle, which could be the middle of your message. It could also hand the agent again messages it had already acted on.
- **The agent now gets what arrived through one plugin command, and never reads that file itself.** When Cursor lets the agent know something has arrived, what it passes on names the command to run. That command shows exactly what the agent hasn't seen yet, oldest first, each whole, and never more than Cursor shows from one command. If more is waiting, it says how many, and the agent runs it again before acting. Anything too long to show whole is saved complete to a file the agent is pointed to, so nothing is cut. Something counts as seen only once the command has shown it: if showing it fails, it is shown again next time.
- The background command that listens for DevSpec now only announces that something has arrived; it no longer copies what arrived into its own output.
- **When a message from the room can't reach the agent yet, the room is told in plain words.** The room hears that the message couldn't be saved on the computer the agent runs on, that this usually means a full disk or a DevSpec folder that can't be written to, and that the agent keeps trying and nothing is lost. The system's own error, which names folders on that computer, now stays in the agent's local log and no longer appears in the room.
- Start a new `cursor-agent` session to pick this up.

## 0.30.0

- **Messages you send your Cursor agent from a DevSpec room now arrive with what your project has already decided.** For each message you send from a room, and each automation run, DevSpec looks up the project's records that bear on it (requirements, decisions, conventions, documents, plans and past work) and the agent receives them together with your message, before it starts. It is the same recall the other DevSpec agents get. A record the agent has already been shown in the conversation is not repeated until someone changes it, and after Cursor compacts the conversation it can be shown again.
- **Nothing is cut, your message least of all.** The records always go to a file the agent is pointed to, right after your message, and they count as seen only once the agent has read that file. Your message itself arrives whole whenever Cursor can show it whole; only a message too long for that goes, with its records, into one file the agent is told to read before it does anything, so a long message is no longer cut in the middle. If that file can't be saved on your computer, the message waits and the plugin keeps trying, and the room is told once that the agent hasn't received it yet; a message short enough to show whole is never held up this way, and arrives with a line saying its records come next time. If DevSpec can't look the records up within a few seconds, your message is delivered without them.
- Prompts you type in the terminal don't get this yet. Cursor skips the plugin's step before a typed prompt unless you have a Cursor hooks file of your own, which Cursor is tracking as a bug; typed prompts will get it once Cursor fixes that. Checks DevSpec asks the agent to rule, and DevSpec's notices about the agent's work, don't get it either.
- Start a new `cursor-agent` session to pick this up.

## 0.29.0

- **Your Cursor agent now hears about checks and problems with its own work while it is still working, not only once it has finished.** When DevSpec asks the agent to rule a check, or tells it something about its own work (a conflict with a decision, a held change, a failed check), the agent gets it after the step it is on finishes, never in the middle of one. Everything that arrived meanwhile comes together, so the agent deals with all of it in one pause and then carries on with what you asked. Until now it ran on to the end of its task first, however long that took.
- **Nothing reaches the agent twice, and nothing is lost.** The agent reads what arrived from a short file the plugin points it to, and the plugin keeps pointing until the agent has read all of it. Anything it hasn't read by the time it stops, for example because it finished without another step, reaches it once it stops, as a short message pointing it to the same file, and keeps coming back until the agent has read it. A check that DevSpec has already settled in the meantime is dropped instead of being handed over.
- **If remote control ends while something is still waiting**, the plugin lets its copy go. DevSpec keeps the check and the notice, and you still see them in the project's Review.
- **Helper agents are left alone.** When your agent hands part of its work to a helper agent, the helper doesn't receive any of this; your agent gets it at its own next step.
- Start a new `cursor-agent` session to pick this up.

## 0.28.0

- **The room stops showing your Cursor agent as Working once it has finished.** Cursor's command-line agent currently skips the plugin's end-of-turn step unless you have a Cursor hooks file of your own, which most people don't. Until now that left the room showing the agent as Working for up to an hour after it had answered. The plugin now notices the end of each turn in the conversation Cursor keeps on your machine, and tells DevSpec within a few seconds which of your messages the turn finished.
- **When a turn ends in an error, or someone stops it, the room is told.** It quotes Cursor's own message, such as a usage limit, so you can see from your phone why the agent didn't finish, even though Cursor skipped the end-of-turn step. When the turn that ended was one you typed in the terminal, the room is told straight away and stops showing the agent as Working. Your messages from the room that are still waiting are left as they are. Cursor runs a waiting message once you send your next prompt, and when it does, the room shows Working again until the agent has answered. When the turn was working on one of your messages, that message gets the reply. When the plugin can't see which kind of turn it was, for example when Cursor stopped before writing anything, it tells the room straight away. If Cursor then stays idle for 15 seconds, it replies to each waiting message, saying only what is certain: that Cursor stopped or hit an error before answering, and that if Cursor runs the message later, its answer will still appear here. If you have a Cursor hooks file of your own, Cursor's end-of-turn step replies straight away instead.
- **Each turn's end is reported once.** If you do have a Cursor hooks file of your own, or once Cursor fixes this on its side, the end-of-turn step and the plugin's own check never both report the same turn. If DevSpec can't be reached just then, the plugin tries again shortly, without telling the room twice. If the conversation can't be read for a moment, the plugin reads it again rather than missing that turn.
- **Nothing in your Cursor settings is changed.** If Cursor changes how it records a conversation, the plugin stops noticing turn ends rather than guessing, and the room behaves as it did before this release. It never reports a turn as finished while it is still running.
- Prompts you type in the terminal still aren't shown in the room; that waits for Cursor's fix.
- Start a new `cursor-agent` session to pick this up.

## 0.27.0

- **Your Cursor agent now follows DevSpec's own rules for work that has to wait, rather than the plugin's copy of them.** Work waiting for someone's OK, or for its checks, stays on its own branch, and the agent does what DevSpec's message about that wait says. It no longer holds out for an OK when fixing the work is what clears it, and it stays right when DevSpec's rules change.
- **Keeping work that undoes an earlier decision follows DevSpec's rule too.** When DevSpec turns an answer down, the agent does what DevSpec says to do instead.
- **Checks go where DevSpec sends them.** The agent no longer assumes every check on its own work comes back to it. When it hands work in while checks on it are still waiting for it, it deals with them as DevSpec asks, and before it rules a check it reads DevSpec's instructions on how, including when to hand the check to a helper agent.
- **The agent no longer records decisions or writes documents on its own initiative while connected.** It records a decision only once you confirm it was deliberate and say why, and it keeps plans and status notes out of your documents.
- **Smaller corrections.** A room started with `--new` is shared with your project unless you ask for a private one, and the agent no longer treats sharing as something to avoid. It describes the room updates it actually receives. It links a task to the ticket, issue or error it resolves from another tool. A Dependabot or Renovate update that changes only dependencies is reviewed with DevSpec's dependency review instead of a task. When DevSpec's tools are missing, it tells you to start a new `cursor-agent` session.
- **Nothing the plugin hands your agent is cut or silently lost.** Cursor passes on at most 10,000 characters from all of the plugin's notes after a step together, and drops all of them when they run over. Each note now keeps to its share and puts anything longer in a file the agent is told to read. Because other hooks on the same step can still push it over, and Cursor gives no sign either way, your project's rules, a message for you, unread room messages, a note about a commit that went untracked, a problem with the project pin, and a repository you need to link are offered again after every step until the agent has read them, and rules that change and then change back, or a chat you resume or that Cursor compacts, are offered again too; the rules now always arrive as a file the agent reads, with the same short line each time. When several notes wait at once, each gets a short line of the same length, the ones the agent can read come first, and a count of all of them always arrives; if part of a note cannot be read back from disk, the note is kept, and a small status file beside it says which parts and how to retry. A file longer than one command's output comes in numbered parts, cut only between whole lines or whole characters so emoji and accented or non-Latin text survive intact, and each part carries its own length and checksum, so it counts as read only once every part came back whole, never when Cursor kept just its beginning and end. Reading the room's unread messages prints no more than Cursor shows the agent from one command (20,000 characters, and 40,000 bytes, past which Cursor shows a file path instead of the output), so a long backlog, in any language, arrives in whole pages instead of losing its middle; a page, or a long message handed over as a file, counts as read only once it came back whole, and a message too long for a page, attachments and all, is handed over whole as a file.
- Start a new `cursor-agent` session to pick this up.

## 0.25.1

- **Your Cursor agent no longer posts its working notes to the room after dealing with a DevSpec notice.** When DevSpec wakes the agent with a notice about its own work and the agent settles it with nothing left for you to decide, the room now shows only DevSpec's own quiet note that it was handled. Until now, when the agent finished such a turn without posting, the plugin took whatever the agent last wrote in its terminal, including sign-off notes and internal references, and posted it into the room as the agent's reply to the notice.
- **When a notice still needs you, the agent tells you itself**, as a reply to that notice, exactly once. The plugin no longer posts anything on its behalf.
- **You still hear when the agent changes someone else's work while handling a notice or a check.** When something it does then changes another person's record or marks a task blocked, DevSpec asks the agent to tell you, and the agent now does so with its own message in the room, even when it was woken only by the notice or check. If it does not, the plugin posts the agent's final message for it where Cursor runs the plugin's end-of-turn step; and if DevSpec cannot take that message, it is handed back to the agent at its next step rather than lost.
- Messages you send from DevSpec and prompts you type in the terminal are answered as before.
- Start a new `cursor-agent` session to pick this up.

## 0.25.0

- **When Cursor stops your connected agent because you've hit a usage limit, DevSpec now knows.** The plugin tells DevSpec as soon as it sees Cursor's usage-limit message, so DevSpec can send that agent's checks to another agent instead of leaving them waiting on one that cannot run. If Cursor says when the limit lifts, DevSpec is told that time; otherwise it is told for 15 minutes from the stop, and again each time Cursor stops the agent.
- **The agent is offered checks again after its next turn that runs normally.**
- **Only Cursor's own usage-limit message counts.** Any other error, such as a service throttling requests, a full disk, a dropped connection, a model your plan doesn't include, or you stopping the turn yourself, is never reported as a usage limit. If Cursor changes the wording of that message, the plugin stops reporting usage limits rather than guessing.
- This works whether or not Cursor runs the plugin's end-of-turn step, because the plugin also reads how each turn ended from the conversation itself.
- Start a new `cursor-agent` session to pick this up.

## 0.24.0

- **A message you send from DevSpec while the agent is busy now shows as started.** Each time the plugin hands your Cursor agent a message from a DevSpec room, it tells DevSpec exactly which message it has started, including one that arrives while the agent is already working on something else. Before, a message sent mid-task could show as never picked up, even though the agent went on to answer it.
- **A check or an automation run never marks one of your messages as started.** When DevSpec sends the agent a check to rule or an automation run to carry out, the plugin no longer reports picking anything up, so it can no longer mark whichever message you sent last as started. The agent still shows as working while it rules the check or does the run.
- **When a turn ends, the plugin says which messages it finished.** It names each message the turn started with, or says the turn started with none, so a message that arrives just as a turn ends is never marked finished before the agent has seen it. A message that arrives while the agent is busy is finished by the agent's own answer to it.
- Start a new `cursor-agent` session to pick this up.

## 0.23.0

- **Your Cursor agent now writes a task's reason the way you gave it.** Before, it was told to write its own summary of why a task exists. Now it records the reason you actually gave, in your everyday words, and never one you did not give.
- **How it keeps your decisions now follows DevSpec's own rules directly**, rather than the plugin's copy of them, so it stays in step when those rules change. As before, it records a decision only once you confirm it was deliberate and say why.
- **It suggests a requirement when one comes up, and never saves one without your yes.** When you point out a mistake that keeps coming back across tasks, or state a project-wide "always" or "never" rule, the agent explains what a requirement is and how it differs from a recorded decision, and asks whether you want one.
- **It works to the decisions, conventions and requirements that come with a task,** and when it hands the work in it records which of your requirements the work was seen to meet.
- **When something it is about to save overlaps a record you already have, it prefers updating that record** to adding a near-duplicate, and checks your existing documents before writing a new guide or runbook.
- **What it records is easier to find later:** a record's summary says when to reach for it, and a runbook is linked to the decision it carries out.
- Start a new `cursor-agent` session to pick this up.

## 0.22.2

- **Connecting and disconnecting remote control now always run the newest copy of the plugin you have installed.** Cursor keeps the older copies of a plugin on disk after you update it. Until now, the agent could pick whichever copy it came across first, so after an update it could still start the old version's background helper. It now picks the copy with the highest version, and among copies of the same version, the one that arrived most recently.
- **When no installed copy can be found, the agent tells you so** and asks you to reinstall the plugin, instead of carrying on and failing with a confusing error.
- **You can name the agent when you connect it.** `--name "…"` gives this agent the name you choose on the Agents page instead of a made-up one. The agent now recognises it alongside the other connect options.
- Start a new `cursor-agent` session to pick this up.

## 0.22.1

- **DevSpec now records who asked for the requirement, inventory and dependency-review changes your Cursor agent makes.** When the agent records, updates, replaces or retracts a requirement, records, revises or retracts an inventory entry, or records a dependency review, the plugin tells DevSpec which request the change serves, as it already did for tasks, memories and documents. Until now DevSpec had to work these out for itself.
- **Those changes also wait when one turn carries two people's requests**, until the agent says which one it is working on, like every other change that records who asked, so none is credited to the wrong person.
- **A change is no longer refused because the command it came from has closed.** On a change that records who asked, the plugin used to send the room command the request came from beside the request itself. DevSpec refused the change once that command had closed, for example when a helper agent was still working after the agent had posted its answer, although the request said exactly who asked. The plugin now sends only the request on those changes, and never a command it remembered from earlier.
- Unchanged: reserving and claiming a task, asking a directed question and previewing a replacement still carry the command, because DevSpec takes no request on those. There is nothing to set.
- Start a new `cursor-agent` session to pick this up.

## 0.22.0

- **A commit the agent makes with no task claimed now goes through, with a note, instead of being stopped.** Work that needs no task, such as a dependency update or an automation run, commits normally. The note tells the agent the commit carries no task reference, and that if the work does belong to a task, claiming it before the next commit gets the reference added automatically. This holds both while connected and without a connection, including on native Windows.
- **With several tasks claimed, a commit is still stopped and the agent is asked which task it belongs to.** With exactly one claimed, its reference is still added for the agent.
- **A commit is never linked to the wrong task when the agent's newest claim could not be read.** Before, if the plugin could not read back a task the agent had just claimed, it could add an older claim's reference to the next commit. Now it never does: when DevSpec has confirmed the newer claim and the repository is certainly the project's, the commit is stopped and the agent is asked which task it belongs to, naming both; otherwise, for example when DevSpec cannot be reached, the commit goes through untagged with a note.
- **Claiming a task by its short code works like claiming it by its full id.** The plugin now records the claim against the task's full id, so the agent's commits are tagged with it.
- Start a new `cursor-agent` session to pick this up.

## 0.21.0

- **A connected Cursor agent that is waiting for work now listens instead of asking.** With remote control on, the plugin keeps one connection open to DevSpec, and DevSpec tells it the moment something arrives for it. While nothing is happening, it no longer asks DevSpec every 25 to 30 seconds whether anything has changed. It checks in once every 45 seconds, so DevSpec can keep showing it as connected. This cuts the work DevSpec does for every agent that sits connected and idle.
- **Messages still arrive straight away.** When DevSpec pushes something, the plugin fetches it at once. When you start working, or a turn ends, the plugin tells DevSpec within about a second, as before.
- **Nothing is missed if the open connection drops.** The plugin reconnects. If it cannot, it goes back to asking DevSpec every 25 to 30 seconds, the way earlier versions did.
- Start a new `cursor-agent` session to pick this up. A session that is already connected keeps the earlier behaviour until it is restarted.

## 0.20.3

- **Commit tracking guidance follows DevSpec's unlinked-work rules.** When commits land on a tracking branch or pull request without a task reference, the agent's guidance now points directly to DevSpec's served commit-provenance rules instead of outdated automatic-task wording.
- Start a new `cursor-agent` session to pick this up.

## 0.20.2

- **Quiet handling of settled DevSpec notices.** When your agent resolves a DevSpec notice covered by what you already asked, it settles the finding quietly without posting routine acknowledgments into the room. It posts a notice reply only when a choice, hold, rejection, or blocker still needs your attention.
- **Passive awareness of open project incidents.** Connected sessions now keep track of active project incidents in the background and respect incident delivery blockers without waking idle agents.
- Start a new `cursor-agent` session to pick this up.

## 0.20.1

- **Browser sign-in polish.** The local browser callback page now renders with the DevSpec logo and adapts cleanly to light and dark mode, the login helper places the browser link on its own line with a clearer remote-machine `--code` hint, sign-in confirmation prompts you to restart Cursor to finish connecting, and the Quick Start copy no longer mentions the retired token setup to new users.
- Start a new `cursor-agent` session to pick this up.

## 0.20.0

DevSpec for Cursor CLI signs in through your browser. There is no token to create, copy or paste any more.

- **The agent's DevSpec tools sign in with Cursor's own sign-in.** In `cursor-agent`, type `/mcp`, open DevSpec and choose **Login**: your browser opens DevSpec's approval page for Cursor, and one click on **Allow** gives the agent its tools. The plugin's settings no longer ask for a token.
- **Remote control and commit tracking ask once more, the first time.** They run in the background, where Cursor can't share its sign-in, so the first `/devspec-remote` opens DevSpec's approval page again, for the same Cursor app, and connects once you click **Allow**. Several things asking at once still open one approval. On a machine your browser can't reach, such as one you work on over SSH, you get a link instead and paste back the code the page shows.
- **You stay signed in.** Both sign-ins renew themselves until you sign out or disconnect Cursor on DevSpec's Agent setup page. If remote control's sign-in stops working, it stops and tells you why, in DevSpec's own words, and how to sign in again, instead of going quiet.
- **No second copy of a token in Cursor's settings.** The plugin no longer reads `~/.cursor/mcp.json` or any other tool's settings, and the step that pasted a token there is gone, with the helper that wrote it. If you added a `devspec` entry with a token there for an earlier version, remove it: while it is there, Cursor uses that token instead of signing in.
- **Pointing at another DevSpec server needs no settings file.** Start `cursor-agent` with `DEVSPEC_API_URL` and `DEVSPEC_CURSOR_CLIENT_ID` set, and both the agent's tools and the background features use that server. Each server keeps its own sign-in, so switching back needs no new approval.
- Start a new `cursor-agent` session to pick this up.

## 0.19.0

Part of the coordinated DevSpec plugin release with check-job delivery version 2 and labelled notices.

- **More checks come to the agent.** The plugin now takes check jobs in DevSpec's version 2. Besides tasks, decisions, documents and pending versions, a check can now be about a settled discussion point, a Goal, or the whole backlog: when a discussion point settles or a Goal changes, the agent can check which open tasks it leaves out of date, and the Tasks page's out-of-date scan of the whole backlog can come to the agent too. The wake line says which it is. Check jobs no longer carry a high-risk count.
- **Only what needs you reaches the room.** DevSpec now labels every notice it sends the agent: it needs a person, or it is for the record. The agent replies in the room only to notices that need a person. A notice for the record, such as a pending edit going live or which task its own commit belongs to, gets no reply: any tidying it asks for is done quietly, and a turn woken only by such notices posts nothing. If tidying up ever changes someone else's record, DevSpec says so and the agent tells you what it changed.
- **Ruling checks stays out of the room.** The agent's instructions now say never to post about ruling a check job. Rulings show on the record and in Review, and anything that needs you arrives afterwards as its own notice.
- **A duplicate of your own task is folded in quietly.** When a check finds that a task the agent wrote duplicates one of yours, the agent adds anything new to yours and closes its own without a word in the room. The rule the agent follows now points at DevSpec's own rule for duplicates instead of restating it, so it can no longer fall out of step with DevSpec.
- Start a new `cursor-agent` session to pick this up.

## 0.18.2

- When DevSpec's check finds that a task your Cursor agent just wrote duplicates one that already exists, the agent now sorts it out there and then instead of leaving a flag for later. If the existing task is yours, or one you're allowed to change, it adds anything new to it, closes the new one as its duplicate and tells you. If it's someone else's, it asks you whether to add to it, which waits for that person's OK, or to keep yours separate, recorded as not a duplicate with your reason.
- Start a new `cursor-agent` session to pick this up.

## 0.18.1

- When your agent revises a decision, convention or requirement, DevSpec may now accept the change and hold it until its checks are ruled. The remote skill now tells the agent what that result means: accepted but not in effect yet, taking effect by itself once checked or waiting for the OK of the person it names, with DevSpec's own note on the result saying where it stands.
- Start a new `cursor-agent` session to pick this up.

## 0.18.0

Your Cursor agent can now rule DevSpec's checks itself when DevSpec routes a check job to it.

- **Checks arrive as check jobs.** When the agent is connected to DevSpec, the plugin tells DevSpec it can take check jobs. Each check DevSpec runs on a change (a conflict, a clash with a decision, a duplicate, something out of date) can then come to the agent as a check job, beside automation runs. The agent is woken with one line naming the record. It takes the job, rules every entry with the definition the job carries, and carries on with what it was doing.
- **Only the two shapes DevSpec sends.** The plugin accepts an automation run exactly as before, or a check job, and still refuses anything else. A check job is kept once, however often DevSpec lists it.
- **Working while it rules.** The agent shows as working while it rules a job, and stops when the turn ends. DevSpec uses this to hand a job nobody took to the next agent in line. Ruling a check posts nothing to the room unless the agent has something to tell you.
- Start a new `cursor-agent` session to pick this up.

## 0.17.1

The install page now reads like DevSpec's other plugin pages, for the Cursor Marketplace listing.

- **What DevSpec does for you comes first.** The page opens with a short "Why DevSpec + Cursor?" list: shared team memory, steering the agent from your phone or the web, tasks with automatic commit tracking, and protection for your team's decisions.
- **A shorter quick start.** Four steps: install from the Marketplace, enter your token, let remote control and commit tracking use it, and connect. There's a new tip on choosing **Run Everything** so an agent you drive from your phone doesn't wait at your desk for approval.
- **Less about the plugin's insides.** Commit tracking is described by what it does for you. A new "How it works & data handling" section says plainly what the plugin connects to, runs in the background and stores on your machine.
- **The Marketplace is the way to install.** Installing straight from GitHub is no longer offered as a customer route. Trying unreleased versions, from a local plugin folder that updates with one `git pull`, is now in the section for contributors.

## 0.17.0

Fixes from running the plugin end to end in a real `cursor-agent` session, driven from DevSpec, before its Marketplace release.

- **`/devspec-remote --new` opens a room and joins it in one step.** The agent no longer pieces together several steps to start a room. The new room is shared with your project; add `--private` to make it visible only to you (it only applies to a new room). The connect helper now has real help, and asking for it connects nothing.
- **Commit tracking works in Cursor.** After the agent claims a task, its commits get the task's reference added automatically. Before, Cursor passed the plugin an empty result for a claim, so the plugin never saw it and stopped every commit that had no reference. The plugin now confirms the claim with DevSpec, and each claim records which Cursor chat holds it.
- **DevSpec isn't refused before the conversation connects.** Opening a new room, or using DevSpec before a chat was connected, was met with "Permission denied", because one of the plugin's checks said nothing when it had nothing to change and Cursor treated that as a no. It now always answers.
- **The Agents page shows which model the agent runs.** The plugin now reports it on every tool call, so it appears from the agent's first piece of work and follows a model change.
- **Install page: keep the `x-devspec-plugin` line.** When `~/.cursor/mcp.json` has a `devspec` entry, Cursor connects the agent through it, so that entry must carry the `x-devspec-plugin` line. Without it, DevSpec tells the agent the plugin is missing. The install steps now show the line, and the update notes no longer say to delete it.
- **Checks.**
  - The tests use the claim results Cursor and DevSpec really produce.
  - The hook that checks DevSpec calls is tested as Cursor runs it.
  - A new test keeps the release version the same in the manifest, marketplace, package files, server header and install page.

## 0.16.22

- Stream live work-trail progress during sessionless remote automation runs (both via Cursor mid-turn hooks and the CLI transcript watcher) without posting placeholder `Working…` seed text or leaking trails from unattached local turns, and retry cleanly if an early step fires before the automation run is claimed.

## 0.16.21

DevSpec's tools now work in Cursor for people who also use DevSpec in Claude Code. Cursor's command-line agent loads the Claude Code plugins installed on the same computer, and DevSpec's Claude Code plugin shares this plugin's name. Cursor gave the two plugins' DevSpec servers the same name and kept the Claude Code one. That one cannot connect inside Cursor, so this plugin's DevSpec tools disappeared and Cursor showed "Invalid URL".

- **The plugin's server has a name of its own.** It is now `devspec-cursor`, which Cursor shows as `plugin-devspec-devspec-cursor`, so another plugin can no longer replace it. Nothing changes in your settings: the token you saved in the plugin's settings, and the `devspec` entry in `~/.cursor/mcp.json`, keep working.
- **One DevSpec server either way.** When `~/.cursor/mcp.json` has a `devspec` entry at the same address, Cursor uses that entry and leaves the plugin's own server out, so DevSpec's tools still appear once.
- **The plugin's checks follow the new name.** DevSpec tools are accepted from the plugin's server under its new name and from the `devspec` entry in `~/.cursor/mcp.json`. They are not accepted from the Claude Code plugin's server, which is that plugin's, not this one's.

## 0.16.20

The plugin's commands now use hyphens: `/devspec-remote`, `/devspec-remote-stop`, `/devspec-project` and `/devspec-debug` replace `/devspec.remote`, `/devspec.remote-stop`, `/devspec.project` and `/devspec.debug`. Cursor allows only lowercase letters, numbers and hyphens in a skill's name, and its Marketplace review checks for that. DevSpec's Codex plugin already uses the same names.

- **Type the new commands.** After this update the dotted commands no longer exist: connect with `/devspec-remote` and disconnect with `/devspec-remote-stop`. The command the plugin gives you for starting a conversation in another project, and its message when a project must be chosen, use the new names. DevSpec's own launch commands for Cursor are moving to the new names too.
- **A connect request is recognised by the skill's new name.** A helper script that shares the prefix, such as `devspec-remote-wait.mjs` with its connection id, is not mistaken for one.
- **Check.** The Marketplace manifest test now requires every skill name to use only lowercase letters, numbers and hyphens and to match its folder. In 0.16.19 this was a to-do.

## 0.16.19

The plugin is now called **DevSpec** (`devspec`), like DevSpec's plugins for Claude Code, Antigravity and Pi, and it is ready to be submitted to the Cursor Marketplace, which will be the way to install and update it.

**If you have `devspec-autopilot` installed, remove it and install DevSpec.** The old plugin won't turn into the new one by itself. In `cursor-agent`, type `/plugin` and uninstall **devspec-autopilot**, then run `cursor-agent plugin marketplace remove devspec-autopilot`. Until DevSpec is listed in the Cursor Marketplace, install it from GitHub as the README's fallback describes: `cursor-agent plugin marketplace add https://github.com/DevSpecAI/cursor-devspec-plugin`, then install **devspec** from `/plugin`. The `devspec` entry in `~/.cursor/mcp.json` that holds your token keeps working.

- **DevSpec's tools from the plugin's own server are accepted.** Cursor names a plugin's MCP server `plugin-<plugin>-<server>`, so the server the plugin declares is now `plugin-devspec-devspec`. The plugin's checks accept DevSpec tools from that server as well as from the `devspec` entry in `~/.cursor/mcp.json`. Before, they accepted two names Cursor never uses, so a DevSpec tool call through the plugin's own server would have been stopped as if it had gone to some other server.
- **The plugin still knows its own version.** It recognises its installed copy by the new name, so it keeps telling DevSpec which release is running.
- **Ready for the Marketplace listing.** The manifest has a logo (the DevSpec duck on a solid plate, so it stays visible on Cursor's dark theme), the display name DevSpec, and descriptions that say the plugin is for Cursor's command-line agent. The Cursor editor isn't supported yet.
- **A new install page.** The README now walks a newcomer through installing from the Cursor Marketplace, setting the token in the plugin's settings, giving remote control and commit tracking the token, checking it works, and how updates arrive. Installing straight from GitHub is a clearly marked fallback, with a plain warning that Cursor does not update a plugin installed that way. Notes for people working on the plugin moved to its Contributing section.
- **Checks.** A new test reads the manifests the way Cursor's submission checklist does: a kebab-case name, a square logo with an opaque centre, every `${VAR}` in `mcp.json` declared, no absolute or `..` path, and valid rule, skill and hook files. It also reports, as a to-do, that the skill names use a dot, which Cursor's skills page does not allow; those names are also the commands DevSpec sends to Cursor, so renaming them is a separate decision.

## 0.16.18

DevSpec now hears about each commit the Cursor agent makes with `git commit` while it is connected, however the command was written, and the claimed task's reference is added for the agent, as in the other DevSpec plugins. Before, the plugin read the text of a plain `git commit` command, so it missed many commits: ones with a multi-line message, ones made in a script or a longer compound command, through an alias, and amends, among others. Those reached DevSpec later from GitHub, often with no task reference, and were not credited to Cursor.

- **A stand-in for git, first on the agent's PATH.** On macOS, Linux and WSL, each command the agent runs in a connected conversation starts with one added line that puts a private stand-in for `git` first on its `PATH`. The stand-in runs your real git unchanged: same arguments, folder, terminal, input, output and exit code. Git itself says whether a commit was made. Nothing is installed in your repositories, and your git configuration and git hooks are not changed. The line carries no connection id, key or identity. Cursor's permission prompts and allow-lists check the same commands as before, though a prompt shows the added line above your command.
- **Each commit is reported.** DevSpec gets the full commit id, the branch and the repository's `origin` (or the project pin, for a repository with no `origin`). A report that can't be sent is tried again later, and what happened to each commit (sent, refused with DevSpec's reason, skipped or dropped, and whether it was an amend) is written to `~/.devspec/remote-control/connections/<connection>.commits.log`.
- **Tagging and the commit check.** In the project's repositories (one whose `origin` is a repository of the project, or that a `.devspec/project.json` pin names), with exactly one task claimed, a commit without a reference gets that task's `[devspec:<id>]` reference at the end of its subject line before git runs, whether the message comes from `-m`, a message file (through a private copy, never your file) or standard input, and the command's output says so. With no task claimed, or several, the commit is stopped before anything changes and the agent is told how to recover. Amends, fixups, reused messages and messages that already have a reference run exactly as written.
- **Other repositories are left alone.** A commit in a repository that is not one of the project's is not changed and not reported.
- **Alongside other DevSpec plugins.** The stand-in follows the same agreement as the other DevSpec plugins' stand-ins, so two of them on one `PATH` never take each other for git.
- **Nothing reported twice.** The older checks that read the command text stand down whenever the stand-in ran. They still apply on native Windows, where Cursor runs commands in PowerShell, which can't take the added line: there, only straightforward `git commit` commands the agent runs directly are noticed and tagged. In a conversation that isn't connected, those commands are still tagged as before. On native Windows, a commit command longer than 8,192 characters is no longer skipped. The README's new **Commit tracking** section says which setups get full tracking.

## 0.16.17

The Cursor plugin's instructions to the agent now match what DevSpec actually does, and nothing the plugin posts is cut short without saying so.

- **Work that waits for an OK.** The agent keeps such work on its own branch until it has the OK, not for ever. Who can give the OK now comes from DevSpec's own rules, instead of a blanket rule never to clear a wait on the agent's own work, which DevSpec allows in some cases.
- **Fewer rules copied from DevSpec.** Which fields DevSpec checks for duplicates, what each kind of task dismissal needs, and who decides a proposed change are now pointers to DevSpec's own rules and tool descriptions, so they stay right when DevSpec changes. The copied versions had already drifted: they left out acceptance criteria, and said only a maintainer could accept a proposal.
- **Tool details corrected.** Memory types match DevSpec's list, and a memory edit is previewed with the memory tool's own preview instead of the task supersession preview. All three "still valid" flag rulings say which values they need. A refused commit or the one-time reminder after an edit asks for a task with a real description and the reason it is needed. The reminder to link a repository points at the project's Settings → Repositories page.
- **Your reply style is yours.** The connect result no longer presents the owner's personal reply style as an instruction for the whole run. Each message is answered in the style of the person who sent it, which DevSpec delivers with that message.
- **Long text arrives whole.** Replies to a question, mirrored prompts and replies, and messages about a failed turn are no longer cut at 12,000 characters without a word. They are posted whole up to DevSpec's 100,000-character room message limit; beyond it, a question reply is refused with both numbers, and anything else ends with a note saying how much is not shown and where the full text is. The live work trail says the same when its oldest steps make way for new ones.
- **Error messages say what they leave out.** A long error response is quoted in part with a count of what was left out, and the full response is kept with the error.
- **Checks.** The plugin's self-check now also reads Cursor's project rule file, accepts DevSpec argument names in prose while still catching retired or misspelt tools, checks the arguments of calls written out in the instructions, and checks that every pointer to DevSpec's rules names a part those rules have.

## 0.16.16

When DevSpec tells the Cursor agent about its own work (a conflict with someone else's work, a failed check on its pull request, a review finding, or what happened to an edit that waited for someone's OK), and the agent tells you about it in the session, that message now shows as a reply to the notice. Before, it was posted as an answer to whatever you last asked the agent, and it could finish a request it had nothing to do with.

- **It never touches your request.** A reply to a notice never answers, finishes or reopens a request. If a notice arrives while the agent is working on something you asked for, it tells you about the notice in a separate message, and your request still ends with its own answer.
- **One reply for a batch.** When several notices arrive together, one reply can answer all of them, and it names only those.
- **No ids typed from memory.** Every notice the agent receives ends with the exact message to send, with the notice's id in it. When everything that woke the agent was a notice, the plugin adds the ids itself, and if the agent finishes without posting, its final message goes to the session as the reply. Work steps are not shown in the session for such a turn, because DevSpec would file them under an earlier request.
- **Older tool lists still work.** If Cursor still holds the tool list from before DevSpec accepted notice replies and the agent sends the ids as text, the plugin turns them into the list DevSpec expects.
- **Refusals say why.** If DevSpec refuses a reply, the agent sees DevSpec's reason. When the agent isn't attached to a session, it tells you in the terminal instead.
- **Guidance.** `skills/devspec.remote/SKILL.md` and `rules/devspec.mdc` no longer tell the agent to answer a notice like a request. They point at DevSpec's own rules for notice replies.

Update the plugin and restart Cursor to pick this up.

## 0.16.15

Cursor now works with DevSpec goals. When a person asks a Cursor agent to create or change a goal or one of its outcomes, DevSpec records who asked for the change and which agent made it, just as it does for tasks, memories and documents. The plugin's guidance also tells the agent how to read the project's goals and change them.

## 0.16.14

When Cursor can't finish a message sent from a DevSpec session (for example it has hit its usage limit or the model service is down), it now says so in the session straight away, quoting Cursor's own error, and stops showing as working. If the turn is stopped in Cursor before it finishes, the session is told that too. Before, the session showed nothing in either case. A message typed in Cursor's own terminal gets no session reply, because Cursor already shows what happened there.

## 0.16.13

Updated `rules/devspec.mdc` and `skills/devspec.remote/SKILL.md` for required task dismissal categories (`duplicate`, `replaced`, `outdated`, and `not_wanted`) on `devspec__update_task` (`lifecycle: "dismissed"`), including `target_task_id` linking, held-replacement behaviour for unmerged replacements, and required rejection notes on `not_wanted`.

## 0.16.12

The commit-provenance messages no longer recommend a thin "last-mile" item, which the DevSpec server now refuses. When a readable commit is stopped because no task is claimed, and in the one-time reminder after an edit, the agent is told to find the task its work belongs to and claim it, or create the smallest adequate task with a real description of the change and the reason for it, and then retry the same commit or commit as usual. With exactly one task claimed, the plugin adds the `[devspec:<id>]` reference itself, so the agent no longer types it. Several claims still ask the agent to write the right reference, as before.

## 0.16.11

Use DevSpec's new settings page names: the personal settings page at `/settings/agents` where you create or reveal your key is now **Agent setup**, and the project settings page for agent execution rules is now **Agent rules**. The two-keys warning and no-owning-key error in `hooks/scripts/resolve-mcp-auth.mjs`, the missing-token error in `scripts/setup-cursor.mjs`, the plugin's token prompt and the README now link to the Agent setup page. URLs are unchanged.

## 0.16.10

Streamline `README.md` for customer setup and usage (removing staging URLs, internal constant names, and marketplace caching commentary) and remove internal engineering notes under `docs/`.

## 0.16.9

Add task field partitioning guidance for `devspec__create_task` and `devspec__update_task` in `rules/devspec.mdc` and `skills/devspec.remote/SKILL.md`: place *why* the task exists, speaker attribution/quotes, and desired outcome in `intent`; write the complete product behaviour and architectural or technical mechanism in natural English in `description` (since duplicate and reversal screening reads `title`, `intent`, and `description`, never `ai_instructions`); keep `acceptance_criteria` as plain-prose checkable conditions; and place raw file paths, line numbers, code snippets, CSS classes, and file-by-file edit recipes in `ai_instructions`.

## 0.16.8

When Cursor ends a turn with its own error (for example a usage limit), `hooks/scripts/turn-error-end.mjs` detects the errored `turn_ended` line at the end of the bonded agent transcript and `devspec-remote-poll.mjs` posts a short notice to the room and closes the working attempt on the next tick, instead of leaving the Working dots up until the 1 hour no-sign-of-life backstop. `devspec-remote-wait.test.mjs` now pins that only the `owner_message` line of a canonical command matches `REMOTE_WAKE_NOTIFY_PATTERN`, so its trailing `room_unread` and `wake` lines never wake the chat a second time.

## 0.16.6

Replace the fixed 1-hour `MAX_TURN_MS` wall-clock turn cutoff with activity-based turn liveness in `hooks/scripts/turn-liveness.mjs` (`<connectionId>.turn-activity.json` refreshed on `postToolUse` hooks, `trail-turn.mjs`, and `cli-trail-watch.mjs` transcript growth, expiring only after 1 hour of inactivity), remove the cross-connection `reapDeadPollers` sweep on `writeConnectionState` in `hooks/scripts/remote-control-state.mjs` so connecting a second Cursor window never terminates a quiet sibling window's poller, and add `hooks/scripts/close-on-end.mjs` (`closeCursorOnEnd` / `closeOnEndDecision`) wired into `devspec-remote-poll.mjs` and `devspec-remote-wait.mjs` to cleanly terminate the owning Cursor session when ended from the DevSpec UI (`end_reason: 'ui'`).

## 0.16.5

Add `hooks/scripts/commit-observation.mjs` (`preToolUse` and `postToolUse` on `Shell` / `Bash`) to observe direct Git commits and report newly created commit SHAs to DevSpec with the connection capability (`X-DevSpec-Connection-Capability`), add `hooks/scripts/pin-check.mjs` to validate `.devspec/project.json` after writes or edits and surface corrective feedback when malformed or missing `project_id`, and add `hooks/scripts/repo-link-nudge.mjs` (`hooks/scripts/devspec-scope.mjs`) to nudge once per conversation, project, and remote when a newly created or re-pointed `origin` is not yet linked to the pinned DevSpec project.

## 0.16.4

Materialize local room transcripts (`<connectionId>.<sessionId>.transcript.jsonl`) and room state (`<connectionId>.room.json` including `session_polls`, `still_to_discuss`, `active_session_plans`, `system_notices`, and `session_activity`) in `hooks/scripts/room-transcript.mjs` and `hooks/scripts/devspec-remote-poll.mjs`, add `hooks/scripts/room-unread.mjs` with separate `.read.json` and `.presented.json` watermarks, bounded oldest-first `read`, `postToolUse` unread counts, and one-shot `post_session_message` holds in `hooks/scripts/project-input.mjs`, and stop dumping `model_context` ahead of `owner_message` in `hooks/scripts/devspec-remote-wait.mjs` so sender identity and command body stay within Cursor's notification preview budget.

## 0.16.3

Admit owner-typed terminal turns with `report_pickup` (`local_activity_version: 1`, `local_turn: true`, and exact room attachment from `poll_connection`) using the connection capability in `hooks/scripts/local-turn.mjs`, `hooks/scripts/mirror-turn.mjs`, and `hooks/scripts/devspec-remote-poll.mjs`, complete that exact attempt on Stop, and ensure room commands and background wakes open no terminal turn.

## 0.16.2

Add per-connection request ledger (`hooks/scripts/requests.mjs`, `hooks/scripts/request-ref.mjs`, `hooks/scripts/own-connection.mjs`, `hooks/scripts/launch-guard.mjs`) and mechanical stamping in `hooks/scripts/project-input.mjs` for `connection_id`, `provenance_ref`, `request_ref`, and `local_turn` across DevSpec MCP calls, stripping model-supplied `request_ref`, opening/closing requests across `devspec-remote-poll.mjs`, `devspec-remote-wait.mjs`, `mirror-turn.mjs`, and `mark-explicit-reply.mjs`, and refusing writes and background launches on undecided multi-requester turns until disambiguated via `requests.mjs serve`.

## 0.16.1

Negotiate `system_notice_version: 2` in `devspec-remote-poll.mjs`, validate and wake on `server_notice` and `unlinked_commit_item_review` notices (with graceful degradation for unknown future notice kinds) in `remote-ingress-v1.mjs` and `devspec-remote-wait.mjs` (`REMOTE_WAKE_NOTIFY_PATTERN` includes `system_notice`), surface `register_connection`'s `github_identity` in `repository-context.mjs`, `remote-control-state.mjs`, and `fast-connect.mjs`, and update `skills/devspec.remote/SKILL.md`, `rules/devspec.mdc`, `README.md`, and `docs/remote-control/remote-control-cursor.md` for Protecting Intent (`waiting_for_ok` / Experiment branches, immediate action on clear user authority, Review decision tools, and the decision capture bar).

## 0.16.0

Cut over the Cursor plugin to the Tasks contract (`get_tasks`, `get_task`, `get_task_history`, `get_task_siblings`, `search_tasks`, `create_task`, `update_task`, `spin_off_task`, `supersede_task`, `link_tasks`, `unlink_tasks`, `reopen_task`, `surface_session_tasks`, `verify_task`, `task_id`, `task_ids`, and nested `task` responses) across `provenance-assistance.mjs`, hooks, skills, documentation, tests, and package metadata, with a scoped one-time normalization of transient pre-cutover `pending_stamps` entries that preserves active claims and nudged projects.

## 0.15.6

Extended `provenance-assistance.mjs` to inspect and stamp multi-line commits (`git commit -F - <<'DELIM'`, `git commit -m "$(cat <<'DELIM' … DELIM)"`, and readable/writable `git commit -F <path>` / `--file=<path>`), deny readable unreferenced commits when no active claim is held, and emit the bounded post-edit provenance nudge on both `additional_context` and `agent_message` without promising refusal or pointing at server-side reconciliation as a fallback.

## 0.15.5

Fixed held-message (`delivery_retry`) cursor handling in `remote-poll-acceptance.mjs` and `devspec-remote-poll.mjs` so a forward continuation cursor is never saved as an older-history `catch_up_cursor`, and added automatic recovery when the server refuses a pre-existing poisoned catch-up cursor.

## 0.15.4

Added the capability-bound `remote-control-state.mjs manage-poll describe|use` bridge beside `manage-plan` so attached Cursor connections can create and manage session polls without exposing connection identity or invoking directed-question turn machinery.

## 0.15.3

When an automation run is dispatched to a Cursor connection, the run prompt now passes `connection_id` to both `claim_automation_run` and `record_automation_run` and drops the retired `provider`/`model` instruction.

## 0.15.2

`manage-question-bridge.mjs` now accepts `keep_turn` on `create` so batched independent questions pass validation, and `scripts/setup-cursor.mjs` rejects `--token` on the command line in favour of `DEVSPEC_MCP_TOKEN`, standard input, or `~/.devspec/auth.json`.

## 0.15.1

When Cursor has several independent choices for the same person, it now asks them together instead of one at a time, so they can be answered in one sitting and in any order. A question that depends on an earlier answer still waits for that answer.

## 0.15.0

Cursor now tells DevSpec it is running the DevSpec plugin, and which version, on every request it makes to DevSpec: Cursor's own MCP connection and the plugin's background scripts (remote control, turn mirroring, the work trail, session plans and questions) all send `x-devspec-plugin: cursor/0.15.0`. DevSpec uses it to recognise agents that have the plugin installed; it changes nothing you can do today. The version always comes from the installed plugin. After updating, run `node scripts/setup-cursor.mjs --refresh` from the installed plugin so `~/.cursor/mcp.json` sends it too (your credentials and other servers are kept), then restart Cursor. Running `setup-cursor.mjs` for the first time writes it for you.

## 0.14.5

The remote-control guidance no longer describes DevSpec's retired conflict flags. It used to tell Cursor to rule on a `possible_conflict` with `resolve_action_item_conflict` and to preview rulings with `preview_conflict_resolution`; DevSpec removed all three, so an agent following it called tools that no longer exist. When one item replaces another, Cursor now previews it with `preview_supersession` and then calls `supersede_action_item`, asking first when the item that would close is someone else's work or the person has not shown they understand what would close. A memory or document flagged as possibly out of date is answered by fixing the record, or by saying it is still accurate. Whether either commits or is queued stays the served contract's decision. The commit check no longer looks for a `possible_conflict` field the server never sends. Update the installed plugin and restart Cursor to load this version.

## 0.14.4

Cursor now tells DevSpec which model it is running, so its card on the Agents page shows the model (and the effort setting, when Cursor reports one) even when it is not in a session. It updates each time you send a prompt. Update the installed plugin and restart Cursor to pick this up.

## 0.14.3

A commit may name more than one DevSpec item. The commit check no longer refuses a message carrying several valid `[devspec:<uuid>]` references; it checks each one and refuses only a reference that doesn't exist in the project, naming it. A malformed reference is still refused. Update the installed plugin to pick this up.

## 0.14.2

DevSpec now works out for itself whether an agent's work was unattended, so the remote-control guidance no longer tells Cursor to leave out a setting that no longer exists. Update the installed plugin to pick this up.

## 0.14.1

The remote-control guidance now tells Cursor that writing @ and a person's name in an answer in a DevSpec room notifies that person, if they are in the room or on the project. Update the installed plugin and restart Cursor to load this version.

## 0.14.0

DevSpec now shows Cursor only the DevSpec tools it should call. The connection plumbing that the plugin's scripts use (registering, polling, keep-alives, pickup and completion reports) no longer appears in Cursor's tool list. The plugin's server address now also declares the two plumbing tools Cursor calls itself, the offline heartbeat and detach in `devspec.remote-stop`, so those stay available. The remote-control skill no longer offers in-chat fallbacks for registering, attaching or polling when the plugin's scripts are missing; they ship with the plugin, so remote control needs Node.js 18+. Update the installed plugin, run `node scripts/setup-cursor.mjs --refresh` from it so `~/.cursor/mcp.json` gets the new address (credentials and other servers are kept), and restart Cursor.

## 0.13.36

DevSpec's personal settings page for your token is now the **Agents** page at `/settings/agents`. Instead of naming a path through the menus, the plugin now gives you a link to it. `npm run setup`, the more-than-one-key warning and the "no reachable key owns this connection" error all print the link for the DevSpec environment you're actually connected to (`https://app.devspec.ai/settings/agents`). If two keys belong to two environments, the warning links both pages. `DEVSPEC_APP_URL` overrides the app host. The README and the token prompt link to the page too, and call the other tools you reuse your token in "agents". How the plugin connects is unchanged. Update the installed plugin and restart Cursor to load this version.

## 0.13.35

- Remove unused post-launch connection wrappers left behind by the Launcher separation. Native host ownership, polling and wake-follow behavior are unchanged.
- Correct hook documentation to describe direct plugin-owned scripts, not the retired hook launcher. Update the installed plugin and restart Cursor to load this version.

## 0.13.34

- Remove the remaining operational descriptions of launcher-side fast-connect. The normal Cursor host is already running when its plugin connects; host wake/ownership safeguards remain unchanged.

## 0.13.33

- Remove bundled/shared launcher code, protocol installers, browser bridges and automatic setup. The optional standalone launcher now starts Cursor normally; the installed Remote skill owns connection setup.
- Keep native project-choice executable invocation inside the plugin without importing the retired launch script. Preserve wake/interaction contracts and native resume; remove obsolete launcher-generated prompt instructions.

## 0.13.32

Cursor investigation diagnostics are now local-only and off by default. `/devspec.debug` documents start/status/stop/export for one connection, automatic expiry, bounded private files and explicit redacted sharing. Tool/connect timing uploads have been removed, including their awaited network overhead. Plugin MCP timings and transcript append observations are recorded locally when enabled; unavailable host measurements and unknown gaps are stated rather than guessed. Safe ordinary server refusal logging remains separate. Update the actual installed plugin and restart Cursor; a source push alone does not activate new hooks.

## 0.13.30

Cursor's detached progress reporter now preserves safe failure categories in a private, bounded diagnostic log instead of losing them on discarded stderr. Shell timing events no longer include command text, and tool failures use a fixed label rather than error prose. Posting, polling, timeouts and resume behaviour are unchanged. Update the installed plugin and restart Cursor to load the new reporter; an existing process does not reload after a repository update.

## 0.13.29

Bundle launcher 0.3.1 to find npm-installed Pi from desktop services and return loopback errors to the existing handoff page. Update/restart the installed plugin to run the shared update check.

## 0.13.28

Cursor's submit hook now checks the generated shared launcher, including OS registration and readiness, without maintaining a separate launcher implementation. The manual installer delegates to the same path and retains Cursor's space-safe plugin pin. Cursor authentication and connection setup remain in the Cursor adapter; OpenCode's credential-bearing adapter belongs to its own plugin. Launch scripts no longer add an execution-policy bypass. Update/restart the installed plugin to load the change; source and package versions do not establish OS readiness.

## 0.13.27

Live remote answer turns emit per-tool timings into Axiom (`kind=turn_tool`) via the same Remote-control story / `/api/log` path as connect-phase timings. Cursor before/after tool, shell, and MCP hooks record duration without logging arguments or message bodies. Refresh the executing plugin copy (marketplace update or `--plugin-dir`) and restart Cursor so hook registration picks up the new scripts. Package version bump for cache refresh is a follow-up if the install path is version-keyed.

## 0.13.26

Session attachment and validated command responses retain refreshed project/machine rules, including explicit cleared values, without replacing the repository inventory. Both native MCP attachments and helper/launcher attachment paths update the same conversation snapshot. A remote command can name its complete immutable instruction-context file; the pointer travels with the existing command rather than creating a new wake. Existing cached installs still require their normal update/restart; staging development uses --plugin-dir.

## 0.13.25

Cursor now retains complete selected-project repository facts and existing project/machine rules from registration. Manual fast-connect returns them, and Cursor's native post-tool context supplies them to launcher-started or resumed conversations. Project switches keep separate conversation snapshots; unavailable information is not presented as an empty project.

Cursor's measured hook carrier limit is 10,000 characters. Larger context is preserved in a private, complete readable file with an explicit continuation, not silently dropped or reduced to an arbitrary number of repositories. Description and vision remain on demand. Update the executing plugin and restart Cursor; a staging checkout does not refresh an installed marketplace cache.

## 0.13.24

Choose a DevSpec project for one Cursor conversation with `/devspec.remote --project <name-or-id>`. Ambiguous names return project and organisation choices rather than guessing. `/devspec.project` offers details, separately confirmed folder defaults, and a fresh native chat when changing projects. Resumes keep their scope; changing a folder pin does not redirect existing conversations.

Refresh the existing MCP configuration with `node scripts/setup-cursor.mjs --refresh`, then restart Cursor. The server's opt-in tool namespace lets Cursor's input hook stamp scope, while its server-aware hook checks the destination. Normal clients keep the canonical catalogue; credentials and other MCP servers are unchanged. Node 18+ is required.

## 0.13.23

Registration and attachment now carry the executing DevSpec plugin version. Native MCP calls use Cursor's own `preToolUse.updated_input` field without making a permission decision; host version comes only from Cursor's documented `cursor_version`/`CURSOR_VERSION` values when available. Installed cache copies still require their normal update/restart, and a marketplace index alone is not evidence that a new plugin is running.

## 0.13.22

### Delivery evidence stays on action items, out of project memory

The knowledge-capture guidance your agent reads now draws one more line: what shipped, which commit and what passed belong on the action item, not in project memory — and a memory should hold what a future decision needs that the existing record doesn't already preserve. Shared project knowledge stays free of per-task status reports.

## 0.13.21

### The plugin names DevSpec's renamed settings pages

DevSpec's You → Connections page is now **You → Coding agents**, so the setup steps, the token prompt, `npm run setup` and the key-mismatch warnings now send you there to create or reveal your token. The remote-control skill no longer places your response style on the Account page, which has been split into Profile and Sign-in & security; it describes it as what you saved in DevSpec, and names personal agent rules the way the Coding agents page does. Nothing about how the plugin behaves has changed.

## 0.13.20

### A test catches a DevSpec tool name the server no longer has

A new test reads DevSpec's live tool list from a devspecv2 checkout beside this repo and fails if anything in this plugin names a DevSpec tool the server does not have. A tool renamed or retired on the server is then caught here, before an agent is told to call it in someone's session. With no checkout beside it the test skips; `DEVSPEC_V2_ROOT` names one. Nothing about how the plugin behaves has changed.

## 0.13.19

### A long answer typed in your own words reaches the agent

An answer you type yourself to the agent's multiple-choice question now arrives when it is longer than 200 characters. DevSpec accepts up to 1000, but the plugin kept its own, older copy of that limit and turned longer answers away. The plugin now leaves answer limits to DevSpec, so a future change to them needs no plugin update.

## 0.13.18

### Knowledge: the closest match is read, not automatically replaced; open questions are on Review

- Before writing a memory the skill still searches and reads the closest match in full, but no longer tells the agent to supersede it. A similar record may be the same decision, a change to it, a different one, or a disagreement; the agent records, supersedes, links or asks the owner as the comparison warrants.
- The skill names where open questions about records live — the project's Review queue — and the tools to preview a ruling, link related records and read an item's history. Who may rule stays the served contract's decision.

## 0.13.17

### A proposed change is accepted on the Review page

When a write comes back `queued_for_review`, the skill now says a maintainer accepts it on the project's Review page, under Proposed changes. It used to send people to a "Review tab", which no longer exists.

## 0.13.16

### Fleet Launch agents uses the same remote prompt as a single launch

Empty fleet prompts no longer fall back to a vague `Run the skill` line that
lets the model wander. Each spawn gets the same `/devspec.remote` (or Cursor
skill) shape as a single coding-agent launch, and when the handoff carries a
`sessionId` it attaches with `--session` like an in-session OpenCode launch.
## 0.13.15

### Fleet headed OpenCode opens a visible connect-client console

`--headed` under `DEVSPEC_FLEET_SETTLE` still exited after server health with a
stdio-ignored, windowsHide client — so Brandon saw Pi terminals and zero OpenCode
consoles even when handler.log said 2/2 ok. Fleet headed now opens a titled
`cmd /k` "DevSpec OpenCode" window for the connect client (same class as Pi);
settle still exits immediately after spawn.

## 0.13.14

### Fleet OpenCode no longer kills its sibling

Launch agents with 2+ OpenCodes in one folder shared a sessionless server pid
file, so the second spawn taskkilled the first. Fleet settle now keys pid/state
by the unique prompt-file stamp.

## 0.13.13

### Headed OpenCode fleet settle no longer hangs

Turning OpenCode headed by default made fleet Launch agents hang on the first
spawn: serve inherited the settle script's piped stdio, so `close` never fired
after `process.exit(0)` and Pi never started. Fleet settle never inherits now;
`runNodeLaunchSettled` resolves on `exit`.

## 0.13.12

### OpenCode launches headed by default

OpenCode was headless so the DevSpec work trail could be the visibility
surface. Launch agents made that inconsistent with Pi and Cursor CLI, which
open real terminals. Default is headed again; fleet still settles on server
health before the next recipe child.

## 0.13.11

### Launch agents Pi opens a visible terminal

Fleet fan-out was settling every tool through `runNodeLaunchSettled`, and Pi's
settle path spawned with `windowsHide:true` — so Launch agents reported ok with
no window. Only OpenCode still settles (SQLite ready-gate); Pi uses the same
visible `cmd start /k` path as session launch, and the settle script opens a
visible terminal if settle is still requested. OpenCode stays headless.

## 0.13.7

### Start local agents fleet no longer launches empty prompts

Fleet fan-out was hard-coding `promptText: null` for every spawn. Start local
agents handoffs also arrive with `prompt_chars=0`, so OpenCode exited with
"You must provide a message or a command" and Cursor skipped mechanical Connect
(empty body is not remote-connect), leaving stamp-only IDs. Spawns now resolve
a non-empty handoff prompt when present, otherwise the bare
`Run the \`devspec.remote\` skill.` default so each tool registers as sessionless
available capacity.

## 0.13.5

### Sender response style rides each remote command

The poller now negotiates `system_notice_version: 1` and `sender_style_version: 1`
(strict contract 1.5.0). When the server delivers `sender_response_styles` on the
command envelope, wait-follow attaches the matching notes as `sender_response_style`
on the `owner_message` wake event — resolved from whoever sent that message, not
from the connection owner at connect time. A preference edit takes effect on the
next command with no reconnect. Skill and remote-control docs point at the served
contract instead of claiming style is connect-only.

## 0.13.3

### The manifest now declares the variables `mcp.json` needs

`mcp.json` references `${DEVSPEC_MCP_TOKEN}` and `${DEVSPEC_API_URL}`, and the manifest
declared neither — a guaranteed failure on Cursor's marketplace submission checklist
("declare every `${VAR}` from `mcp.json` in the manifest schema"), and a worse install than
the one Cursor built: declared variables are prompted for at install time and editable later
under Plugins → Configure, so the token becomes a form field instead of a hand-edited file.
`DEVSPEC_MCP_TOKEN` is required; `DEVSPEC_API_URL` is optional and defaults to production —
the staging override stays ours, never the shipped default. The surface test that already
pins the three-version agreement now also fails if any `${VAR}` in `mcp.json` is undeclared,
and if a schema keyword outside Cursor's accepted subset sneaks in.

## 0.13.2

### The plugin was never installable from its own repo — a marketplace manifest was missing

`cursor-agent plugin marketplace add <gitUrl>` reported success and indexed the repo, and
the plugin still never loaded. Measured 2026-09-20: with `~/.cursor/plugins/local/` cleared,
a full `cursor-agent` run fired **no** DevSpec hooks at all, while the same run with a local
copy present fired them. Adding a marketplace is not installing a plugin, and nothing said so.

The cause is that Cursor discovers plugins in a marketplace repo through
`.cursor-plugin/marketplace.json` (it also accepts `.claude-plugin/marketplace.json`), and
this repo only ever had `.cursor-plugin/plugin.json`. A plugin manifest describes the plugin;
a marketplace manifest is what lists it as installable. Without the second file the repo is a
marketplace containing nothing, which is indistinguishable from a working install right up
until you look for a hook.

The version now lives in three files, so the release test checks all three rather than two.

### `marketplace update` does not update, and the README said it did

The install instructions shipped earlier the same day told people to run
`cursor-agent plugin marketplace update` to get a newer version. It doesn't work, and it
doesn't fail either: it prints `✓ Updated marketplace` and fetches nothing.

Adding a marketplace resolves the ref with `git ls-remote` and stores the **resolved commit
SHA**; the branch name is discarded, so a marketplace added from `main` retains no idea that
it came from `main`. There is nothing for `update` to re-resolve, and it re-fetches the same
commit. This bites customers, not just us — whoever installs is frozen on whatever commit was
current that second.

Updating takes **three** steps: remove the marketplace, re-add it, then reinstall the plugin.
Proven on 2026-09-20 by doing each half separately. Reinstalling the plugin alone reproduces
the commit you already had, because the install copies from the marketplace index. Re-adding
the marketplace alone moves the index but leaves the installed copy behind — and removing a
marketplace does not uninstall its plugin, so in between you are running one commit while the
marketplace advertises another, with nothing anywhere reporting the difference.

The README now says so, `--git-ref` is described as pinning rather than tracking, and a test
asserts `marketplace update` never appears inside a copyable code block again. Measured
against cursor-agent 2026.09.18-9a7762b.

## 0.13.1

### A conflict ruling can come back contested, and the skill now says so

The remote skill told agents that ruling `related` or `not_a_conflict` on a flagged pair
closes nothing and reverses nothing. That stopped being true when DevSpec added contested
rulings: setting aside the detector against work someone else has already shipped is judged
differently, and such a ruling comes back queued for a maintainer with the pair marked
contested rather than resolved. The skill now points at the served contract for that
decision instead of asserting one, tells the agent to read the ruling's `outcome` and to
describe a contested pair as contested, and mentions `preview_conflict_resolution` for
seeing the outcome before making the ruling. Settling plain conflicts yourself, and the
three cases that still call for asking first, are unchanged.

### Fix: the release test pinned a version literal and went red on every release

`scripts/session-plan-surfaces.test.mjs` asserted the manifest version equalled `0.11.2`
and that the changelog's newest heading was that number. It had been failing since 0.11.2
shipped. It now asserts the relationship those literals were standing in for: the manifest
ships the same version as the package, and the changelog's newest heading is that version.

## 0.13.0

### Authority is the served contract's, not this plugin's

The remote skill no longer describes an interactive write as carrying its own authority.
Whether a memory, artifact or rule change commits, is queued as a proposal, or is refused
is decided by DevSpec and served at `devspec://product/implementation-contract` →
`authority_contract`; the skill points there and keeps its own step: read each write's
`outcome`, and on `queued_for_review` relay the `proposal_id` and the reason, saying a
maintainer has to accept it before it applies. The manifest version now matches package.json.

## 0.12.0

### Playbooks are now Automations

DevSpec has renamed Playbooks to Automations. This plugin now uses the renamed tools
(`claim_automation_run`, `record_automation_run`, `get_automations` and the rest) and reads
the renamed fields in what the server sends it. It needs a DevSpec server that carries the
same rename; against an older server, automation runs are not picked up.

## 0.11.2

### Fix: a Connect agent could be answered but could not learn to ask

Directed-question guidance landed in `SKILL.md`, which a Connect launch never reads —
it loads the thin post-Live brief instead. That brief named `manage-plan` and not
`manage-question`, so an agent woken by an answer could still reply (the wake event
carries its own reply instruction) but had no way to discover it could ask a question at
all. The brief now names the bridge in one step, the same shape as the plan step, and a
test asserts every capability-bound bridge is reachable from it while the schemas stay
on demand.

## 0.11.1

### Fix: the test suite wrote into the repo root and a developer's real ~/.devspec

`ensureWakeFollowForConnection` had `spawn`, `findPid` and `resolveOwnerPid` injectable
and the filesystem not, so two tests that only wanted to assert the argv for a Windows
wake path also wrote a file literally named `C:\ProgramData\DevSpec\wakes\<id>.jsonl`
into the repo root — `path.dirname` does not treat a backslash as a separator on POSIX,
so the whole string became one filename in the working directory — and left a fake
`.wake-follow.log` plus a `.wake-follow.pid` holding a stubbed pid in the real
`~/.devspec/remote-control/connections/`. That pid file is not inert:
`findWakeFollowPidForConnection` reads exactly those.

The filesystem is now injectable through `io` (defaulting to `fs`) the same way
`persistConnectionCapability` and `appendAcceptedJsonl` already do, so the Windows path
is asserted end to end without touching disk, and a new test arms a follow for real
under a temp root so the POSIX path is exercised rather than merely resolved. A full run
now leaves the working tree clean and the real state directory untouched.

## 0.11.0

### Cursor can ask the person driving a session one question, and pick up their answer

When a decision is genuinely the driver's, Cursor can now put a question with choices in
front of them instead of guessing or stalling. The card sits above their composer; their
answer arrives on the wake tail already armed, and one call posts the reply and closes
the turn that answer opened.

The answer channel is its own lane and never a command: it cannot carry an instruction,
widen scope, or reach the room command, chat, dispatch or control paths. Cursor
advertises the channel only while it holds the capability the claim, the ACK and the
continuation all require, so a connection that could not apply an answer never leases
one. Each answer opens exactly one exact attempt — the acceptance ledger is read before
the attempt is opened, because opening one for an already-durable answer is itself a
duplicate effect — lands through the same lock-protected ledger the canonical lane uses,
keyed on the event so a redelivery with a fresh claim token collides, and is acknowledged
only after that. While the attempt is open only its own writer may finish it, and a reply
is never completed before the wake file proves the answer could reach the chat: the two
ways a Cursor turn previously ended up sealed empty or showing Working with nothing
working.

`question_answer` joins `REMOTE_WAKE_NOTIFY_PATTERN`, which is load-bearing rather than
cosmetic — Cursor only notifies the chat on stdout matching that pattern, so a wake type
missing from it is a room that reads Live and is deaf.

Delivery, leasing and completion authority remain the served
`devspec://product/interaction-event-contract`. Asking a question is not work evidence
and never stands in for claiming or recording an action item. 536 tests pass.

> Maintainer note: Cursor releases are versioned independently from sibling host
> plugins. The Cursor plugin manifest is 0.11.0. `package.json` remains protected
> at 0.8.0 in source and is bumped at publish time only.

## 0.10.0

### Fix: multi-window context must not reject canonical wakes

`validateCanonicalContextCarry` used `windows.every(validWindow)`, so
`Array.every` passed the window index as `policyVersion` and rejected the
second window. Wait then advanced past `owner_messages` without writing the
wake file (Dashing Beaver / empty terminal — item 81c46c1e).

### Fix: host wake-follow must not restart with `--from-end` on inject

`ensureWakeFollowForConnection` now reuses a live follow instead of
kill→respawn. Cold first-arm still uses `--from-end --follow`; recovery uses
`--pending --follow`. Stops Racing Turtle empty wake files when the poller
ensured follow immediately before `deliverOwnerMessages` (item 1badd088).

### Shared session plans stay connection-bound and survive Cursor reconnects

Cursor's remote poller now negotiates canonical ingress, delegated project scope,
and active-plan projection version 1 together. It strictly accepts the 1.3.0
active-session-plan inventory while preserving older strict parser tiers. Every
active plan in the attached room is available as advisory read awareness; the
projection never grants mutation authority.

Mechanical register negotiates a hidden per-connection capability. The trusted
helper captures MCP result `_meta`, stores the capability in a mode-0600
connection file, rotates it on reconnect, clears it on end, and sends it only in
the capability header for `manage_plan`. The raw value is never printed or put in
the global Cursor MCP configuration. `manage-plan describe` exposes the complete,
bounded schema only on demand; `manage-plan use` accepts plan mechanics on stdin
and derives identity from Cursor host state. Manual chats without a Cursor
conversation id use the minted-bond index only when one live attached candidate in
the current workspace is unambiguous; sibling candidates fail closed.

Static Cursor guidance now points plan timing to
`devspec://product/implementation-contract` instead of copying complexity-based
tracking rules. Routine work remains no-plan; qualifying plans use atomic advance,
authoritative revisions on reconnect, explicit plan id plus expected revision for
same-owner cross-plan work/adoption, and read-only treatment for other owners.
Cursor's native `agent --resume` and `local_session_id` behavior is unchanged.

> Maintainer note: Cursor releases are versioned independently from sibling host
> plugins. The Cursor plugin manifest is 0.10.0. `package.json` remains protected
> at 0.8.0 in source; bump it to 0.10.0 only as part of the signed VSIX/Open VSX
> publish step.

## 0.9.0

### Present commit references are confirmed without breaking offline work

A directly readable commit that already contains one well-formed DevSpec
reference now uses the purpose-built `validate_commit_reference` MCP tool. Only
a definitive `not_found` result refuses that commit; missing credentials,
timeouts, transport/auth/server failures, malformed responses, and uncertain
project resolution all allow. Unreferenced and newly auto-stamped commits make
no network call.

Linked worktrees now inherit untracked project `.cursor/mcp.json` and
`.mcp.json` credentials from the repository's main checkout, preserving their
paired endpoint and token ahead of home fallbacks. Alternate or multiple Git
message sources remain unreadable and pass untouched. The stable provenance
launcher also kills hung children after 10 seconds, discards partial output,
and exits successfully so Cursor's 30-second outer hook never becomes a local
work blocker.

### Commit provenance replaces mutation classification

Cursor no longer denies edits, tests, builds, arbitrary shell, worktrees,
delegation, or follow-through because a conversation has no active DevSpec
claim. The shell allowlist, repository-scoped mutation authority, and
post-edit stop response are removed rather than retained behind exceptions.

Cursor's structured `preToolUse` hook now assists only on directly readable,
quoted `git commit -m` messages in explicitly pinned projects. A valid full
DevSpec reference passes without a live claim; exactly one observed claim may
be appended with `updated_input`; multiple claims are never guessed. The
readable worktree shapes include both `cd <single-path> && git commit …` and
`git -C <path> commit …`. Opaque/history-producing forms and pushes fail open
to commit ingestion and analyzer recovery.

`afterFileEdit` has no supported response fields, so the optional one-time edit
reminder uses `postToolUse.additional_context` and says plainly that the edit
already happened. Existing remote control, trail delivery, session fallback,
permissions, and security controls are unchanged. Reload/reinstall the
extension to replace stale user-level mutation hooks.

> Maintainer note: `package.json` is protected and remains at 0.8.0 in source;
> bump it to 0.9.0 only as part of the signed VSIX/Open VSX publish step.

## 0.8.1

### Healthy turn close no longer looks like the agent crashed

The keep-alive poller called `report_complete` with no reason when the turn
marker cleared after a real reply. Staging treats a missing reason as an
old-poller stall and stamps the red "stopped before finishing this turn"
notice onto the leftover Working bubble. Healthy complete now sends
`reason: turn_end` (server skips abandon); a real max-turn stall still sends
`max_turn_ms`. Reload/reinstall the plugin after this lands.

### MCP HTTP calls no longer hang forever

Wait, mirror-turn, and `report_complete` used fetch with no timeout. A dead
gateway (HTTP 502 before `/api/mcp` logged) froze the poller and left DevSpec
showing Working for the rest of the hour. Non-hold MCP calls now default to 30s;
stall complete sends `reason: max_turn_ms` so the server can close the streaming
bubble.

Reload/reinstall the plugin after this lands. Source 0.8.0 already had the
resume-first owner-pid fix; machines still on 0.5.3 need this install, not a
reconnect of a hung session.

> Maintainer note: `package.json` is in `protected_paths`, so this version bump is documented here only — bump `package.json` manually before publishing the new VSIX.

## 0.8.0

### Cursor CLI Connect stays Live when the wait script is named in the prompt

Agents Connect puts `devspec-remote-wait` in the `--approve-mcps` prompt of the
durable `cursor-agent --resume` process. The Windows owner-pid walk treated any
command line containing that name as a throwaway helper, so the keep-alive
poller never started and DevSpec idle-timeout-disconnected the agent. `--resume`
hosts are durable even when later argv mentions plugin scripts; plugin scripts
and `worker-server` stay rejected.

### Nine skills removed — remote and remote-stop remain

`devspec.work`, `.create`, `.commit`, `.link`, `.help`, `.done`, `.brainstorm`,
`.session-brainstorm` and `.verify-connection` are gone from the command palette
and from `contributes.commands`.

A command must be a script, not a restatement. Connecting runs a deterministic
setup a model improvises badly; the other nine were a page of prose each,
telling a model to call one DevSpec MCP tool it could already see.

**Nothing was lost.** What those skills taught now lives in the MCP tool schemas
server-side, written once and reaching every host the moment it changes, instead
of copied into six repositories with no way to notice when one drifts.

**What you do instead is say it** in the Agent chat: *"Work on DevSpec action
item 4f2a"*, *"Work these in order: 4f2a, 9c1b, 2e7d"*, *"Log a DevSpec item for
the login bug"*. DevSpec's copy buttons emit exactly those lines, so copying and
typing produce the same thing — and a sentence works in any host with the MCP
server, which a palette command never could.

**`--plan` is gone with it.** `devspec.brainstorm` was the only route from
DevSpec to Cursor's plan mode, so `inferCursorAgentRunKindFromPrompt` no longer
returns a `brainstorm` kind; a stale prompt now reads as `work`. If plan mode is
wanted it should return as a deliberate feature, not as a leftover.

## 0.7.0 - 2026-08-17

### An agent reserves its work — nothing is dispatched to it any more

The server retired `get_assignment`, `acknowledge_assignment` and `resolve_assignment`, along with `get_next_work_item` (DevSpec item 1e455001). Nothing dispatches work to an agent, so there was nothing left for them to do: no batch to receive, no receipt to give, nothing to close.

One verb replaces them. **`reserve_work_items({ action_item_ids, connection_id })`** holds the ordered set you are about to work so no other agent takes one mid-run; then `claim_work_item` per item as you reach it. The batch closes itself when its last member is recorded, failed or released.

**`devspec.work` now reserves up front when handed several ids.** It has received one multi-id command since the multi-select work landed, while claiming them one at a time — so another agent could take the last id while it was still on the first.

**Read `skipped`.** An item another agent already holds comes back with a reason naming the holder rather than failing the call. Reporting the batch as yours anyway is how an owner ends up believing work is in progress that nobody has.

### Only the agent holding an item can release or fail it

`release_work_item` and `fail_work_item` had no ownership check at all, and `claim_work_item`'s compared USERS — which cannot tell two of your own agents apart, because a DevSpec token is account-wide. On 2026-08-16 a sibling connection released work another agent was actively on, leaving the item unclaimed while its reservation still said claimed.

All three now check the reservation against the `connection_id` you pass, server-side, so pass it. A stale hold is still always releasable with `force` and a reason — recorded as a takeover naming who did it, rather than reading like the holder handing work back.

## 0.6.0 - 2026-08-17

### `--unattended` is gone, and nothing replaced it

`devspec.work` took a flag that installed a mode for the whole session: never ask, never wait, auto-select the highest-priority match when a name was ambiguous. It read as a safety feature and was really a licence to guess.

Deleted: the flag, the `Mode:` line in the item header, every "interactive mode / unattended mode" fork, the batch-mode paragraph the poller injected into a dispatched assignment, and the two mode-specific contract resources — the served contract is now one document at `devspec://product/implementation-contract`. `devspec.remote`'s "batch mode overrides conversation mode" section goes too: working a batch never installed different rules, so resolving one clears nothing.

Nothing takes its place — no timeout, no patience window, no ask-policy. **Ask only what is not yours to decide** (never a detail the item's intent and criteria already settle), and **do not assume someone is waiting to answer** (before a claim, say what you need and stop; after a claim, fail the item with a precise reason).

Brainstorm no longer asks whether you want it: it runs when the invocation asked for it, and a plain work run skips it.

## 0.5.5 - 2026-08-14

### A quiet connection stays up while the host process is alive

- **Removed the 72h idle-disconnect.** The poller no longer stamps `idle_timeout` and exits after three quiet days. A connection lives as long as its Cursor process, unless you End it or run the remote-stop command. Item `4a74d001`.

## 0.5.4 - 2026-08-13

> Maintainer note: `package.json` is in `protected_paths`, so this version bump is documented here only — bump `package.json` manually before publishing the new VSIX.

### Improved

- **Cold Connect first ping:** argv is now an imperative `devspec-remote-wait.mjs --from-end` command. The model must not read the stamp/skill before that Shell call. Full stamp stays on disk for recovery (item 1586a9e4). Keeps the e949305f argv-vs-stamp split (no YAML `---` on argv).
- **Wait argv path with spaces (Sprinting Ibis):** when the extension lives under `C:\Users\Brandon Young\…`, Connect wait argv now junctions the plugin to `%ProgramData%\DevSpec\cursor-plugin` so `node <script>` has no whitespace. Cursor TUI wrap was splitting the quoted path and the model dropped quotes (item dc3fb0f5). Stamp `PLUGIN=` is still the real extension path.
- **Poller after powershell-ps1 resume:** child-tree owner walk waits 15s (was 2.5s) and treats `cursor-agent.exe` as a durable CLI owner. Ibis died ~3 min after attach because ensure-poller timed out before the agent process appeared (item 833df74e). Still never pins to powershell, `launch-cli-session`, or `Cursor.exe`.
- **Poller owner-pid is `--resume`, never `worker-server`:** the first cursor-agent `node.exe` in the CLI tree can be `index.js worker-server`, which exits while `agent --resume` stays alive. That fired `owner_gone` with the terminal still looking fine (Copper Sparrow, Azure Bison, Azure Raccoon — item 5c884554). Walks skip worker-server; Cursor.exe / powershell / launch-cli-session refusals unchanged.

## 0.5.3 - 2026-08-13

### Fixed

- **First dispatch after mechanical Connect was skipped (Emerald Ocelot):** wait `--from-end` seeked to EOF, so `owner_messages` the poller had already written (join chip is live before the model arms wait) were never woken. `--from-end` still skips `advisory_context` history; unread owner commands in the inbox are kept (item 1f177af4).

## 0.5.2 - 2026-08-13

### Fixed

- **Windows mechanical Connect died before `--resume` (Restless Owl):** fast-connect ran `ensure-poller` from `launch-cli-session` *before* the CLI agent existed. The owner-pid walk starts at the launcher (explicitly ephemeral) and `cursor-agent` is not an ancestor yet, so poller spawn refused, the launcher exited 1, and the connection left with no heartbeats. Register/attach/write-state still run before resume (join chip + thin Live stamp). The poller starts after `agent --resume` is spawned, anchored to a durable host in that child tree (`cursor-agent` node.exe / `agent.exe` — not powershell, `launch-cli-session`, or `Cursor.exe` the IDE) (item f099fc6e).

## 0.5.0 - 2026-08-11

### Removed — the `DevSpec Autopilot:` commands are gone; staged batches arrive at any idle connection

**Migration:** if you used **DevSpec Autopilot: Process next staged item** (or its queue flags), stage the items in DevSpec instead (**Stage for Autopilot** / approve a plan) and keep a remote-control session idle — DevSpec hands the batch to it. Status is the Agents page; stop is **DevSpec: Disconnect remote control**; history is the assignment and item record.

- **The extension no longer chooses its own work.** The three autopilot palette commands and their skills are deleted, and with them the `get_next_work_item` self-selection path; the server routes a staged batch to a connection and the plugin only works what it was handed.
- **Unattended is a mode, not a command.** The dispatch-protocol section of `devspec.remote` (step 8a) and the poller's injected dispatch text now state the batch contract explicitly: batch rules override conversational rules for the duration of the batch, a member that cannot be done safely is failed loudly with `fail_work_item` (never stalled on a question nobody is there to answer), and the connection returns to ordinary available capacity when the batch resolves.
- The extension *id* (`devspec-autopilot`) and rules marker keep their names — they are install identity, not the command surface; renaming them would break upgrades for no functional gain.
- No replacement command or flag is created. Same deletion across the Claude Code, OpenCode, Grok, Antigravity and Codex plugins under the same item (`3f2f390c`).

## 0.4.15 - 2026-08-11

### Fixed

- **Cursor CLI Show work stays thin:** Agents interactive `--resume` often never fires mid-turn hooks from `~/.cursor/hooks.json`, so `trail-turn.mjs` never runs even though it works when invoked manually. On attached owner-command pickup the poller now starts `cli-trail-watch.mjs`, which tails the bonded agent-transcript JSONL and posts throttled `phase=trail` while the turn marker is alive (item 63f3db87). IDE hook path unchanged.

## 0.4.12 - 2026-08-11

### Fixed

- **Windows Cursor CLI poller idle_timeout (no `agent.exe`):** owner-pid ancestry walk now treats `node.exe` whose CommandLine hosts `cursor-agent` (e.g. `AppData\Local\cursor-agent\…\index.js`) as a durable host. Name-only matching (`Cursor.exe` / `agent.exe` / `claude.exe`) missed Cursor CLI attaches that run entirely under node — `ensure-poller` refused to start, heartbeats never fired, and the connection left with `idle_timeout` ~90s later (Calm Kingfisher / item c57dc381). Ephemeral plugin scripts (`remote-control-state`, poll/wait, `launch-cli-session`) stay rejected.

## 0.4.10 - 2026-08-10

### Fixed

- **Ship OpenCode serve `--auto` removal into installs:** source already dropped unsupported `serve --auto` (item `79a01caf`) while keeping `--auto` on `run`, but the installed `0.4.9` VSIX still had the old launcher. This release packages that fix so cold launches bind again and permission auto-approve stays on `run` only. Pair with OpenCode plugin `0.3.8` (`permission.ask` auto-allow while bonded) so later `promptAsync` remote turns do not hang (item `1514baa3`).

## 0.4.9 - 2026-08-04

### Fixed

- **Windows owner-pid flaps (`owner_gone`):** ancestry walk now stops on durable Cursor hosts (`Cursor.exe`, CLI `agent.exe`, still `claude.exe`), not only Claude. Explicit `--owner-pid` that names a short-lived tool shell (`powershell` / `pwsh` / `cmd` / `bash`) is ignored so self-resolve can climb to the real host — passing tool-shell `$PID` was ending the poller mid-session (item f3a88333).

## 0.4.8 - 2026-08-04

### Fixed

- **Cursor CLI Working spinner stuck after reply:** re-arm wait with `--pending --after-reply` after posting the answer so the turn marker clears and DevSpec drops Working/dots. Cursor CLI often never fires the IDE Stop hook; plain `--pending` correctly kept Working mid-turn (68f7b30c) but left it stuck forever after the reply (fe456bf9).
- **Mirror hooks survive VSIX bumps:** `~/.cursor/hooks.json` now points at stable `~/.cursor/devspec/hooks/run-mirror-turn.mjs`, which resolves the newest installed `devspecai.devspec-autopilot-*` extension each run (2097651e).

### Read a memory before superseding it — search now returns a card

DevSpec's `search_memories` changed today: it returns a **card** (title, one-line summary, id, state) instead of the full memory body, because a 15-result search was returning over 600,000 characters. The full text comes from a new `get_memory` tool.

- **The instruction that mattered was the supersede one.** This plugin told the agent to search memories first and supersede the closest match instead of duplicating — a judgement made against full bodies yesterday, and against one-line summaries today. It now says to `get_memory` the match and read it in full first: a card is enough to choose WHICH memory you mean, not enough to justify overwriting an entry in the team's shared decision record.
- **Where the autopilot loop treats memories as hard constraints**, it now reads the binding ones in full. A summary states the decision; the body carries the qualifications and exceptions, and a constraint obeyed without its exceptions is how an unattended loop confidently does the wrong thing.
- **No `allowed-tools:` gate here**, unlike the Claude Code plugin, so `get_memory` was already callable — this release is about the instructions, not about unblocking a refused tool call.

Nothing else needs reinstalling for the DevSpec-side change: MCP tool definitions come from the server, so a reconnect picks up the renamed `body` parameter and the now-required `title` on `record_memory`.

Item `93a851b5`.

## 0.4.7 - 2026-07-29

### Improved

- **Faster Cursor CLI cold attach:** protocol-handler / CLI launches now embed the Cursor `devspec.remote` skill body (in addition to the `PLUGIN=` pin from 0.4.6). Web cold-starts were spending ~1–2 minutes globbing for the skill and often landing on the Claude marketplace copy; the agent now gets the skill inline and can register/attach immediately.

## 0.4.6 - 2026-07-29

### Fixed

- **Cursor CLI / IDE session launch mislabel:** protocol-handler launches now inject `PLUGIN=<extension path>` into remote-control prompts (same pin command-palette paste already had). Without it, agents often ran Claude marketplace poller scripts and every heartbeat overwrote the connection as "Claude Code".

## 0.4.0 - 2026-07-25

### Remote control — long-poll transport, and the room arrives with the command

- **The polling interval is gone.** One held `poll_connection` call replaces the old three-call tick (`heartbeat_connection` + `get_connection_dispatch` + `get_session_transcript`). The server holds the request open (~25s) and answers the instant something lands: **~2 requests/min instead of 8, and ~0 delivery latency instead of up to 15s.** Fixed intervals survive only as error/empty-turn backoff.
- **Room context is now delivered WITH the command.** A wake payload begins with a labelled `room_context` event — `owner_ambient` (your owner talking in the room, but not to you) and `room_context` (teammates, Dev, other agents) — followed by the command last. Previously advisory was written to a side file and reading it was an instruction the model had to remember; an agent could hold "1", "2", "3" on disk and still fail to answer "what's the next number?". Because a long-poll returns the instant anything arrives, the poller carries advisory forward since the last command so it is genuinely there when the command lands.
- **Reconnect arrives oriented.** A cold launch or a server-side reattach asks for the bounded catch-up window, writes it as advisory and seeds the carry buffer — so the first command after reconnecting already has the room. Already-answered history is still filtered out of the commands, so reconnecting never re-wakes a finished turn.
- **Commands state their addressee.** Every delivered command carries `addressed_to` (agent name · codename · connection id) and an `authority` stamp, and the poller **refuses** anything not addressed to it. Two of your agents in one room can no longer be confused for each other, and a misroute is visible instead of silent.
- Teardown is faster: a held request is aborted the moment the owning agent process dies, and every request now has a hard client-side timeout, so a dropped network can no longer wedge a poller with no heartbeat.
- Also picks up the Windows owner-pid resolution the shared layer gained in the previous release.


## 0.3.16 - 2026-07-24

### Remote control — never drop owner mail that arrives mid-turn

- `devspec-remote-wait` **defaults to resuming from `inbox_byte_offset`** (not EOF).
- Skill: **re-arm with `--pending`** after every wake. `--from-end` is first-connect only.
- Live bug: re-arming with `--from-end` after a wake skipped owner commands the poller had already written while the agent was mid-turn.

## 0.3.15 - 2026-07-24

### Remote control — agent-canonical, connection-scoped, session optional

- **Answers:** when attached, post via `post_session_message({ connection_id })` (server resolves current session). Sessionless: assignment / `report_progress` only — never invent a room.
- **Stop hooks:** busy/heartbeat + optional local_prompt only — **no** full assistant mirror as primary path.
- **`devspec.work --remote`:** defaults **sessionless**; optional `--session` / `--new` for a transcript.
- Skills state a **single** delivery path (no “if hooks fail also post answers” dual).

## 0.3.14

### Fixed

- **Remote-control PLUGIN pin:** `devspec.remote` / `devspec.remote-stop` resolve scripts from the installed Cursor extension (`~/.cursor/extensions/devspecai.devspec-autopilot-*`) and forbid Claude marketplace caches. Command-palette paste injects absolute `PLUGIN=<extensionPath>` so Agent attach uses auth-smoke / `ensure-poller` instead of hunting wrong scripts.

## Unreleased

- **README:** full rewrite — intro, Before you start, VSIX install, one-token connect (**DevSpec: Set MCP token**, account-wide + retrievable), verify, and the preserved "Open in Cursor" protocol-handler section.
- **Cursor CLI launch flags:** interactive rocket CLI now defaults to `--force --approve-mcps` for work (YOLO + MCP), and `--plan --approve-mcps` for brainstorm (no YOLO). Mirrors DevSpecV2 headless/resume policy.
- **Cursor CLI true launch (`surface=cli`):** signed `devspec://` handoffs can open interactive Cursor CLI (`agent`) in a terminal instead of Cursor IDE. Handler resolves `agent` on PATH, mints a chat via `create-chat`, stamps `local_session_id` for Resume, and never falls back to opening the IDE when CLI is requested. Missing `agent` opens the DevSpec error page (`agent_missing`).
- **Agent-authoritative remote-control "working" state:** the connected agent now reports `busy:true` on turn start (plus a turn marker) and `busy:false` on turn end/interrupt; the long-lived poller re-asserts busy while a turn runs so long turns stay "working" and an interrupted turn decays instead of stranding a phantom "working". Poller backoff gains a `dormant` (~hourly) tier and the idle-disconnect lifetime extends from 24h to 72h.
- **Remote-control turn mirroring:** ship `hooks/scripts/mirror-turn.mjs` + poller suite; on activate, merge `UserPromptSubmit`/`beforeSubmitPrompt` + `Stop` hooks into `~/.cursor/hooks.json` so local prompts post literally (`turn_kind=local_prompt`) without model mediation. Command: **DevSpec: Install remote-control mirror hooks**.

## 0.3.4

### Added

- **`devspec.remote-stop`** — disconnect DevSpec remote control and clear the Agents-page live indicator.

## 0.3.3

### Added

- **`devspec.remote`** — connect this Cursor agent as a DevSpec remote-control target (private Agents-page channel). Command palette: **DevSpec: Connect remote control**. Distinct from Claude Code's built-in `/remote-control`.

## 0.3.0

### Changed — `devspec://` protocol handler replaces always-on localhost bridge

- **Windows / Linux:** extension activation registers `devspec://` (per-user, no admin). No background daemon or login startup entry.
- **macOS:** keeps signed localhost bridge on port 42731 until a signed `.app` helper ships.
- Rocket handoffs use **short-lived Ed25519-signed tokens** from DevSpec `/api/cursor-handoff/sign`.
- Manual install: `scripts/install-protocol-handler.cmd` (Windows) / `install-protocol-handler.sh` (Linux/macOS).

### Added

- `DevSpec: Install protocol handler` command palette entry.
- `scripts/open-handler.mjs` ephemeral handler (`--url` mode).
- Optional `npm run handler:build-exe` for `bin/devspec-open-handler.exe` (Node fallback in `devspec-handler.cmd` when exe is absent).

## 0.2.0

### Added — Claude plugin parity release

- **12 skills** with dot notation matching Claude (`devspec.work`, `devspec.brainstorm`, `devspec.create`, `devspec.session-brainstorm`, `devspec.verify-connection`, `devspec.done`, `devspec.help`, `devspec.link`, `devspec.commit`, `autopilot.process`, `autopilot.status`, `autopilot.history`).
- **7 new command-palette entries:** Create, Session brainstorm, Verify connection, Done, Help, Link, Commit.
- **`devspec.verify-connection` ping mode** (`verify_agent_connection`) for git-free onboarding checks.
- **`npm run sync`** script (`scripts/sync-from-claude.mjs`) to regenerate skills from the Claude plugin commands.

### Changed

- Skill instructions synced from Claude plugin: worktree isolation, project resolution via `list_projects`, `record_implementation` / `update_action_item` APIs, implementation quality standards, per-repo branch maps, merge-integrate protocol.
- Renamed skill folders from hyphenated (`devspec-work`) to dot notation (`devspec.work`).
- `autopilot.process` is one-shot (no background polling) — Cursor counterpart to a single Claude autopilot cycle, with `--items=` targeted batch support.

### Not ported (by design)

- `/autopilot:start` / `/autopilot:stop` background polling loop — use Claude Code for continuous autopilot.

## 0.1.4

### Added
- **`devspec-verify-connection` skill** — proves the setup connection loop end-to-end. Given the setup-wizard verification UUID, it reads the per-repo branch map from `devspec__get_project_summary`, finds locally-cloned target repos by matching the `origin` remote, pushes a `chore: verify DevSpec [devspec-verify:<id>]` empty commit to each repo's target branch (reporting `pushed` only on a successful push), reports repos it can't find locally as `skipped: not cloned locally`, and posts every per-repo outcome via `devspec__report_connection_check`. Distinct from item verification — it never touches action items.

> Maintainer note: `package.json` is in `protected_paths`, so this version bump is documented here only — bump `package.json` manually before publishing the new VSIX.

## 0.1.3

### Added
- **Targeted run mode** for `autopilot-process`. Pass `--items=<uuid1>,<uuid2>,...` to the command-palette prompt to process a fixed ordered list of action items in one invocation, then exit. UUIDs are validated up-front (`^[0-9a-f-]{36}$`) — invalid values abort the run before any MCP call so nothing partial gets claimed or heartbeated. The startup banner adds `mode: targeted (N items specified)` and `remaining: M` lines so it's clear at a glance the runner is processing a fixed list rather than the live queue. A 409 on any item skips to the next; the rest of the batch still runs. Default behaviour (no flag) is unchanged.
- `Optional flags` input prompt on the **DevSpec Autopilot: Process next queued item** command. Empty input runs default mode (next queued); typing `--items=...` switches to targeted mode. The placeholder shows the syntax inline.

> Maintainer note: `package.json` is in `protected_paths`, so this version bump is documented here only — bump `package.json` manually before publishing the new VSIX.

## 0.1.2

### Added
- Preflight MCP availability check in `devspec-work`, `devspec-brainstorm`, and `autopilot-process` skills. Each skill now calls `devspec__list_projects` before any other action and aborts with a clear message if the DevSpec MCP server isn't reachable from the chat thread. Prevents the silent fall-through where code shipped to staging without the action item being claimed or linked.
- README "Troubleshooting" section covering stale chat MCP state, the most common failure mode after changing extension settings.

## 0.1.1

### Fixed
- `devspec.apiUrl` no longer defaults to a non-existent prod host (`https://app.devspec.ai`). The default is now empty, and users are prompted for the URL on first connect — preventing the extension from clobbering an existing working `~/.cursor/mcp.json` entry.

## 0.1.0

### Added
- Cursor extension scaffold (VSIX) with TypeScript source, esbuild bundling, and `vsce` packaging.
- Five command-palette entries for DevSpec skills: `Work`, `Brainstorm`, `Autopilot Process / Status / History`. Each loads its `SKILL.md` prompt and copies it to the clipboard for pasting into Cursor chat.
- `DevSpec: Set MCP token` and `DevSpec: Register MCP server in Cursor config` utility commands.
- Auto-registration of the DevSpec MCP server in `~/.cursor/mcp.json` on activation when configured.
- Settings: `devspec.apiUrl`, `devspec.mcpToken` (machine-scoped).
