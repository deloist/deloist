# Changelog

Format — [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions — [SemVer](https://semver.org/).

## [Unreleased]

## [0.6.12] — 2026-12-28

### Added

- **A bot studies your business before it starts.** When you make a bot you can tell it about the business: links, text, files (Word, Excel, plain text). Before it starts you see how many pages it will read and about what it costs. It reads only the sites you name, puts the essentials into memory and ways of working into skills, and tells you what it understood; correct it right in the chat. What one bot has studied, a new one takes without reading or paying again. With a subscription alone, without a Deloist model or a key, it does not work yet.
- **Programs made of tools.** A hundred letters or twenty pages go through one short program instead of one action at a time: faster and cheaper. Everything that is written or sent is asked about on one card with every row: to whom and what. The first failure stops the list. Payments, deletion, keys and anything under “Always ask” are still asked one by one. It is off: turn it on in the bot's settings (“Programs made of tools”), only for bots on API models and not in the cloud.
- **See what the bot does in a Windows program.** While a bot works in a program, a live picture of its window sits next to the chat: where the bot's cursor is, what it clicked, what it is doing now, and a Stop button. Start using that program yourself and the bot waits. Banks, passwords, consoles and Deloist itself are never shown.
- **Background jobs are seen through.** When a job ends, the bot picks up what comes next on its own: data collected — the table gets made. A busy bot finishes its turn first; if you stopped the job, it does not go on. No more than three times in a row without you, and the spending limits apply.
- **A “Background jobs” panel** in the chat's “…” menu: what is running, what is scheduled and what has ended.
- **A job survives a restart of the program.** Searching, reading, files and tables go on by themselves. If sending, paying or deleting was cut off and it is unknown whether it went through, the bot asks you instead of doing it again.
- **A routine checks with a script before it calls the bot.** The bot writes the check itself (a site, a file, anything) and you allow it once on a card. While there is nothing new the model is not called and no credits are spent. If the bot changes the code you are asked again. It does not work in the cloud, where there is no console.
- **Missed runs one by one.** A routine can be told to run every term that passed while the computer slept (up to 12 hours old), not only the last one.
- **Several browser actions in one call.** A bot can fill a form or press through several buttons at once: faster and cheaper. Cards and bans are the same as one by one. The bot stops after sending, paying or deleting, and at any surprise (a missing button, another page, a dialog).
- **A check before “done” in chat.** When you ask for a result — a file, a table, several things at once — the answer shows part by part what is done, what was not checked, and what did not work out and why. The app checks files and pages itself, with no new permission cards. The bot finishes what is missing on its own, twice at most, without repeating sends or payments.
- **A mini app under the answer.** A to-do list, a calculator or a comparison right in the chat: checkboxes, fields, sliders, a table and formulas count at once, with no model call, and what you enter survives a restart. It goes to the bot only when you press “Send to the bot” and see exactly what will be sent.
- **Site tricks add up on their own.** When a bot finds a way that works on a website after failing, it writes it down, and next time any of your bots gets it as soon as it opens the site. The notes stay on your computer only; you can read and delete any of them on the shared memory screen. Passwords, codes, emails and phone numbers are not written there.
- **Our website hints now update without a new app version** — by a signed list, like the skill store.
- **Skills that help.** The program notes whether a skill helped: from the check before “done”, your 👍/👎 and a correction such as “that’s wrong, redo”. Skills shows the score. After three failures in a row the bot rewrites its own skill and says so in one line; if the rewritten one keeps failing, it offers to delete it. Skills it did not write change only with your yes on a card, and nothing is saved after work that failed.

### Changed

- **A long conversation no longer makes you wait.** The bot writes the summary of older history ahead of time, after it answers, and uses it on the next turn. It first shortens old, large tool results: often that is enough and no summary is needed. The full text stays in the log.
- **New conversations and helpers are cheaper and faster.** A bot’s private chat, its team chat and its helper now start the request to the model with exactly the same text, so the provider serves that part from its cache. A helper on a different model does not share the cache.

### Fixed

- **The next step starts by itself again.** The 10-second countdown was reset whenever something happened in the app, such as another bot working: the ring filled up but the step never went. Now the ring fills, turns into a check, and the step goes.
- **Three next steps under every bot's answer.** Bots on Deloist models never offered them, and Claude, Codex and other agents rarely did.
- “What this turn changed” no longer lists the service files `AGENTS.md` and `CLAUDE.md` that Deloist writes itself. Your own files with these names show as before.
- **Posting to X works on the first try more often.** When X does not show the new post window at its direct address, the bot opens it with the button on the home page.
- A bot can no longer put a check command into a process step without your permission.

## [0.6.11] — 2026-12-22

### Added

- **Your credits and “Top up” are on the first screen:** at the right of the header on a wide window, on a line under it on a narrow one and on a phone. A guest of the trial sees “Sign up” instead of “Top up”. Under five credits a warm dot appears next to the sum.
- **Top up by QR code through SBP.** Choose SBP, point your phone camera at the code in the window and confirm the payment in your bank: the credits arrive by themselves. On a phone the payment opens right away, cards and other ways stay next to it.
- **The app checks what “done” means.** When a bot sets a goal or a routine it names the conditions: a file exists and contains what is needed, a command or test passes, a page responds. They show as one line, “I will check: …”. While a condition fails, the goal stays open and the run does not count, and you see which one failed. A command condition gets the same permissions as any command of the bot.
- **Claude and Codex bots can set goals too.** They had no goal tools before.
- **A goal keeps going until it is done.** Press Run and the bot takes turn after turn until the program sees the conditions are met. It stops when it needs you, after two steps in a row without progress, after 20 steps or 12 hours, at the token limit or on Stop; the card shows the step it is on and why it stopped.
- **A monthly routine review.** For each one: what it spent, when it last produced a result, and advice to keep, run less often, merge or remove it, with a button next to it. Nothing changes until you press it; a watchdog routine that stays silent while all is well is never advised for removal.
- **Started, not finished.** The daily conversation review notices something you said you would do and dropped, and shows your own words and a ready next step under the bot's answer — three a day at most. Take it on, snooze, discard or "never remind me"; nothing is sent by itself.
- **A repeating request can become a routine.** Ask for the same thing three times in an even rhythm and a ready routine with its schedule appears under the answer: "Yes" creates it, "Don't suggest this" is remembered forever.
- **A receipt for every action that leaves your computer.** Sent an email, published, booked or paid: a card appears under the answer with whom and what, from which account, what it cost and how to undo it. “Confirmed” shows only when the service itself answered, otherwise a yellow “not confirmed” and where to check. All receipts are listed in the bot profile under Permissions.
- **Facts from the web with a checked quote.** The bot links the phrase itself, so the page opens right on it. Deloist checks that the phrase is on that page: “not found on the page” if it is not, “not checked” when there is nothing to check against (a sign-in, a script, a page the agent read on its own). No extra model calls.
- **Four everyday skills in the catalog:** home rental contract review (risk table and what to ask to change), rental deposit recovery (what the landlord may keep and a draft claim), clinic bill check and job posting decoder. Based on Russian law and shown in the Russian interface only; not legal or medical advice, a claim is only drafted, never sent. If the bot cannot read a PDF, it asks for photos of the pages or the text.

### Changed

- **Claude Opus 5.6 and Sonnet 5.6** are in the Deloist models, next to 5.5. With your own Anthropic key a bot uses 5.6 until the list of models has loaded.
- **In the cloud and on the phone you top up right inside the app,** with the same form as on the computer instead of a page on the site.
- **The interface answers your presses and never flashes blank:** list rows and round buttons light up when pressed, a waiting sign shows while a screen opens, tabs and settings screens change softly, and the side panel on a phone slides away instead of vanishing. With reduced motion on in the system there are no animations.
- The small “Demo” and “Context” buttons are easier to tap on a phone.

### Fixed

- **Linux protection with the sandbox off.** Bot commands were parsed by Windows rules: a `/…` path could read the app's own files or delete things outside the bot's folder without a card. Paths, quotes, `cd` and `$` expansion are now read the way a Linux shell reads them, and the server's own environment (`/proc/…/environ`) can no longer be read with the file tools. The cloud version was not affected: commands are disabled there.
- The top-up window shows the packages and discounts again.
- Habits no longer repeat “Mark: …” under the habit name.
- On a phone a long bot name in an empty chat no longer runs over the header buttons, and the chosen settings tab is not cut off at the edge.
- The screen behind no longer shows through the field of the bot search window.

## [0.6.10] — 2026-12-21

### Added

- **See what a bot changed and where.** In the full view, while it works and afterwards: "Edited turn.rs +2 −2", several edits in a row as one line "Changed 15 files +268 −258"; press it for the files and their diffs, and a failed edit shows in red.
- **The changes card under an answer now lists files outside the bot's folder too,** with their full path. Files with keys never show a diff. Edits made by a console command outside the bot's folder are not listed.
- **Files on a server:** an upload by `scp` or `rsync` shows the server (alias, domain or IP, never the login) and the path on it. Other commands over SSH show the step and the server: what they changed is not known to the app.
- **DeepSeek sees pictures:** send a photo or a screenshot to a bot on DeepSeek Flash and it looks at it itself, nothing to switch on. The same goes for page screenshots from the browser.
- If the chosen model cannot see pictures (DeepSeek Pro, for example), Deloist says so in the chat and names a model that can.

### Changed

- **Background work and the queue share one line above the message field.** Press it to open the list: a running job has particles that gather and scatter and a ticking time, one that has gone quiet stands out, and a question mark means it needs your answer.
- **Bots hand long work to the background.** Give a big job and keep talking: the bot answers at once, an “In the background” line shows above the field, and the result arrives in the chat by itself.
- **A task one bot gives another now ends honestly:** «done», «couldn’t do it» with the reason, or «waiting for you» — not «done» on any reply. The bot that gave the task gets the reason too, to pass it on or ask you. «Waiting for you» sits in «Needs you», and answering the assignee’s question continues the same task.
- Bots on API models read faster: files, pages, memory and past conversations needed in one step are now opened all at once instead of one by one.
- **Choosing a model is compact:** a column of providers on the left, models in one line with their price on the right, one "Effort" button below that also holds Fast mode and Ultracode. "+" under the column opens the connection window right over the chat.
- The effort list ticks the level the model works at now; the separate "Auto" line is gone, it picked nothing.
- In "Free hand" mode a bot runs code on a page in its own browser without a card. Cookies, payments, passwords, deletion and your real Chrome still ask.
- Message reactions are drawn in the theme's icons, bot orbs have no glass rim, and fields have no heavy shadow.
- The "Save as process" button under every answer is gone. The bot saves repeating work as a skill by itself and uses it when the same task comes up again, with no timer. It offers a schedule only when you ask for the work at a certain time.
- A large photo is downscaled before it goes to the model (the original file stays as it was).
- **Settings are shorter:** four tabs instead of nine, the other sections are lines under "Program". The technical fields of models, images and the browser moved to "For developers".
- Every settings line looks the same: a sign and a name on the left, the choice or switch on the right; on a phone a wide choice goes under the name.
- Bots see images and screenshots without a separate switch: the app knows which model sees them. If it does not know and the model refuses a picture, it repeats the request without it.
- The app picks the temperature and the history length itself. One "Stay awake for the bots" switch instead of two, and one for updates: when off, it only tells you about a new version.
- "Report" and "Usage and limits" share one screen. While a new week is empty, the report shows the previous one.

### Fixed

- **A model, effort or speed changed in the middle of a conversation works from the next message.** Claude, Codex and other agents used to learn about it only after the program was restarted.
- A cut-off or garbled tool call is no longer run: the bot gets the real reason and retries or writes in parts. A call missing a required field does not start — before, writing a file with no content could wipe it.
- Bots read long documents to the end: files open in parts, and a long tool answer arrives with its beginning, its end and a note about what was skipped — before, the bot silently got only the beginning.
- A long conversation keeps what matters: when it is compacted, your first request and conditions stay in the summary, the summary is no longer cut mid-word, and an unfinished model answer does not replace the previous one.
- **The background memory pass no longer sends permission cards** and no longer picks up the bot's interrupted work.
- A bot no longer goes silent after "taking the next question": it does the step it named in the same turn.
- The glass effect no longer disappears for good after one slow start.
- The model, context, permissions and appearance windows are never empty, and the chat does not show through them; long lists fade softly at the edge.
- The other windows and menus are opaque too, and a long bot menu no longer runs off the screen: "Delete bot" is always within reach.
- On a phone, labels, tabs and tables are no longer cut off mid-word; delete buttons are red again.
- A permission card shows the command once.
- The daily token limit for routines counts only paid tokens: cache reads and subscription agents are left out, and a subscription bot no longer stops on it. The old one-million limit the program set by itself is gone; you can set your own in the settings.
- A bot no longer asks the same question twice: it sees that the card is waiting for you, and a cancelled question disappears.
- Every action in the "Worked for …" list has its own icon again instead of the same check mark; each action takes one line, and a press shows the whole command.
- The shield by the message field explains in plain words what is allowed in this conversation, and its text no longer runs past the edge.
- An answered permission card no longer gets squashed with its check mark cut off; it matches the cards around it.
- The message field is as wide as the conversation; "Conversation contents" moved to the chat header.

## [0.6.9] — 2026-12-20

### Added

- **Links in the chat show as cards:** title, description and picture, and YouTube links show the video cover. Linked video files play right in the conversation.
- **Reactions on messages** in bot chats and team rooms: 👍 👎 ❤️ 😂 🎉 🤔. The bot gets 👍 and 👎 on its answer as feedback with your next message.
- **"Rewind to here"** under a message: everything below leaves the conversation and the bot no longer sees it. Files and memory notes stay.
- **A message waiting in a busy bot's queue can go back to the message field** with its files and quote; Up arrow in an empty field takes the latest one.
- Before multi-step work the bot says in one line what it understood and what it is going to do.

## [0.6.8] — 2026-12-18

### Changed
- A bot's first turn is about three times lighter: rare tools (workflows, phone, habits and todos, goals, broker orders, media, bot and routine setup, browser devtools) are opened on request instead of being sent all at once. A trial guest's gift and your balance last longer; what a bot can do is unchanged.

### Fixed
- A browser trial guest no longer hits «top up your balance»: when the gift does not cover a step, Deloist says so plainly and offers free sign-up — one button, and 4 more credits.
- DeepSeek now thinks on low effort by default: faster and cheaper answers. You can raise it in the model settings.
- Resuming after the daily token limit no longer stops on the same limit; the «Change the limit» button on the pause card opens the settings, and new routines have no daily limit.

## [0.6.7] — 2026-12-17

### Added

- **The Habits tab is back in Tasks.**
- **A team menu in the sidebar:** team settings and “Add a bot” in one place.
- **Clicking a bot's orb opens its look and name.** Moving a bot to another team is in the bot's “…” menu in the list.
- Suggested starting tasks get a sign that matches their meaning — over 50 situations.
- **Settings → Program → Tools has the screens lost in the move to the new interface back:** the bot browser engine (Chrome, Obscura, Moli, with download and removal), the Deloist extension in your own Chrome (connect, code, mode per bot, browser choice when both Chrome and Edge are found) and the free server (sign-in with a code, placing bots, update and removal). PC only.

### Changed

- **The Deloist plan counts in credits instead of rubles:** the balance, model prices, the dock's limits, today's spending, bot budgets and the cloud server's price are shown as “124.37 credits”; the program learns what a credit costs from the site. The top-up window is clearer: an amount slider on top (rubles, credits and discount at once) and six packages below with up to 15% off. “What are credits?” is a short four-step guide that opens by itself the first time you look at the balance.
- **A calmer sign-in:** no separate language screen — switch the language in the sign-in window; glass only on the field and the “Get code” button. The offer is accepted with the code, and consent to data processing is asked only when Deloist is chosen.
- **Settings are one row of tabs** under the title (this bot, the program, profile, balance, models, services and more). On a PC the program opens in the Full view, a new install too.
- **A wider chat column,** the bot's messengers moved to the header: a messenger's dot is lava when connected and dark when signed out.
- “Bot screen” is now called “Bot browser”.
- The “Remembered” card shows a ring for 30 seconds and then folds into one quiet line.
- Deloist plan: one model at every level.
- The desktop dock: orbs stand without a pale backing; unread dots and the limit ring show on any wallpaper.

### Fixed

- **Old “Waiting for the human's decision on: action” notes no longer pile up in a bot's chat:** a turn whose card is already gone (the decision came as a message, the chat was cleared) is closed instead of hanging in “Needs you” for weeks. Such records from earlier versions are closed when the program starts.
- **When Antigravity runs out of quota the bot waits for the reset** instead of saying “the agent refused to carry out the request” and pausing the routine as an unknown error. “reset in 2 days, 21 hours” is understood too.
- Claude's plan limit (“You've hit your 5-hour limit”) counts as a limit, and “Can't reach the API server” as a dropped connection: the bot waits or retries instead of failing.
- **No Windows notification pops up for the chat you have open.**
- The context percentage is the share of the model's window, not of the compaction budget.
- The sign-in card names the agent and says where to sign in.
- The trial gift is called “5 credits”, not “40 rubles”; the phone in the profile is shown in the usual format.
- Which screens are used is counted again (anonymously): after the move to the new interface the count had been silent since 0.6.3.

## [0.6.6] — 2026-12-15

### Changed

- **A new language screen:** the living orb with a warm glow and two buttons; one press takes you on.
- **The desktop dock has the new look:** the same bots, chat, voice and answer cards in the glass style and the theme colours; the dock buttons appear on hover.
- “Read answers aloud” is gone from the dock chat menu: it never read anything. The “Read aloud” button under an answer works.

### Fixed

- **Cyrillic in bot commands is no longer garbled:** file names and output read as they are, including typographic quotes and dashes.
- **Images:** the bot no longer thinks the service is off when the Deloist plan is drawing; without a service it tells you what to do.
- **A key never goes to a site as its name instead of its value:** such a command is stopped and the bot runs it the right way.
- **Long object numbers (ads, for example) are no longer mangled in requests:** a rounded number is not sent, so the bot will not change the wrong object.
- **A service request says where it failed:** no such address, no connection, no reply in time, a wrong key, or you refused.
- **Switching engines no longer loses the work done:** if a turn breaks, its actions stay in the chat, and the next engine gets the files read and changed, the open plan items and the finished steps.
- **A bot names the engine it actually runs on:** the settings it reads now show its own model and fallbacks, not the team-wide model.
- **A routine after the computer slept** knows which scheduled time it is reporting for. Of the missed times only the latest one runs, so yesterday’s run is no longer lost because the one before it is more than 12 hours late.
- **A task with a file no longer reaches a teammate as a bare title:** the sending bot is refused right away and adds what to do with the file; the reply for a handed-over task shows the text length and the file list.
- Tasks waiting for a limit to reset are no longer reported as “interrupted by a program restart”: they are paused and will continue on their own.
- The “3 open tasks already” refusal now names the tasks holding the slots; when a question hits a teammate’s limit, the bot learns that a task can be handed over and will arrive after the reset.
- A bot now knows in advance that it cannot call a helper in a task from another bot, so it no longer wastes a call.

## [0.6.5] — 2026-12-14

### Changed

- **The online version can be tried without signing up:** a guest gets 10 RUB, and when it runs out the balance window and the bot invite them to sign up for another 40 RUB.
- **A calm first screen:** the bot's orb in the middle with a warm glow, three task cards and one glass input field; spare buttons are gone.
- **The bot's modes are one button in the field (“Asks first”):** it holds “Free hand” and “Auto-step” with explanations; switches are orange when on.
- **The model is chosen from the chat's “…” menu;** the header keeps one button.
- **Phone:** long text takes the full width, the microphone steps aside while you type, the sidebar closes with a swipe.
- The bot's folders and “Add folder” moved under “+”; the “Context” line sits under the field, a tap opens the numbers.
- **“Where to start” is five steps that show the strengths:** a schedule, a team, a ready file, memory, the phone.
- **No dead buttons in the online version:** no folders, bot screen or Google sign-in; where the desktop app is needed, it says so.

### Fixed

- **Two chats side by side:** the right chat's menus open above its own field, not the left one.
- The “+” menu no longer covers the input field; “Camera” shows on touch screens only.
- **Dark theme:** Discord and Slack icons are visible, faint captions are readable.
- With the settings list open the sidebar no longer cuts off the title or cards.
- The model window has no duplicate rows and names the model properly.
- The “No connection” picture shows offline; file search takes the full width; an empty chat has no second avatar.

## [0.6.4] — 2026-12-13

### Changed

- **Faster start:** the window no longer waits for the site to confirm the sign-in or reads whole conversations for the line under a bot; a spinner shows while the program opens.
- **Answers are formatted again:** tables with borders, headings, lists and links with site logos.
- The “Context” line sits under the input, without a button; rarely used sections of the side panel fold under “Settings and connections”.
- **File changes are a card under the answer:** the files with added and removed lines; a press shows what changed. The “Restore” button is gone.
- **The bot’s turns and actions are visible again:** what it said on the way stays in the answer, and the step list opens while it works.
- **On a PC the bot in the header is large and expressive again,** and the “Full” view has its right panel back: profile, memory, goals, files.
- **Choosing a model is simpler:** no filters, one company’s models stand together.
- The conversation contents button sits beside the text, not over it.
- “Read aloud” under an answer is an icon with a tooltip, like the other actions.

### Added
- **“Free hand”, “Auto-step”, the bot’s folders and the “Allowed in this conversation” shield are under the input again.**
- **Mark text in an answer to get “Quote / Copy”:** quotes gather in the input as “> ” lines and go as one message. The separate “Quote” button under an answer is gone.
- A broken-off turn can be resumed or cancelled right in the chat; answers show their time and how long they took again; your own messages have “Reply” and “Branch from here”.

### Fixed
- **The chat no longer jumps down while you read above,** and a draft with its picked files stays with its bot.
- **Back in the chat of a working bot you see its steps and text so far, and the timer goes on;** a model reconnect no longer doubles the answer, long silences are explained.
- A late answer to a bot’s question shows without service text; links and formatting work in your own messages; a path outside the bot’s folders opens in Explorer.
- The backup model in the header, budget and watcher warnings, the “Auto-step” mark, and the size and icon of sent files are back.

## [0.6.3] — 2026-12-13

### Added

- **A new interface on the phone and the PC.** The whole app is rebuilt in a liquid glass style and works the same on a small and a large screen: chat, bots and teams, processes with their canvas (by mouse and finger), models, services and settings.
- **Simple and Full views.** Simple keeps only the everyday things in sight, the rest is in the settings. Full puts the tools in the sidebar. Switch in “Settings → App”.
- **The bot learns from its day by itself.** Once a day the bot rereads its conversations with you and packs what is useful on its own: a way of working you corrected or asked for more than once becomes a skill (a new one or an edit of its own), corrections and preferences go to memory. Nothing to confirm: the bot's chat gets a "Learned today" line with a small Delete next to a new skill and Undo next to an edit and what was remembered. Rules from "always / never" are only suggested: you add them to the rules yourself. Such a review puts scripts into a skill only for a bot with "Free hand"; for the others it saves the text alone. This review used to work only with a model by API; now a bot on a subscription (Claude, Codex, Gemini and other agents) does it itself in a quiet turn. The switch is "Insights from conversations" in the shared memory window; the "Ask first" mode of skill learning still keeps skills from being saved without you.
- **Install it as an app** on iPhone, Android and PC, with its own icon and window.
- **An online trial in the browser:** try a bot without installing anything, the chat opens straight away.
- **“Where it runs”: this PC or the Deloist server.** A bot on the server is available from a browser and works with your computer off, and its routines and site watchers wake the server by themselves. Instructions, rules, memory and routines move with it; before the move you see what stays on the PC only, and the price.
- **The server connects with one button**, with no codes or links. The switch appears when you are signed in to Deloist and the server is available to you.
- **An Android app in RuStore**, as an update of the earlier Deloist app. A bot on the server notifies your phone about a card, a question, finished work or a failure.
- **Skills are folders with scripts.** A skill can now keep references and scripts next to its text: the bot reads them by full path and runs them from the skill folder, and when it saves a skill it puts scripts in and writes a detailed working procedure - order of work, exact commands, paths, what to do on failure. A skill imported from Claude Code or Codex remembers its folder, so `references/` and `scripts/` stay available to the bot. Undo brings back the previous files, deleting a skill removes the folder the bot created and never touches an imported one. The skills screen shows the folder and the file count.
- **Effects: Auto, Full or Light** — for weak computers and phones.

### Changed

- **A few things are not here yet.** Habits, the advanced process canvas, choosing the browser engine, “My main Chrome” and InstaBox come back in 0.6.4.
- **The cloud says what only the desktop app can do:** no social posting or bot-protected sites there. In the online trial a link to the app takes the place of routines and watchers.

### Fixed

- **«Send now» no longer knocks the bot off its task.** With agents that can't take a message mid-work (Gemini, for example), «Send now» stopped the turn with «Stopped. Not going any further.» and the bot dropped the task for the new message. Now it carries on with the interrupted work, taking your message into account.
- **Command output is readable.** On a Russian Windows, ping, dir and other programs produced replacement characters instead of letters.
- **A bot no longer stays “working” on your phone or another PC:** the finished answer reaches paired devices.
- **The microphone on the dock records again.**
- **Auto-step runs by itself again**, even with the window in the background: a ring next to “Recommended” fills in 10 seconds. Start typing or press Esc and the step won't go.
- **Gemini bots no longer ask permission to use their own memory.**
- **“Always” is offered only for `.env` files;** other key files (`credentials.json`, `*.pem`, `*.key`) are allowed for this conversation only.
- **No Russian is left in the English interface** after approval cards and in tool names.
- **A tab opened after the app restarts** shows a clear “session ended” page instead of technical text.
- **“Save as a process”** names the process after your request, not after the technical line that follows a card.
- **No more "Quiet" flashing in the chat.** The bot's quiet memory work after a task ("[memory] The task is over…" and the answer "Quiet") was hidden from the history but showed in an open chat while it ran. The window no longer shows it at all; approval cards from it still arrive as before.

## [0.6.2] — 2026-12-10

### Added

- **One more folder for a bot.** Add folder under the input field opens the usual Windows folder picker: the bot works there too without extra questions.
- **Sign in with a phone number.** Our bot in MAX or Telegram sends the code: open the bot, tap “Share my number” and enter the six digits. Next time the code arrives right away.

- **A lively background on the start screens.** Language choice and sign-in: a grid of squares lights up under the mouse, and a click sends a ripple across it.
- **Delayed bot actions.** A bot sets a tool call for later ("read the numbers in 24 hours", "pin a comment once the video is out"), and the app runs it itself, without a bot turn, with the same permissions. List and cancel in Reminders.
- **Usage statistics.** The app anonymously counts which screens and buttons are opened and where people get stuck on first start. No texts, messages or file names. The switch sits with error reports in Settings → Updates and about.

- **What a turn changed.** Under a bot's answer that changed files in its folder there is now “Changed files: N”: the file list, a diff for each and a “Restore” button that makes the file what it was before that turn. Needs git on the computer.

- **Report to an address.** A process or team tells your address when it starts, waits for a decision, finishes or hits a limit. A signing secret is optional.

- **Formulas in answers.** `$…$`, `$$…$$`, `\(…\)` and `\[…\]` in a finished answer are shown as formulas (KaTeX ships with the app and loads only at the first formula). Prices like “$5 and $10” stay text.

- **Diagrams in answers.** A `mermaid` block in a finished answer is drawn as a diagram in the theme colours, with “Show code” and “Copy” buttons; mindmap and architecture stay as text.

- **Date and time of a scheduled post in one step.** The app puts the date and time into the page field itself and checks the result: the time no longer sticks to the old value.

### Changed

- **The default model is DeepSeek Flash** instead of gpt-4o-mini: new installs and bots without a chosen model get it.
- **Buttons in the input field are one size**, and so are their icons.
- **In an empty chat the bot greets you large and centred**, then flies to its place in the header after the first message.
- **A simpler first start.** Instead of a team that interviews you there is one Deloist assistant and a big "How can I help you?": just type the task. You can still build a team with questions through New team.
- **A key file can be allowed “Always”.** A bot used to ask about the same `.env` on every run. The card now offers “Always allow here”: the rule applies to that bot and that file. An SSH key can still be allowed only for the current conversation.

- **A new code screen.** Six cells in one capsule: digits appear smoothly, the capsule shrinks to “Checking” and then “Done”. The Sign in button is no longer needed.

- **A simpler documents window after sign-in.** The whole card ticks the box, a ticked card is highlighted, one wide Accept button.

- **The welcome gift is shown:** the amount counts up and flies to the balance. The top-up window no longer opens by itself.

- **Getting started sits at the top left of the chat,** with a No thanks button. The balance window says when the welcome gift was already claimed on this computer.

- **The AI choice screen after sign-in.** One Start card with DELOIST AI, other AIs as tiles: install, sign-in and key appear only after you pick one.

- **Light theme by default.** Until you pick a theme yourself, the app opens light instead of following the Windows theme.
- **Auto-step is visible and waits for you.** A message sent by the recommended step is marked Auto-step; at most three go in a row, and while the window is minimised the step waits.

- **Bots spend less on reading settings.** A bot asks only for the sections it needs, and gets the long model list only when it asks for it.

### Fixed

- **Checking whether a program exists no longer looks like installing it.** A command such as `command -v npx` or `which bun` used to show on the card as “installs software (npx, npx)”. Now only a real installer run is called that, and each program is named once.
- **An agent no longer reads `.env` with its own file reading.** Claude Code and other agents read a key file through Deloist: the bot sees `{{secret:NAME}}`, not the token.
- **A late "Allow" no longer loses the action.** If a bot stopped waiting for a card, "Allow" runs exactly the action on the card and gives the bot its result.

- **Bots no longer stop with "kept repeating the same action" during ordinary work.** Clicks on different spots and waiting for a page are not repeats. If a bot is really stuck, the turn pauses with "Needs you" and says what repeated.

- **A tab you open is not handed to a bot.** If you type an address in the bots' browser window, the bot stays on its own page and does not act on yours. A tab opened by the bot's own click is reported in the reply (`opened_tab`), and the bot stays on the previous one until it switches itself.

- **The “Promised” list no longer piles up.** Your question is carried into one next turn and then closes; a promise with a time closes once that time has come. A repeat does not make a second item, and a web address no longer cuts a sentence into scraps.

## [0.6.1] — 2026-12-08

### Added

- **The bot works in Windows apps, in the background.** A new catalog connection — Cua Driver (MIT): the bot reads the windows of Calculator, Notepad and other apps and presses buttons by element name, without moving your mouse or taking your focus. For each app you choose Never, Ask or Allow; a card always comes before Send, Pay or Delete, and an action by coordinates is asked every time. Banks, government services, password managers, consoles and Deloist itself are closed, and the bot reads window text as data. "Stop bot in apps" is in the tray menu. Of 63 tools the bot gets twelve.

- **Train, plane and bus tickets.** Four skills in the store: the common booking flow plus separate ones for trains, flights and buses. The bot asks what you need, compares options, takes seat wishes into account and takes the booking up to payment; you pay yourself. The route, tickets and seat map are shown in the app window. Settings get a «Passengers» section: full name, document, date of birth and who they are to you. The data sits in the encrypted store; the bot sees the list without document numbers and gets a document only through a card that names the person and the site, even in «Free hand».

- **Fast checks through Gemini Decisions.** With a Gemini key in settings, a process "Condition" node gets a yes/no answer with a probability in one cheap call (threshold 0.5), and the step log shows that Decisions decided it. "Change check" asks whether a change matters for the bot's task before waking it: a confident "no" leaves the bot asleep and logs "skipped: unimportant change". When in doubt, on an error, over quota, or without a key, everything works as before through the regular model. On a free key Google may use the data to improve its products.

- **Bots read long pages in parts.** On a big page `web_fetch` returns the status, the final address after redirects and a section map (number, line, heading) with the start of the text — about 8 KB instead of a cut-off tail. The page stays in the program's memory for an hour; the bot can read what it needs without the network: by section, substring, lines, or a list of links and metadata. Short pages still come whole. The map idea comes from the open-source fastsh (MIT); the code is our own.

- **Several commands in one call.** The `run_batch` tool runs up to 15 independent commands one after another and returns each one's output and exit code: fewer round trips to the model. The rules are the same as for `run_command`; if a command needs an approval card, the batch does not run and the bot sends that command on its own. The idea comes from fastsh (MIT).

- **Big command output no longer loses its middle.** When the output of `run_command` or a `run_batch` command does not fit the reply, the bot gets the start, the end and the lines with error, warning, FAILED, panicked and similar (with line numbers), and the full output as a file in the bot's `command-output` folder; keys reach the file already masked, and old files clean themselves up. Claude Code and Codex agents get a hint in `AGENTS.md` about `run_batch` and piecewise `web_fetch`.

### Changed

- **A permission card no longer holds the bot.** Before, a bot that asked for permission stood still for up to five minutes and took nothing else. Now the turn stops at once and the bot is free: it answers new messages and runs routines, webhooks and team tasks. The card waits in the chat and in "Needs you" as long as it takes, including across a restart. "Allow" continues the same task: the app itself runs the action you were asked about, exactly once, and the bot carries on. If the bot is busy at that moment, the task continues right after the current turn. "Always" and routine permissions work as before. Bots on Claude Code, Codex and other agents, and in the browser, still wait up to five minutes for an answer: their action has already started.

### Fixed

- **Scheduled routines are more reliable.** When Gemini has no Google account, the turn says "sign-in needed" and waits for it instead of reporting "agent not downloaded" and pausing the routine on errors. A late "Done" on the "Your help is needed in the browser" card now continues the routine at once: before, the browser stayed with the human and the continuation waited up to five minutes. A wait the bot set itself ("measure in an hour") no longer vanishes silently when its routine is paused by errors.

- **X: a reply no longer lands under someone else's post, typing no longer turns into hotkeys, no duplicate journal rows.** Before typing, `browser_x_reply` checks the open post: no card with the target ID, an author different from the link in `to`, or a missing `expect_text` fragment is refused as `target_mismatch`, and nothing is typed. Previously the first card on the page was used when the target card was missing. Focus in the X composer is checked before every line: if it is lost and cannot be restored, the call is refused instead of letters becoming hotkeys. `x_log` no longer appends a link that `browser_x_reply` already recorded.

## [0.6.0] — 2026-12-07

### Added

- **Investing: skills and exchange orders at your decision.** The tool store has four skills: portfolio review, price and signal monitoring, Polymarket (read-only) and honest backtesting. A new "Investing" settings section holds the risk notice you accept once (the skills are not installed without it) and a T-Invest sandbox token. A bot prepares an order as a card (instrument, side, quantity, price, account, broker); it goes to the exchange only when you press "Send" yourself, even in "Free hand". Only the sandbox is connected for now: the money is test money. This is not an investment recommendation: you make the decisions and answer for them.

- **Charts and dashboards from a bot.** A window with candlesticks and volume, lines, entry and exit markers, SL/TP levels, KPI tiles and a table; a timeframe switch, a legend under the cursor, light and dark themes. A chat tool row has an "Open" button. The bot hands over data only, no code or HTML, and the size is capped. Charts are drawn by TradingView Lightweight Charts (Apache-2.0); its logo stays on the chart.

- **Brokerage account: read only.** The catalog has T-Invest and BCS (their official MCP servers). Issue the token in the broker's account as read-only: the servers' trading tools cannot be switched off on their side. Skills: "Brokerage account: read only" and "MOEX quotes and candles" (MOEX ISS and Alor candles, no key). The bot fetches data on your computer; Deloist neither stores nor redistributes it, and the exchanges' and brokers' data terms still apply.

- **New skills arrive without a release, and there are more.** Once a day the program fetches the signed skill list from the site (a GitHub mirror is the fallback), and the bot suggests new skills right away. 32 skills for sellers were added (Ozon, Wildberries, Yandex Market, niche research, review insights, China landed cost and more). The store and `find_tool` show community skills from skills.sh: we do not vouch for them, and they install only through a card with the full text, even in "Free hand".

- **"Save as process" under a finished turn.** If the bot did something in a turn (pages, commands, files), a button under it builds a process draft and opens it on the canvas: "manual" → a bot with the same steps → "output", with an "approval" where the bot would normally ask. Addresses and file names move into "Run fields"; passwords and keys never reach the process. The draft sits in Processes: check it, adjust it and run or delete it.
- **Word, PowerPoint, Excel and PDF documents.** The bot reads incoming `.docx`, `.pptx` and `.xlsx` as text and tables, and the file drawer previews them. It writes real `.docx`, `.pptx`, `.xlsx` (`=formula` stays a formula) and `.pdf` from Markdown: headings, lists, tables, pictures; the Embers kit colours by default, a brand set in a block at the top of the file. PDF needs a system font with Cyrillic and replaces pictures with a caption for now. There is a "Word and PowerPoint documents" skill.

- **Insights from conversations.** The shared memory window has a switch: once a day a junior model of each bot rereads the past day's conversations and adds to its own memory what you corrected and asked for more than once. It never changes your facts or rules (a rule it finds is only suggested), never saves passwords or keys, and every entry can be undone in the memory log. It is on from the start: the review spends a little money even while you are away and stays within the bot's monthly limit.

### Changed

- **Switching a bot's model hands the context over at once and continues a stopped task.** The "Context handed over" line appears at the moment of the switch. If the last turn stopped on a failure another model can fix (stuck, network, sign-in, limit), it continues on the new model; a finished task is never restarted.

- **"Next steps" no longer lose the countdown.** If an answer arrived while the window was hidden, the recommended step waits and the ten-second countdown starts when you return to the window (it does not start while the input box is not empty).

- **The bot's browser, X and Instagram are more reliable.** The shared browser queue has states and a job number, a card releases the browser while it waits for you, and several deletions in X use one card. In X the bot does not publish twice and checks the daily reply limit before the card; in Instagram it checks a reel's frame before uploading.

- **A helper no longer holds the bot up or "fails" for nothing.** A long errand runs in the background for as long as it needs while the bot moves on; when the helper finishes, fails or hangs (20 minutes without a single step), the bot gets the result as a separate turn. The helper card in the feed is one line: the errand, model, usage and state ("working", "in the background", "done", "error"), with the result line under it; click opens the steps.

### Fixed

- **The bot panel no longer freezes when it opens.** On graphics cards where the heavy avatar shaders were compiled on the fly, the window could freeze for tens of seconds (measured: 17.8 s). The shaders are now built in the background: the longest main-thread step is about 0.1 s.

- **Codex bots read files on Windows.** In read mode commands failed with an access error because of the elevated sandbox in the owner's personal Codex settings; the bot now runs without elevation: it reads its folder and writes nothing outside it.

## [0.5.7] — 2026-12-05

### Added

- **Next steps as a numbered list, and the recommended one runs by itself.** When an answer has follow-ups, the bot puts three steps under it; the first is marked "Recommended". Click a step, type its number ("2") or say it ("second"). After 10 seconds the recommended step runs by itself unless you pick one, start typing or turn on the mic; the answer to that step does not go on by itself. Turn it off with the "Auto-step" switch under the input, per bot.
- **A top-up bonus and a custom amount.** The balance window is rebuilt: tiles from 500 to 20,000 ₽ and a field for any amount from 100 to 100,000 ₽. From 2,000 ₽ you get 5% on top, from 5,000 ₽ 10%, from 20,000 ₽ 15%. The window shows right away how much lands on the balance. The bonus is shown on its own line, is spent first and cannot be refunded.
- **"Send now" for bots on Claude Code, Codex and other agents.** You can send a correction from the queue while the bot works: Claude Code and Codex take it right into the running turn, and the bot carries on with it. An agent that can't do that finishes the current step, stops, and gets the message at once as the next turn in the same conversation; the button's tooltip says so up front.
- **File search in the bot's files.** The "Files" tab has a search box on top: it searches names across the bot's whole folder and shows on the right which folder each match is in. Click opens the file or folder, Esc clears the search. The file list is denser, so more rows fit on screen.
- **The "Servers over SSH" Deloist skill works on its own, no install.** As soon as a bot goes to a server or you ask about a server, the app points it to the skill, and the bot reads it once per conversation. The work line shows "Deloist skill: Servers over SSH". With the skill the bot never hangs on a password prompt, runs long jobs so a dropped connection doesn't kill them, backs up settings before editing and checks the result, and asks you before deleting, rebooting or changing how you log in to the server.
- **You can see when a bot works on a server.** A command that goes to another computer through `ssh`, `scp`, `sftp` or `rsync` reads "Works on a server" and carries a server icon, both on the step and in the "Work" line at the top.

### Changed

- **Several messages while the bot is busy get one answer.** If you send a bot three messages in a row while it works, it reads them together and answers once instead of once per message. In the window your messages stay separate. Messages from different places (the app window and Telegram), a reply to a specific message, and voice versus text still go as their own turns, so the answer goes back where you asked. "Retry" after an error puts every message of the failed turn back in the queue.
- **Skills as an index, like Codex.** Each turn a bot gets only the names and descriptions of its skills and reads the one it needs once; what it read stays in the conversation. Turns with several skills cost less, and the work shows which skill the bot opened.
- **The account lives in settings.** Name, sign-out, data download and account deletion are now in the "Account" settings section, the desktop shortcut is in "General". The balance window keeps only what is about money: top-up, refund and prices.
- **A bot's rules and memory live in one file.** The rules from you are now the first section of `memory.md` instead of a separate `brain.md`: one field in the Memory tab. They still change only with your consent: the bot proposes a rule on a card, and an edit that skips the card is rolled back. Rules from `brain.md` move over by themselves; the old file stays next to it as `brain.md.old`.
- **A bot's own memory holds up to 20,000 characters instead of 8,000.** Each turn still gets only the rules, the "Всегда" section and entry titles, so turns cost no more.

### Fixed

- **The memory character counter in a narrow panel** no longer breaks into a column of two letters: the buttons move to the next line.

## [0.5.6] — 2026-12-04

### Added

- **Video and music through Gemini.** Bots make clips and music, and draw pictures from references or edit their previous version, with format, size and model to choose. Gemini voice-over does a two-voice dialogue and picks the language; deep research can be stopped.
- **Big files in Gemini analysis.** Video, audio and PDFs over 14 MB upload by themselves, no manual cutting.
- **An exact-size picture in one call.** Bots export PNG or JPG in the right proportions and size (crop or padding) without scripts.
- **Several files to several bots at once.** One call instead of ten; an identical file isn't duplicated as a "-2" copy.
- **Queries over CSV tables.** A bot finds rows by text and date and takes the last ones without reading the whole log.
- **Pictures made by Codex bots are saved to their folder** and shown in the chat with a preview — every one, even from a long series.
- **Real token usage of agents** (Codex and others) shows in Usage; it still doesn't count toward limits.
- **Time in browser answers.** A bot knows the current time with its time zone and doesn't spend a step on the clock.

### Changed

- **Each bot gets the tools of its own work.** X and Instagram tools only for bots about them, the browser up front only for bots that work in a browser. Less clutter in every model call (about 3k tokens per call for bots without a browser), and needed tools no longer get lost.
- **A bot's hints name only what it has** and say how to call it. Agent bots (Claude, Codex, Antigravity) got skills, pictures and Gemini tools.

### Fixed

- **Bots type into X, Instagram and Reddit fields again:** the text arrives whole and in order, and a clip goes into the post window instead of the avatar change. If a site doesn't accept the input, the bot gets a clear error at once.
- **A bot sees whether it's waiting for the person and for how long,** and knows when the person has answered. A screenshot of an animated page no longer fails on the first try, and the answer to a navigation names the page requests that failed.
- **A long task after an internet drop** waits for the connection up to 9 hours and continues where it stopped instead of starting over.
- **A routine paused because an account signed out** runs again by itself once the sign-in is back.
- **A bot writes its takeaways into memory again** after a task: the write no longer hangs for a minute.
- **An unknown model no longer breaks a bot:** saving it is refused, and an already saved one runs the turn on a working model with a log line. A continued session switches to the bot's new model.
- **Gemini bots:** thinking models no longer answer 400 after a restart or in long conversations, the bot gets the chosen reasoning effort, and Gemini 4 models are split into levels correctly.
- **An agent bot's turn cut by the agent's limit** no longer looks finished: it waits for you, and Continue knows what's done. Routine summaries aren't lost if the agent dies before answering; new tools reach the bot right after a role change.
- **Gemini over the API:** answers to parallel calls don't get mixed up, an unsupported reasoning level becomes the nearest one, and bots on AI Studio's OpenAI-compatible address no longer fail on the second step.
- **Codex bots** know that image generation takes at most 5 references.

## [0.5.5] — 2026-12-03

### Added

- **Helpers on cheaper models — the bot saves.** The bot hands simple work (finding, reading, extracting) to a helper on a lighter model of the same line — Haiku or Sonnet for Claude, GLM Flash for Z.ai, likewise DeepSeek, OpenAI, GigaChat and external agents — and checks the result itself. A helper never has more rights than its bot. The turn feed shows a "Helper" row; a click opens its live steps with a "Stop" button. Turn it off in the bot card: "Save: hand simple work to helpers".

- **Models for the levels update themselves.** "Strong", "standard" and "fast" come from your connection's model list, re-checked daily: a new version is picked up without an app update. Never from free to paid without you, never over a model you picked by hand.

- **All Deloist subscription models in the picker.** The list comes from the site with a description, price per million tokens and search; filters like "Understands images" or "Reads files" keep only what you need. Works offline from a saved copy.

- **Images through the Deloist subscription.** Without your own image service, bots draw through the subscription. A new "Image settings" panel above the chat sets the model, aspect ratio, resolution, format, seed and more, per bot.

- **Bot help: which model for which role** — orchestrator, code, writing, research, mail, bulk tasks; the rule is "the cheapest one that copes".

- **The bot's cursor on its screen.** An arrow shows where the bot clicks or scrolls, with a label of what it is doing right now. Typed text and passwords never appear in it.

- **The main bot can change a teammate's model** with a "Model: was → will be" card; in "Free hand" mode a model-only change applies at once.

- **Reply suggestions under the answer.** 2–5 buttons the bot proposes at the end of its turn; a press sends it as your message, Tab presses the first. Your own permanent "Quick replies" live in the bot's settings. Telegram shows them too.

- **Higgsfield: photos and videos with any of its models.** Sign in once on the Higgsfield site, and bots generate on your account's credits and bring the result into the chat. A skill helps pick the model and aspect ratio.

- **Site passwords inside Deloist.** Settings → Password manager → "Deloist passwords": stored encrypted on this computer only. The bot signs in with them through a card; the app types the password, the model never sees it.

### Changed

- **Gemini and Claude subscription limits last several times longer.** A session over 200k tokens restarts with a recap; routines, team tasks and reminders run in their own short sessions. Claude Code bots no longer load your `~/.claude` settings or unneeded built-ins: each request is half as heavy (46k → 23k tokens).

- **The program sets the memory compaction threshold** — the slider is gone; history stays within about 40k tokens.

- **No extra request at the end of a run** when a routine ends with an answer but without `finish_turn`.

- **The bot screen is bigger, with no black bars**; "Open native browser window" is now an icon in the header.

- **The "Gemini CLI" card is gone.** Google moved personal accounts to Antigravity on June 18, 2026; bots on Gemini CLI move to "Gemini" on their own.

### Fixed

- **Codex bots ask with cards again after a restart.** A resumed session opened in Codex's "Auto review" mode: the bot wrote to its folder without cards, and every risky action was checked by a separate Codex model, 22–57k tokens per check, about 6 million a week.

- **Codex bots no longer get the person's own `~/.codex`** — their MCP servers (Photoshop, Blender, GitHub, computer use…), plugins and ChatGPT apps. The bot has only Deloist's tools.

- **A key entered in a bot's card now reaches the service for Gemini, Claude Code and Codex bots** — they used to send a placeholder. The first time a key goes to a new site, a card names the key and the address.

- **Gemini limits are visible again** in the rings.

- **Thinking level for Gemini** appears in the chat model picker.

- **Bots can again remember notes with file paths** — a path was mistaken for a key.

- **A clear error when a bot leaves out a required field** in `bridge_call`.

- **A one-time routine accepts ISO time** in `once_at`.

## [0.5.4] — 2026-12-03

### Added

- **A bot no longer goes in circles.** When a bot calls the same tool a third time with the same result, Deloist skips the call and tells it to move on; the run shows “Repeat skipped”. After the fifth skip the run stops and waits for you. For external agents (Claude Code, Codex, Gemini) the run stops when one step repeats eight times with the same result.

- **Signed out of an agent account — one notice, and bots continue after sign-in.** When Claude Code, Codex or Grok is signed out of an account, Windows sends one notice per account with the number of bots waiting. Bots that stopped on it wait in a pause (the first one has a “Needs you” card) and continue on their own once the account is signed in again; the run shows “Signed in again — continuing”.

### Changed

- **An interrupted action is not repeated blindly.** A timeout or dropped connection on a step with an outside effect (an email, a send, a write) is now reported as “Outcome unknown”: the bot first checks whether it went through, then decides whether to repeat. After a restart such a step does not repeat on its own.

- **The “Work log” feed is easier to read.** Every step has a thin one-colour icon on the left that matches what it does (click, reading a page, search, file, command, memory, task, phone and so on); steps on a website get the service’s colour logo (Facebook, X, YouTube…) before the name and a clock before the time. Instead of the words “done” and “error” the right side shows a check or a cross (the word stays in the tooltip); “waiting for your decision” is still spelled out.

- **MCP servers connect on demand.** Any enabled MCP server (a local program or an address, including ones from the catalog) does not start until a bot opens its set or calls a tool, and it stops after a few minutes without calls. Each turn shows the bot one “Tool sets on request” line instead of the schemas of all tools; the app remembers the tool list on disk and drops it when the server’s settings change. The MCP servers screen in Settings now says “Connects on request”.

### Fixed

- **Keys and tokens are hidden in logs by their shape.** GitHub, GitLab, Google and Yandex keys, JWT tokens, passwords in URLs and private-key blocks are removed from command output, agent steps, the run journal and memory. Old records are cleaned once at start. Git commit hashes and UUIDs are left alone, and `DELOIST_*` variables no longer reach the environment of commands and agents.

## [0.5.3] — 2026-12-02

### Added

- **Bots write their own extensions.** When a tool is missing, a bot writes a small Node server in its folder and asks to install it: you see a card with the full source (and, for an update, what changed) and decide. An installed extension runs only from a copy checked by the sum of its files, so editing the bot’s folder after your “Install” changes nothing. In “Free hand” mode there is no card, but the install shows in the chat and in the action log. An extension is open only to the team of the bot that installed it (only you can widen that), costs no tokens in every turn, and starts only when a bot opens it; after 5 minutes without use the process stops. Manage it in the bot panel’s “Extensions” tab and in Settings → Agents and connections → Extensions: source, secrets, scope, “Turn off”, “Delete”. An extension is not isolated and runs with your rights: install only what you have read.
- **Bots can drive an Android phone.** Over USB or Wi-Fi (through adb) a bot sees the screen (numbered elements or a screenshot), taps, scrolls, types, presses buttons, and opens apps and pages. In every conversation the bot first asks with a card, separately for looking at the screen and for controlling the phone. “Always” is not offered. Bots never type passwords, never get past the lock screen and never open calls or SMS. While a bot works the screen stays on while charging and the setting is restored afterwards. Russian text goes through the ADBKeyBoard keyboard when it is installed on the phone. The phone needs “USB debugging”; `adb` is looked up in PATH, the Android SDK and the winget package `Google.PlatformTools`.
- **Bots on Instagram.** In its own browser a bot reads a post and its comments, searches posts by tag or word, looks at a profile and notifications, measures replies to its own comments and writes a comment. Every comment goes out only after your card, and a retry never posts a duplicate. The daily limit and the pause between comments are counted by the app.

### Changed

- **“Tomorrow at 10” means 10:00 in Russian phrases.** An hour without minutes counts as a time when the phrase also has a date or a repeat (“завтра в 10 позвонить”, “каждый день в 9”) or the hour ends the phrase. “в 5 минут” and “в 2 раза” stay numbers. So the “Remind me” button now shows up on an everyday phrase, without typing “10:00”.
- **The approval card shows what exactly you approve.** It used to show only the button label. Now it shows the dialog text and the values of nearby fields. Passwords, card data, codes and keys never reach the card.
- **External agents (Claude, Codex, Gemini and others) get all Deloist tools.** The agent sees the core tools right away, and finds and calls the rest, including extensions, through `bridge_tools` and `bridge_call`, without bloating every turn.
- **A bot keeps its own keys in the secret store**, not in a `.env` file in its folder. If a bot still asks to open a key file, the card names that file.
- **The “Working” line in the feed:** the live pixels sit left of the label and show the current step again; four new patterns were added.

### Fixed

- A finished turn no longer leaves an empty “Turn finished.” bubble with a blinking cursor in the chat.
- Bot screen: while the preview card is open the chat shifts aside instead of hiding under it. Bot orbs on the tabs are larger. While you hold control, frames arrive without delay.
## [0.5.2] — 2026-12-02

### Added

- **Signing in to Deloist is the first step.** After choosing the language the app asks you to sign in: by email, or with VK and Yandex in the Russian interface. Right after sign-in bots work on the Deloist model with no setup, and your own models connect in the next step. If you never signed in before, you will see the sign-in at the next start.
- **“Remind me” right from the message box.** When a phrase has a date with a time or a repeat (“tomorrow at 10:00 call Ivan”), a “Remind me” button appears next to the date chips. It sets a Windows reminder, and the message still goes to the bot as usual.
- **Git and Node.js in one click.** In the first chat the main bot explains why they are needed and installs what is missing with the “Install” button; “Not now” closes the offer for good. Git comes as the official MinGit build with a checksum check. You can also install them later in Settings.
- **Bots on X: queue, limits, notifications.** A post or reply can be scheduled: when it is due, the app shows you a card with the text, and nothing goes out without your “yes”. Posting limits are counted by the app and can only be changed through your card. Mentions, replies and new followers come in one call, and the account check reports a captcha or restrictions instead of working around them.
- **Gemini for bots with just one key.** The “Gemini API CLI” row in Settings installs Google's official client. Bots get images, voiceovers, transcripts of recordings, PDF reading and long research in the background; paid calls ask for permission.
- **Notion, Linear, Sentry and GitHub in the apps catalog.** The first three connect by signing in on the service's site, GitHub with a personal access token. The bot shows you every call to their tools first.
- **The bot's folder history, turn by turn.** The bot sees what each turn changed in its folder and, when you ask, restores a file the way it was before that turn.

### Changed

- **A new team starts with choosing the model.** First you pick the orchestrator model — the same cards as in “New bot”. The ready-made questions are gone: the orchestrator asks its own, with cards that carry answer options and a field for your own answer.
- **Date chips sit in the bottom row of the box.** The message box no longer jumps when a date appears in the phrase.
- **A question between bots is a question, not a task.** The recipient sees it as “Question from”, and the asker gets the answer itself, not “Run finished”.
- **MCP tools on demand.** Large tool sets no longer take up every turn: the bot opens the description it needs itself, and model replies keep their cache.

### Fixed

- **Computer sleep no longer ends a turn.** After a laptop woke up, a bot on an agent (Claude, Codex and others) used to get “The agent was silent for 20 minutes — turn stopped”.
- **“Connect” for catalog apps works.** The button used to say connecting would arrive later. Now YooKassa connects through an “Allow” card, and the key is stored encrypted.
- **The bot's browser is muted.** A video the bot opens for a task no longer plays out loud.

## [0.5.1] — 2026-12-01

- **Sign-in code from the bot's own mailbox.** When the code email arrives in the bot's own mailbox, the bot fetches the code and types it into the site field — the digits reach neither the chat nor the model. The site is approved with a card, just like a saved-password sign-in.
- **Memory that expires.** A fact or rule can be saved until a date: after it the entry leaves memory on its own, and the journal's Undo brings it back.
- **Memory per client.** A note can belong to a client or a conversation partner: it stays out of the everyday prompt, and the bot sees which clients have notes and how many, then opens one client's notes with recall.
- **The bots' browser stays out of your way.** The bots' browser window no longer pops up over your windows or takes a taskbar button; scrolling in the minimized window no longer freezes input on the site.
- **Chat history no longer breaks off.** For some bots the history stopped at an external agent's “remembered” step — now it shows in full.

## [0.5.0] — 2026-12-01

- **Every team tab on the bot screen.** The browser window shows the tabs of all bots in the team, each with the orb
  of the bot working in it. Click another bot's tab to open that bot's screen and watch it work. The screen of a bot
  that has no tab yet opens a new one instead of showing a teammate's tab.
- **Error reports reach the developers on their own.** A crash, a bot or agent that fails to answer, and an error
  in the window are sent to the Deloist server without your conversations, files, keys or passwords, so bugs get
  fixed without asking you. What exactly is sent is in the privacy policy; turn it off in Settings → "Updates and
  about" → "Send error reports".
- **Checks before answering.** A catalog bot can carry a short list of checks — safety, the person's state, memory, method and tone; before every answer it goes through them silently, in order, the chat does not show them; the list is in the bot's profile.
- **One waiting list.** The queue panel now shows which routines and tasks are waiting for a bot; you can remove them, and retry a failed turn from the same message. The app also picks up forgotten queues and closes a task whose turn broke off.
- **Done and failure do not rush to the phone.** An approval and a question arrive at once, while "task done" and "failure" wait 45 seconds and come only if the person did not look at that bot's chat on the PC: what was seen on screen is not repeated on the phone, and a dropped push does not spend the earlier rate limits.
- **Background work.** A bot can hand a long job to a hidden helper and go straight back to the conversation: the chat shows an "In the background" line with a Stop button, and the result arrives as a message marked "background" with a notification.
- **A question aside.** While a bot is busy, you can ask what it is doing without stopping or queueing the task: the answer appears marked "aside" and does not derail the main work.
- **Notifications for what matters.** An approval, a question, a finished task and a failure arrive as a Windows
  notification in the interface language, with buttons to answer. If the window is already open on that bot's chat,
  the notification does not repeat what is on screen.
- **An honest PC state and messages during sleep.** When a PC is offline, a phone and a second PC see "PC is offline —
  the message will wait up to 24 hours"; "The PC is asleep" appears only when sleep is actually known.
  Messages for an offline PC wait in a queue for up to 24 hours, survive a restart and go out when it returns; a
  notification says when one has been lost. The "Keep the PC awake while remote access is on" setting keeps Windows
  awake while remote access is enabled.
- **Notifications reveal no extra text.** A done toast carries no bot reply and a failure toast no raw error: the bot
  name plus "Task done" or "Error — open the chat" is enough. Delegated tasks and routines do not ring on every run.
- **Reply to an older message.** Any message in a bot chat has a "Reply" action: a quote with the author, the start of the text and the file count appears above the input field. The bot gets the reply with the quote and the same files, and the message stays quoted in the history.
- **Promises survive between turns.** When a bot writes "I'll check in an hour" or leaves a person's
  question unanswered, the app keeps it in the bot's "Promised" list. At the start of the next turn — even on
  another model — the bot sees what it promised and which questions got no answer, and checks first whether it
  is already done. A promise with a time wakes the bot with a reminder; a finished one is removed by the bot's
  tool or by a button in the bot profile. Promises also go into the context-handover summary for another engine.
- **English interface.** The catalog hides Russian-only services and teams (`regions`), dates, numbers and "2 hours ago" use en-US formats, and click-in-frame, external-agent and key-file cards no longer show Russian text.
- **A team turn survives a restart.** If the app is closed while a bot is answering in a team chat, it resumes the interrupted turn after launch: the answer appears once, not lost or duplicated.
- **Quiet reply from a CLI agent.** Agents without Deloist tools now receive the "nothing to report" rule and can answer `[ТИХО]`; such a turn reaches neither the chat nor Telegram.
- **The Services screen.** Telegram, Discord, Slack, mail and watchers are gathered on one settings screen instead of scattered items. Each channel shows its state: connected, needs setup, off or error. All watchers, a new email and a new item on a page, are in one list: what they check, which routine they wake, how many times they woke it and how many checks found nothing new. You can turn a watcher off, remove it or add a new one right there.
- **A broken watcher speaks up.** If a page asks to sign in or a mailbox does not answer, you get a notification; for a page there is an "Open the bot's browser and sign in" button.
- **Bots see services and settings.** A bot looks at channels, watchers, models and MCP servers without keys or passwords. It suggests a watcher or a service connection with a card: the watcher appears after "Add", and "Open" opens the connection screen where you enter keys yourself.
- **Deloist balance in your currency.** The sidebar shows the balance as a sum instead of a ring, in the currency of your
  Windows region (dollars, euros, tenge and other currencies) at the Bank of Russia rate plus 10 %, refreshed daily. Clicking
  it opens spend by bot and by day with a «Top up balance» button.
- **Bot budget and clearer spend.** A bot can get a monthly budget in tokens (for subscriptions) or in rubles (for keys
  and Deloist: you name the price of a million tokens, so the rubles are approximate), plus a cap for a single reply.
  At 80% you get a warning; at 100% the bot pauses with “Raise” and “Continue this month” buttons. “Pause everything”
  stops all bots until you lift it. Only a person in the window can raise a budget or lift the pause. The Usage screen
  now shows a month-end forecast and the price of a task.
- **The team lead hands out tasks itself.** A request in the team chat goes to the lead, who splits it and hands the
  parts to bots by role. If nobody fits, a card appears: "Do it yourself / Stop asking / Bring a specialist". If a bot
  fails, the lead asks "Finish it yourself?". A message with `@name` still goes straight to that bot.
- **A guest is a temporary specialist for one task.** Only a free specialist (from the catalog or a server) outside the
  requester's team can be a guest. A catalog specialist you do not have yet is called with one card, "Bring in from the
  catalog for this task": it is installed only after "Yes" and does not join the team; bots of your own team are no longer called guests. A guest leaves as soon as the
  result is handed in, and the question "Keep in the team?" appears. The "7 days idle" limit for guests is gone. The
  "Guests" chip has a tooltip, and the cross stops the guest's work and lets them go at once.
- **Team map.** The team screen has a new "Map" tab: bots as nodes, the week's task handoffs as links, a pulse on
  working bots and sparks running along a handoff in progress.

- **Bot fallback path and context handover.** A bot's settings can hold a list: a second account of the same agent,
  another engine, a model. When the main one is unavailable (limit, overload, refusal) the turn moves down the list;
  the mode is "Automatically" or "Ask me". The bot switches on its own only while it has done nothing outside, and
  returns to the main engine once it is free again. The new engine gets a short summary as its first message: the task,
  what is done, where it stopped, open questions. The same happens when you change the engine or account by hand. The
  chat shows a line "Context handed over: Claude → Gemini" that expands to the summary.

- **Telegram as a remote control.** A bot's permissions and questions arrive in the chat with buttons: the card shows
  exactly what the bot wants to do, and a permission has a deadline. A risky action takes two taps, and what can only be
  allowed on the computer can only be denied in Telegram. A repeated tap does nothing, and the buttons obey only you. A
  question with options is answered with a button, a free-form one by replying to the message. Photos, files and voice
  messages from the chat reach the bot as attachments, and a file the bot wrote during a task comes with the result.
- **"Needs you": snooze or remove a question.** A bot's question can be snoozed for an hour or until tomorrow, or removed
  on the spot without answering. A snoozed question stays quiet until the time comes, then returns.
- **Safe secret input.** A bot can ask for a key or a password with a card that has a hidden field, in the chat and in
  "Needs you". The value goes straight into the secrets vault: the bot and the conversation see only the name, and you
  never type the secret into Telegram.

- **First run without an AI and without signing in.** The "Your AI" screen has a "No AI yet: look at the demo" button: the app opens at once and you can connect an AI later. Before, with no installed engine or key there was no way forward, and if the list of engines could not be loaded the screen showed only an error.
- **An interview that does not wait for a model.** The orchestrator's first questions are ready-made: what you do, what to take off your plate, how often you need it, what needs your "yes". They work in the demo too. The model is needed only at the end, to build the team, and nothing is created until you press "Create". Without an AI the answers wait, and once one is connected a single button builds the team.
- **"Where to start".** The side panel has a checklist of five steps: the AI, a team, a first task, Telegram, getting acquainted. The marks follow the real state of the app, and when everything is done the checklist disappears; you can also dismiss it. The "first task" step comes with five starter tasks that need no connections.
- **"Get acquainted faster" brings skills over.** Skills from Claude Code and Codex are listed with the start of their text before anything is written; only what you tick lands in Deloist skills. Next to it: the Hermes import and a way to the Grok bots.

- **Tool store.** The catalog has a new Tools section: ready instructions for bots, starting with six for posting to
  X, VK, VK Clips, TikTok, YouTube Shorts and Instagram. A bot sees which tool fits the request and asks for it with a
  card; it is installed only after you press Install and only if the file matches the store's signed list. The same
  section adds a skill from a GitHub or skills.sh link, after showing you its text.

- **Several Claude, ChatGPT and Grok accounts.** The agent card can add a second and third account with a name such
  as "Work". The agent's own program does the sign-in; Deloist never sees a password or token. Each account has its own
  limit ring, a state of "Signed in", "Sign in again" or "Limit until …", and a bot can be pinned to an account in the
  model picker.
- **One limit notice per provider.** When several bots wait for a limit to reset, one message says how many are waiting
  and when the nearest reset is. Before, bots whose deadlines differed by a fraction of a second each sent their own.

## [0.4.13] — 2026-11-30

- **A warm installer window.** Setup runs in a window in the site colours: the lava logo, a heading, an orange progress
  bar with the percent and the current step.
- **Handing tasks between bots.** When the bot given a task cannot answer (engine sign-in needed, model error), the
  sender sees the real reason instead of "the bot returned no text". The task result is the bot's answer itself, not
  its "I will pass the result through finish_turn" line after the reminder to close the turn.

- **A quiet "Work progress".** While a bot works, the collapsed group is one line with the current step, no list of the
  last steps below it; steps show only when you open it. The agent step "Edit" gets a plain label.
- **"Copy" on a new answer right away.** The "Copy / Branch from here / Read aloud" row appears as soon as the answer is
  finished, not after the feed reloads.
- **Quote from a selection.** Select text in the feed to get "Quote / Copy" at the end of the selection; the quote goes
  into the message box as "> " lines and is not sent by itself.

- **Allow for a routine.** A card in a routine or process run offers "Allow for this routine": answer once and the next
  runs do not ask about this action on this site or folder again. It does not apply in chat or other routines and is
  removed with the routine. A team task gets "until this run ends".

## [0.4.12] — 2026-11-30

- **First run: "Your AI".** Right after the language the app shows the engines — Claude, ChatGPT, Gemini, Grok,
  DeepSeek, "Start free" through OpenRouter and the Deloist subscription — with "Ready / Sign-in needed / Not installed"
  and one button. A Deloist account is asked for only by the Deloist subscription. The screen has its own character art.

- **Ready teams in one click.** The catalog has a "Ready teams" page: ten sets named by the result ("Run social media",
  "Sort mail and bills", "Ozon/WB shop"…). "Add team" creates the bots and the room, routines arrive switched off;
  the same team is not installed twice.

- **Bots from the Grok community catalog.** A "Grok bots" catalog page: search thousands of bots from the open
  awesome-grok-bot catalog, paste a Grok bot link, preview, "Create bot". Open templates carry their full instructions,
  the rest are built from the description — the preview says which. The app does not download x.ai pages.

- **Catalog for Ozon and Wildberries sellers.** Four specialists: card content and SEO, unit economics, ads and bids,
  review answers. Keys only through connections; price, bid and answer changes start as a draft and an approval card.

- **Browser profiles with a proxy.** "Browser and security" has named profiles: an HTTP or SOCKS5 proxy with a login and
  a private mode (nothing is kept after closing). A bot picks a profile. The proxy password stays in the secrets store
  and is never given to the browser.

- **The phone pairs by QR code.** "Devices" shows a QR code and a one-time 10-minute link instead of typing digits, a
  remote access switch and the PC name. A QR pairing is announced with a notification right away. When a bot waits for a
  decision and the phone is closed, a push arrives without message text.

- **Mail: clear steps.** For Gmail, Mail.ru, VK Mail and Rambler the wizard shows where to get an app password, with a
  button to the right page, and after a failure says what to fix. Sign-in with Yandex connects the mailbox again: the
  app sent the mail server commands with the wrong line ending.

- **Icons in settings.** Every settings section and item has its icon; Telegram, Discord and Slack have their logos.

- **A calmer dock.** Orbs in the dock no longer squash or hop inside their circle; the dashed ring is gone.

- **OpenCode Go limits in "Usage".** The 5-hour, weekly and monthly windows come from the OpenCode agent itself with
  its own sign-in — no key in Deloist. Without a Go subscription the app says the provider does not report limits.

- **"Work progress" in plain words.** Agent steps are labelled in plain words ("Writes a file", "Runs a command")
  instead of internal names like "Execute".

- **Team pictures show in the feed.** Pictures and files from a team's shared folder show in the feed, and "Open"
  opens them in the lead's "Files" instead of "The file is outside the bot folders".

- **The "Compact history" button is gone.** History already compacts by itself before a turn when the window grows,
  and agents start a new session with a summary. The button is removed from the chat header, the bot menu and the dock.

- **Lines on the process canvas meet their connection points.** The canvas measured the points while a node was still
  animating in, so the line missed them. Nodes now appear without moving.

- **Balance refunds only in the Russian interface.** Under the deloist.com terms the unused balance is non-refundable, so
  the English account window offers no refund, and deleting the account asks you to give up the balance.

- **No hanging sandbox processes.** The sandbox check no longer leaves suspended processes behind.

- **Voice input understands English in the English interface.** Until you pick a speech model, the English interface
  uses Parakeet (English, Russian and 23 more languages) and the Russian one uses GigaAM. A model you picked stays.
- **The email approval card is fully English.** The From, To and Subject labels follow the interface language.

- **The Deloist mark is the lava icon.** The sidebar, the sign-in screen, the browser tab, the usage rings and the
  model picker show the app icon instead of the orange check mark. Builds from the public source get the same exe,
  window and tray icon.

- **Deloist in the Microsoft Store.** On Windows 11 with Smart App Control an unsigned program does not start at all.
  The Store copy is signed by Microsoft and installs without turning protection off. It keeps its data in
  `%LOCALAPPDATA%\Deloist\data`, gets updates from the Store and starts with Windows through the Store's own switch.
  The installer from the site stays as a second way.

## [0.4.11] — 2026-11-28

- **"Tasks & processes" — one button instead of two.** The routines window and the Workflows screen became one
  section with Tasks, Reminders, Habits and Processes tabs. A routine is now a small "schedule → bot" process: the
  same card, the same journal, and the canvas opens from the card when a longer chain is needed. A new process can
  be created from a phrase ("every weekday at 9 write a digest").

- **Routines moved on their own.** On first start every routine becomes a process with the same id, schedule, bot
  and quiet mode; the move does not fire a second run. The old settings are kept in `state.json.before-processes.bak`.

- **Process journal.** The Journal button lists every run: the answer, an error, "waiting for a decision",
  "skipped: computer was asleep" — and "Run again". A process paused by a limit shows until when, plus "Continue now".

- **More reliable bot steps.** Limit pauses, failure series and runs missed during sleep work in processes the way
  they did in routines. When the bot says "no news", the next step (Telegram, file, chat) sends nothing.

- **Reminders on their own.** They live in their own file, apart from processes. The task calendar can be
  subscribed to with the `.ics` link in the Processes tab.

- **Mail in one click.** The mail wizard recognises the service from the address (Yandex, Mail.ru, VK Mail, Rambler,
  Gmail and others). Yandex gets a "Sign in with Yandex" button: no app password, sign-in in the browser, the token
  is kept in the secrets store and refreshes itself. Signing in again with the same address updates the mailbox
  instead of adding a second one.

- **Process webhooks** check a secret from the secrets store (a token or a GitHub signature) — one implementation
  instead of two.

- **Dock:** no empty screenshot strip above the message field.

## [0.4.10] — 2026-11-27

- **PC screen on the phone (PC side).** Settings → Devices has a "PC screen on the phone" switch per trusted device,
  turned on by typing the device name. The phone can watch the screen, "Take over" control (bots wait) and "Return
  to bots"; after 5 minutes without touches the stream pauses. Revoking a device stops its stream at once. The phone
  page on `my.deloist.ru` ships separately.

- **Readable routines.** The bot's Routines tab and the routines window show the same card: title and buttons in
  the header row, the instruction at full width and collapsed to three lines — "Show in full" expands it with its
  paragraphs. Schedule, bot and last run are chips under the text.

- **Routines no longer pile up cards and pauses.** While a routine waits for an answer to a card, scheduled starts
  no longer add another card and chat line every hour. A routine keeps one limit pause that wakes once, and a
  routine paused for errors does not wake its old waits. A repeated pause does not write "waiting for the limit"
  to the chat again.

- **Clear agent action cards.** Instead of a bare "action", the card names what the agent wants to do (for
  example, open a page in the browser).

- **A finished task wakes the bot that assigned it.** When another bot completes a task, the assigning bot gets
  the result at once and carries on instead of waiting for someone to message it.

- **Gemini (Antigravity) quota is a pause, not an answer.** "Individual quota reached… Resets in 2h5m" now pauses
  the bot until the reset and switches to the fallback model, like other providers.

- **PC sleep no longer cuts a turn.** The agent silence watchdog does not count the time the PC slept.

- **Clicking an input field in the browser** hits the visible part of the field and focuses it, even below the
  fold.

- **Handing the browser to a human** (for example, a Cloudflare check) no longer ends in a tool error, and a
  routine does not stay silent while it waits for the human.

- **Low disk space.** If a turn fails while the data disk is almost full, the bot says so.

- **The bot's clock** counts quiet turns too: "N min passed" is no longer overstated.

- **Sidebar:** team members without the rail and indent, so names and previews get more room.

- **Agent update cards** show the installed and the new version: "2.11.0 → 2.12.1".

- **Gemini: one quota indicator per account.** The Limits screen no longer shows two identical rings for one Gemini
  account.

- **Cloud: files outside the bot's folder.** A cloud bot again gets a plain refusal for a path outside its folder,
  without a pointless "This computer" card the cloud would never carry out.

## [0.4.9] — 2026-11-20

- **Move bots between a PC and the cloud.** The bot menu and the Team screen can move selected bots to the cloud
  and back, or mark a bot "cloud only" so it never starts on this PC — including through delegations and workflows.
  The whole set travels: skills, routines, instructions, memory and access settings. Secrets are stripped, integrity
  is checked with a checksum, and repeating a transfer never duplicates bots. Oversized parts are skipped with a
  report and left on the source. Device-to-device transfers use the same authenticated channel as cloud commands.

- **Headless server build for Linux.** The `--no-default-features` build no longer pulls desktop dependencies;
  the server passes the voice tests and compiles without warnings.

- **Folder isolation in the Linux container.** Personal bot folders are created with 0700 and team folders with 2770;
  `tools/cloud/verify-isolation.sh` checks the permissions after deployment.

- **Avatar emotions for every event.** The event map now covers tasks, a successful delegation and an escalating
  level, so the avatar reacts to all described situations rather than only some of them.

- **Bot order and avatar state.** Bots can be reordered by dragging in Settings; a bot card no longer opens on its
  own until you click it; the avatar has a status dot.

- **Ember kit: messengers and limits.** Local icons for all 52 messengers, and usage amounts shown against the cap
  (`{spent} of {cap}`).

- **Catalog: agent behaviour checks.** All 41 catalog agents now fill in `behavior.require` and `behavior.forbid`;
  `tools/check_agents.mjs` validates 32 specialists.

- **Windows reminders.** Reminders are shown under the Deloist identity instead of the built-in agent.

- **File mode ("This computer").** A file on this computer outside the bot's folders (its workspace and project folders)
  is read and written by a bot only inside a folder the person allowed — via the "This computer" button on a one-line
  card. One click allows that one file; the card also offers "in this conversation" and "always allow here", remembered
  per folder and for this bot only. The allowed task resumes on its own, and an answer after a pause continues it exactly
  once. It asks in every mode, including "free rein"; nothing changes inside the bot's own folders. Secrets, keys and
  ssh-config are not opened by the card, as before; real paths are compared against the allowed folder, so a junction or
  symlink pointing outward gains nothing.

- **Linux archives in every release.** The GitHub release gets `Deloist-linux-x86_64.tar.gz` (the app with a window),
  `deloist-server-linux-x86_64.tar.gz` (server without a window) and `SHA256SUMS-linux.txt`; the README links "Linux (beta)".
  The server image of a release is published with its version number and `latest`.

## [0.4.8] — 2026-11-20

Bots on any model work without needless prompts, set up the page watcher themselves, and routines no longer pile up
pauses on a limit.

- **No needless permission prompts on Gemini or any other agent.** The program recognises its own tools by their secret
  name whatever format the agent uses: each format (GPT, Claude, Gemini) used to be added by hand, and on Gemini every bot
  action waited for a card, so unattended routines stalled. Plus one general rule, "what is not forbidden is allowed": an
  agent action with no command and no files asks only if it looks like paying, sending, deleting or publishing, or if the
  bot is in strict mode. Commands, files, keys, releases and the "Always ask" list are checked as before.
- **Routines do not pile up pauses on a limit.** While a model was on a limit, each routine term used to add one more
  paused run, and when the pause ran out they woke one by one every 30 seconds with "The limit has reset". Now a new
  routine term replaces its stuck run, so only one waits.
- **Pause time with a date.** When the run continues on another day, the program says "I will continue at 22.11 16:00".
- **Gemini with two accounts.** The "Gemini" entry offers only its own account's models; the second account's models are in
  "Gemini · <account>". Before, a model of the second account could be picked for the first and fail with "Unknown model ID".
- **The bot sets up the page watcher itself.** Tell a bot "watch for new posts" and it sets the page watcher on its routine
  (`create_routine`/`update_routine` with `watch_pages`), with no card and no addresses or selectors from you: the watcher
  only reads pages, like the bot's browser. Bots learn about it from their help and offer it to routines that check a page
  for something new. `list_routines` shows which routine has a watcher and its last error.
- The page watcher trims tails such as ";" at the end of an address or selector left by copying.
- Linux build: tests that check only Windows rules no longer run on Linux.
- A chat attachment is on disk before the program answers "saved": under load a bot could read an empty file. The run,
  decision and usage journals are written the same way.

## [0.4.7] — 2026-11-19

Routines wake the model only when there is work: page watcher, pre-run check, cron with a time zone.
The Linux server builds again, and Claude bots no longer lose their tools after an update.

### Routines

- **Page watcher.** On its schedule a routine opens pages in the bot's browser itself (for example
  `x.com/notifications` or a profile) and wakes the model only when new matching items appear. With nothing new
  the model is not called and no tokens are spent. The first check only remembers the items; each is handled
  once. Set it up in Settings → Page watcher: routine, addresses, item selector and a filter word.
- **Pre-run check.** A routine can have a check command: exit 0 wakes the bot and passes it the output as data,
  exit 1 means nothing new and the model is not called. Only the human sets it.
- **Cron with a time zone.** A routine schedule can be a five-field cron expression with an IANA zone
  (for example, `Europe/Moscow`); without a zone it uses the computer's time.

### Fixes

- **Claude bots keep their tools after an update.** The name of the Deloist tool set changed on every app start,
  and a continued conversation called the tools by the old name, so the bot decided it had no browser or
  routines. Now the name is one per install. Installing 0.4.7 changes it one last time.
- **The Linux server builds again** (0.4.6 skipped the Linux package).
- Cancelled browser requests no longer pile up in memory; a deleted bot's screen with its last frame is freed;
  the GigaChat uploaded image table is capped.
- A repeat build without changes no longer rebuilds the whole program.

## [0.4.6] — 2026-11-19

Fixes from the Artist and Marketer X logs: tasks reach the other bot, and errors are visible.

- **A card for the human no longer holds the bot.** While a card waited (a new rule, a question), handing a task,
  sharing a file and the browser got "browser action still running" for bots on Codex and Claude, so the Artist's
  pictures and the Marketer's tasks did not arrive. Now only the card itself waits; only browser actions go one at a time.
- **Tool errors of Codex bots are visible.** In the flow of work, Deloist tool steps of Codex showed empty: no
  arguments and no reason for the error. Now you see whom a task went to and why it was refused.
- **Own file by full path.** Browser upload and file tools accept a full path to a file in the bot's own folder
  instead of answering "path outside the workspace".
- **Claude bots see all tools at once.** Claude used to hide Deloist tool descriptions and call them blind, without
  required fields (a click without a number, a routine without a number, a specialist without a name).
- Browser keyboard: one key or one chord per press; the description and the error say so.

## [0.4.5] — 2026-11-19

Teams and a readable flow of work: you see what a bot is doing and whom it handed what; a bot belongs to one team
with a shared folder and browser; routines and tasks repeat like in the Deloist planner.

### Team

- **Team list on one level.** In the sidebar a team's bots sit in one row under it, the lead first with a small
  crown.
- **One bot, one team.** A bot can't be added to a second team. A bot that was in several teams stays, after the
  update, in the one it leads (among equals, the larger one); the others get a line about the move. History search,
  team memory, folders and the roster see only that team. «Bring in a specialist» offers specialists of the own team
  and free ones; undecided cards survive a restart.
- **Shared team folder and browser.** A team bot works in `workspaces/team_<id>`; personal `memory.md`, `brain.md`
  and the program-built `AGENTS.md` and `CLAUDE.md` stay with the bot. A member's files are copied into the shared
  folder once, on joining, without overwriting. Agent instruction files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and
  similar) can't be written there; scripts and autorun files need a card. In the shared folder a bot can change or
  delete teammates' files without a card — it is a shared folder.
- One team browser with shared sign-ins; each bot has its own tabs and can't see or touch another bot's tab. While
  waiting for a card a bot doesn't hold the browser. When the browser owner leaves, the shared browser closes, another
  member becomes the owner, and the leaver keeps its own profile.

### Hand-offs

- **One way to hand work over.** The synchronous `delegate` is gone: a hand-off is always a task (`assign_task`), the
  sender doesn't wait, the result comes back as one update. A task may have a deadline; when it passes, the sender gets
  a line. A short question to a teammate is `ask_teammate`: answered in the same turn, at most two per turn; at most 8
  hand-offs per request of yours.
- Other bots' results arrive as data, not instructions. The sender's rights (mode, «always ask», chain folders) travel
  with the task and survive the queue and a restart.
- **Hand-offs in full view.** The «Hand-offs» window: who handed what to whom, state, deadline, who started it (you,
  a routine, a bot), tokens, result and files; «Cancel» for any open one. «Needs you» shows «Done while you were away».
  A result file is a card with «Open».
- **Bot tasks in the to-do list.** A «Mine / Bots / All» switch; when creating a task — «Assignee: me or a bot». A task
  assigned to a bot goes to it as your message when due, and the bot's result is written into the task. A bot can't use
  the to-do list to assign a task to another bot.

### Chat

- **Human step labels** for every tool, without `mcp__…` and service `ToolSearch`; the step's target (file, site,
  query) next to it, secrets hidden.
- **Short chat.** After a turn its steps fold into one line «Worked 29 s · read 2 files, searched 3×»; the last 6 stay
  live while it runs. A hand-off is one card line for the requester: to whom, state, «Stop», result folded after
  1400 characters.
- **Claude Code helpers are visible.** When a Claude Code bot calls its own subagent, the chat shows «Helper: …» with
  its state (working / in the background / done) and its steps on expand.

### Routines and tasks

- **Repeats like in the Deloist planner** — one rule for routines and tasks: every day, weekdays, every Tuesday, every
  2 weeks, a day of the month, the last day, «3rd Saturday», «last Friday», once a year («3rd Saturday of September»).
- **«Start from a date»** and **«Once»** for routines: a routine doesn't wake before the date; a one-time routine turns
  itself off after running. Bots set these as fields instead of hiding a date in the prompt. Old «time + weekdays»
  routines are converted automatically.

### Rights and files

- **«What the bot may do without asking»** on the bot screen, in plain words: mode, sites, messengers, what is always
  asked.
- **An «Always ask» list** (commands, sending, publishing, payments, deleting, passing files, changing bots): works in
  any mode and along the whole hand-off chain, is not overridden by «always allow» rules; only you can change it.
- **One attachment layout:** copies from other bots go to `attachments/<date>/from-<bot>/` and are removed after
  30 days; your own attachments are never removed.

### Mail

- **Mail as a bot channel.** IMAP/SMTP mailboxes (Yandex, Mail.ru, Gmail, your own server); the app password is kept
  in secrets and never shown to the bot. A letter becomes a task only from a trusted sender and only with a DKIM/DMARC
  signature verified by your mail server; other letters are data. Sending without a card — only to allow-listed
  addresses and at most 20 an hour; a new address gets a card with the full text. A routine mail trigger wakes the model
  only when a matching letter arrives.

## [0.4.4] — 2026-11-18

Tasks now get finished: restarting the app, a model limit, a switched-off computer or a silent human
no longer cut the work short.

### Added

- **Resume after a restart.** Every run — from your message, a routine, a goal, a team task, a webhook —
  is saved before it starts, and steps land in the chat as the work goes. After a restart, an interrupted run is resumed
  once on its own with a note "you were interrupted at step X". If the interruption hit while sending, publishing, paying or running an unfamiliar
  command, the bot repeats nothing by itself: the run waits in "Needs you" with the buttons "Resume" and "Cancel the run".
- **A limit means a pause until reset, not a failure.** When a subscription or key limit runs out, the bot writes "I'll continue at 14:00" and
  continues on its own, even after a restart. A fallback model is tried first. Unattended work
  pauses already at 95% of the subscription window, a live conversation does not. A daily or monthly token cap pauses until the reset.
  One notification "N bots are waiting", and a "Resume now" button.
- **A bot can wait:** "I'll continue in 30 minutes / at 14:00 / when the webhook arrives" — with no process left hanging.
- **A clear result for unattended work.** A routine, goal or team task ends with a result: "done / continuing /
  needs you / couldn't / nothing to report", plus a note for the next run; a bot that drops the work halfway
  gets one reminder. Watchdogs: three identical replies in a row and 20 minutes of agent silence stop the run.
- **A missed run is caught up** according to the routine's rule: "run the latest one" (up to 12 hours late) or
  "skip"; other missed runs get a single line in the log. The computer does not go to sleep for an hour before a run.

### Changed

- **A permission card no longer refuses after 5 minutes.** With no answer, the run stops and waits in "Needs you",
  the card survives a restart; a later "allow" resumes the run and lets exactly that action through once.
  After 2 hours — one reminder.
- **Every stop comes with a reason:** network, sign-in needed, check failed, stuck, the bot was busy. A network failure before the
  first change is retried automatically after 1, 5 and 15 minutes; after changes — a "Retry" button. A routine no longer
  gives up after a day: after errors it runs less often, and after three unrecoverable ones in a row it pauses with a "Resume" button
  and a single message. A routine waits for a busy bot for no more than an hour, and a run lasts no more than 3 hours
  (a goal — 12).
- The message queue after a restart is no longer paused; team tasks are no longer lost after 6 hours.

### Fixed

- A bot's Chrome left open from a previous run no longer breaks routines with the error "DevToolsActivePort did not
  appear": the app connects to its own window.
- `deloist run` and MCP no longer show "Sign-in needed…" or a pause in place of a successful reply.

## [0.4.3] — 2026-11-17

### Added

- **Bot memory as plain files.** The bot's folder holds two files: `brain.md` — the rules you approved, and
  `memory.md` — everything the bot remembered on its own. Both open and can be edited in the bot's tab as plain text, and go into
  each of its runs. Earlier personal facts and `MAIN.md` were moved over automatically.
- **Reply right from a Windows notification.** A bot's question with options and a "allow once / deny" request
  are closed with buttons in the notification, without opening the chat. Dangerous actions from a notification can only be opened or
  declined.
- **The app icon is Lava's fireball.**

### Changed

- **Limits show real numbers.** A bot's ring on a subscription takes the remainder from the subscription itself, rather than guessing from the
  error text. The reset is shown in plain words ("resets in 3 h") and with a mark of how fresh the data is; after a reset the old
  number no longer lingers. The daily routine cap is visible only when a routine has really stopped, and a bot's monthly cap is in the ring with
  the reset date.
- The orchestrator's summary after "Create" arrives in the team chat.
- Memory review no longer spends the daily routine limit.

### Fixed

- If `brain.md` is edited behind the app's back, the bot notices and shows a card; the bot cannot write `memory.md` and `brain.md`
  with an ordinary file write.
- An agent that does not report limits is no longer restarted every 30 minutes just to check them.
- The open build no longer has the "Devices" and "Other PCs" screens that led nowhere.
- Removed old memory paths, the "one step lower" hint (the model below was always the same) and disabled code.

## [0.4.2] — 2026-11-17

### Added

- **New memory for bots and teams.** Each team has its own memory: the team's agreements and knowledge are seen only by its
  members, while the shared memory is for things about you personally.
- **Rules go into instructions, not memory.** Tell a bot "always…" or "add to the rules" — it shows a card
  with a one-line rule, and after "Apply" the rule is in each of its runs.
- **A `MAIN.md` file in the bot's folder** is always in front of it: current tasks, criteria and where the working files are. In the
  "Files" tab it comes first.
- **A bot finds past conversations** — its own and its teams' — even after an app restart or history compaction.
- **You can see what the bot remembered and where:** a line in the run with the name of the fact, the place and a "Cancel" button.
- **The orchestrator knows its team** — who is in it and what they are doing — and once a day reviews the team's memory: merges duplicates,
  fills in what is empty, suggests rules.
- **"Always in the run"** for a memory fact: a pinned fact goes into every run in full, the rest as a single line and
  picked by topic. Personal memory in a run became about two thirds shorter.

### Changed

- Memory review after a task works even without a Deloist balance: through a connected model or a quiet run of the bot itself.
  If the review fails, the bot says so in the chat once a day.
- The bot records facts about you only with your verbatim quote. Neither the bot nor the memory doctor changes your entries, and
  what you deleted is not learned again.

### Fixed

- After an app restart the bot continues the previous conversation instead of starting with a short recap.
- Saving to memory no longer loses details and no longer waits for a browser action to finish.
- A bot script holding the app's key can no longer edit or roll back memory, change the profile or launch the doctor.

## [0.4.1] — 2026-11-17

### Added

- **A new look, "Embers".** A warm orange accent instead of blue, glossy buttons with a thin edge, a soft glow
  only on the active element. Three colors: orange, a warm neutral and red — only for errors and deletion.
- **Our own dropdown list and menu** with search and groups instead of system ones — identical throughout the app.
- **Smooth motion:** the selection slides over, windows fade in; the Windows "reduce motion" setting is respected.
- **The dock and limit rings** in the new style: dark coal at the screen edge, the limit as a lava arc.

### Changed

- Chat, the sidebar, workflows, "Tasks and automation", the catalog and settings are built from one set of
  elements: buttons, fields and lists are the same size and look everywhere.
- Bots append data rows to their own files and run safe read-only commands without extra cards.
- A bot's cloud browser goes to sleep after 5 minutes of idleness.

### Fixed

- Routine cards are no longer rejected with the error "confirmation mode changed".
- The update waits until the old copy of the app closes, and only then deletes it.

## [0.4.0] — 2026-11-17

### Added

- **Bots don't depend on a switched-on computer.** A free Instabox server in a couple of clicks: the card
  "Connect a free server" in the sidebar and the "Cloud" screen in settings. Bots reply in Telegram
  even when the computer is off.
- **Device linking through deloist.ru.** A phone and another computer connect to the app with a pairing code:
  the "Devices" screen, the "allow device" banner, sections for other PCs in the sidebar and a chat with their bots.
  Everything is encrypted on the devices, and actions from another device require your confirmation by default.
- **Server mode** for an old laptop: the app starts without a window and keeps the system from sleeping.
- **Team orchestrator.** On first launch the main bot asks what to take off your plate, looks for ready-made
  bots in the catalog and assembles a team right in front of you.
- **Team screen** with a diagram of members and a picture the app draws for each new team.
- **A new bot settings panel:** kit-based cards, everything saves itself, permissions in plain words.
- **A file viewer** in the bot panel: code highlighting, a comment on a selection, "Open in VS Code".
  A file can be dragged from the panel straight into the chat.
- **A bot menu in the sidebar** (button and right click): settings, moving to another team. A bot can be
  dragged into a team with the mouse.
- **Auto-update.** A new version downloads and installs in the background, bots are not interrupted. A "Deloist X is ready" banner with a "Restart" button appears at the bottom of the sidebar; without it the new version starts the next time you open the app. It can be turned off in settings ("Update automatically").
- **The "What's new" window.** After an update and via the "What's new" link on the banner: a page for each category ("New", "Improved", "Fixed"), flip with the arrows, live orbs on top. The "All changes" link opens the whole log.

### Changed

- Routines repeat until they succeed; helper reports show an orb, files and a link to the chat.
- Team tasks continue after an app restart instead of being interrupted.
- When you switch models, the app offers to compress the history that the new model would otherwise reread in full.
- A bot learns from its own experience: it sees tool steps and fixes outdated memory entries.
- Bot orbs in a team show the same state as in the header; the search icon is the service from the query.
- All icons are in one Lucide style, and scrollbars are thin and sit inside rounded windows.
- Every bot and team has its own unsent draft.

### Fixed

- The chat feed keeps time order, with no double confirmation; the progress of a run no longer disappears when you switch bots.
- Read-only commands sent by an agent as a single header no longer ask for confirmation.
- "Copy link" on a file copies the path.
- **"What's new" finally opened after an update.** The window crashed on an undeclared variable and silently failed to show.

## [0.3.7] — 2026-11-16

### Added

- **Workflows.** A new section with a canvas: steps with a model, a condition, a picture and files, started by a webhook or a
  message in a messenger, with the result going to a file or the chat. Workflow versions, an edit history, and bots can call workflows.
- **Tasks and automation.** Routines moved to the panel on the right: each is one line with its next and previous run.
  Routines and tasks created by a bot show up as cards right in its chat.
- **Dates and +Name in the input box.** Dates are highlighted and turn into tags, and "+Name" assigns a task to a bot — in the chat and in the planner.
- **A free start.** One-click sign-in to OpenRouter, with a free router by default.
- **Your own MCP servers with sign-in.** OAuth sign-in is supported: a "sign-in needed" state and a field for your own client ID.
- **Live glass orbs.** 17 looks were redrawn, Lava has flowing lava and glowing eyes; calm orbs don't use resources.
- The "Needs your attention" board is split into four sections, and the queue shows the reason for a pause.

### Changed

- An agent has its own session in each team: the context of one team does not pass into another.
- Assignments outside a team go only between leads. Agents update next to the installation and check the registry once an hour.

### Fixed

- **`deloist team apply` works again.** The app's key cannot add a team directly (bot scripts can read it), so the command line submits a request, and a person accepts it with the "Add team from file" card in the window. The flags are `--wait SEC` and `--no-wait`, and `--json` returns `status` and `imported`. The card shows a verification code, the beginning of each persona, skill and routine, and warns about long texts and large teams; there is a "Decline all and don't accept requests for 1 hour" button, and a declined file is not accepted for an hour. Request events are seen only by the window, and status and revocation are read through a closed endpoint.

## [0.3.6] — 2026-11-16

### Added

- **A team proposed by a bot.** A bot picks the team's makeup, looks for ready-made bots in the catalog and shows a card
  with full instructions, access and settings; the app's folders are highlighted in it. Nothing is created without your "yes".
- **Team work without waiting.** The lead hands out tasks to members, watches their progress and shares files; when a member's task
  is closed, a short card line appears in the lead's chat.
- **Member suggestions as cards.** A member can suggest changing a bot or setting up a routine — you decide.
  Cards waiting for an answer don't disappear after the window reloads.
- Agents connected through MCP can ask you a question right in the chat.
- **Models and connections in settings.** A separate section with providers and accounts; available agent updates appear as a notification with an install button.
- **A compact browser screen.** A preview at the top right, a "Take control" button inside the screen, expand and a separate window.
- **File format icons.** Images, audio, video, documents, PDF, spreadsheets, presentations, archives and code are told apart in the bot's drawer.
- **A live "Mechanism".** The large avatar is animated; thumbnails and other looks stay static.

### Changed

- Sidebar: "All bots" are separated from real teams, search opens with an icon or Ctrl+K, and settings are gathered in a menu. Limit rings are always visible.
- The model list loads in advance and stays available during a background refresh. The X icon on links became recognizable.
- The queue explains a manual pause and recovery after a restart; a manual stop is kept after a restart.
- **"Conversation memory" is a slider.** Instead of three modes, a bot's profile has a slider "Compress at N% of the limit"
  (20–95%): when the history grows to that share of the model's window, the old part is folded into a summary.
  Under the slider you can see the number of tokens for the bot's model, and a price warning for a large window.
  For bots that never had the slider set, everything works as before. The Gemini 4 model window was added to the table.
- All model settings are gathered on the "Models and connections" screen.
- Teams in the sidebar update immediately and show members and a preview without markup.

### Fixed

- Avatars recognize ACP browser actions, show supported sites and clear the wait for a human after work resumes.
- Clearly unfinished ACP work gets a limited auto-continue within the budget; Stop, a refusal and lack of progress halt it.
- A timeout of a separate connection check does not switch off a working model. Gemini quota read errors are told apart from missing limit support; a changed token file refreshes the cache.
- Checks for writes to autostart and Git files, hard links, passing permissions between bots and direct reading of secrets through ACP were tightened. Repeated empty confirmations from the built-in browser were removed.
- Fixed the rendering of bot list tooltips; the API driver's User-Agent contains the current app version.
- Work log: in the collapsed view the bot's text remains, steps have short captions, and files have previews.
- The message footer shows the correct duration, links to local files open, and long lines don't cause horizontal scrolling.
- Creating and deleting bots and rooms, writing routines and importing a team are available only to the app itself, not to bot scripts.
  The agent bridge went through two more rounds of security review: bypasses via a stream and short file names, a race
  for the shared minimum of permissions and planted executable files were closed.
- A task put in the queue keeps the limits of whoever assigned it; file exchange in a team follows the write rules.

## [0.3.5] — 2026-11-14

A planner inside "Routines": tasks, reminders and habits. Consent to documents, key encryption and a shared card for all agents.

### Added

- **Tasks in "Routines".** Sections "Main / Current / Someday", a due date, a checklist, repeats, moving overdue tasks
  to today, auto-archive and an archive with "Restore", and search. A task can be written as a phrase: "call mom tomorrow at 10:00",
  "take out the trash every Wednesday". Dates, times and repeats are parsed by code, without a model; several chores in one phrase
  are split by your model, and if you don't have one, the task is still created. Bots see the list, add and mark tasks.
- **Reminders without a model.** A reminder routine fires by the clock and spends nothing: at the time of the event or
  5, 15 or 60 minutes before, as a Windows notification or in Telegram. If the computer was off for more than 12 hours,
  the reminder is marked as missed. Notifications are signed "Deloist".
- **Habits.** A "done today" mark, a streak of days, "N of M this week", templates, a reminder on your days.
- **An input box with date highlighting.** A date, time and repeat are highlighted right in the text and shown as chips.
- **An agent card for everyone.** Claude, ChatGPT, Grok and other agents got a card like Gemini's: the version
  and "Update", "Restart", models with switches, "Default for new bots".
- **Agents from npm without Node.** Deloist downloads the official Node LTS itself (verifying SHASUMS256) if it is missing.
- **Split view.** A second bot or group side by side or one under the other.
- **The "Team" panel.** A live tree: who the lead bot handed work to and what the helpers are doing.
- **Chat table of contents.** A list of sections to get back to any part of the conversation.
- **Grok limits.** The weekly window is shown as a circle, like the others.
- **Moli browser for bots** — one more browser engine to choose from.
- **Consent to documents.** Separate checkboxes for personal data processing and for the offer; in the account window —
  a refund, an export of your data and account deletion in two steps.

### Changed

- **Keys are encrypted** with Windows tools (DPAPI, your account only). You can go back to 0.3.4 by renaming
  `secrets.json.v1` to `secrets.json`. If `secrets.json` can't be read, keys are not overwritten: writing is blocked,
  and the window shows "keys unavailable" and a "Start with empty keys" button.
- **The chat input box** is a single card with a mode strip; messenger permissions moved to the messenger card.
- **"Get acquainted" opens faster:** the source list takes 0.7 s instead of 2.5 s, and instantly on repeat.
- **A cloud version is in preparation:** the app builds for Linux and encrypts keys there too. The Linux release comes later.

### Security

- The app's key (a bot script can read it) can no longer sign out of the account, change the plan, top up
  the balance, sign in, give consent, request a refund, export data or delete the account.
- The companion files `secrets.json.*` are closed to bots the same way as `secrets.json` itself.
- Data export does not overwrite someone else's file in "Downloads"; links to documents go strictly to the Deloist site.

## [0.3.4] — 2026-11-13

One-click connection, messengers, a bot's sign-in to sites through a password manager, and a new window look.

### Added

- **Gemini in one click.** The "Connect" button downloads Google's program (Antigravity CLI) by itself with signature
  verification and opens Google sign-in. With a Google subscription, Gemini, Claude and GPT-OSS are available. Up to three accounts,
  each bot has its own; instead of signing in you can specify an API key.
- **Messengers.** Your own bot in Telegram, Discord and Slack: pairing by code, replies back to the chat, screens in settings.
  Rules for messengers in the bot's browser: what can be read and sent without asking.
- **Bitwarden and 1Password password managers.** A bot signs in to sites by itself: the app inserts the password and code, and the model
  doesn't see them. The first sign-in to each site goes through your card; without you — only where you allowed "always".
- **"I'll bring in a specialist".** A senior bot sees the team's specialists and suggests a suitable one with a card
  "Hand over" / "I'll handle it myself".
- **Economical task handoff.** A specialist gets a short brief without others' history and returns a summary of up to 20 lines;
  the chat shows how many tokens the handoff cost.
- **Catalog: 32 programming and game engine specialists** — Next.js, Vue, Angular, Kotlin, Swift, Flutter,
  Java/Spring, C#/.NET, C++, PHP/Laravel, Ruby/Rails, Python for data, DevOps, Godot, Unity, Unreal; versions
  checked against the official sites.
- **A conversation branch:** "Branch from here" under a message makes a copy of the bot with the history up to that point.
- **Groups:** a group archive and "Hand over…" to another member.
- **Routines to the calendar:** an "Add to calendar" button (.ics).
- **Import from Hermes** in "Get acquainted faster".
- **Limit circles** for each connected provider: week and 5 hours, with percentages and reset time on hover.
- When the window is 85% full, ACP agents start a new session with a summary.

### Changed

- **A new window look** in the Arc style: graphite "islands", a collapsible panel (Ctrl+B), search (Ctrl+K), the input box
  as a card, soft animations.
- **Model picker** — a strip of provider logos on the left, search across all models, compact rows.
- The drawer tabs "Memory", "Files", "Goals" are on the new kit.
- `deloist.exe` is a single file: `WebView2Loader.dll` is no longer needed next to it.
- The chat opens at the bottom right away when you switch bots.

### Fixed

- A `.env` file given by its full path was read without a "secret" card.
- The context window of GPT-6.1 Terra through Codex was shown as 400 thousand instead of 1,050,000.
- The provider list in the "Connect your own AI" window was sometimes empty.

## [0.3.3] — 2026-11-12

The interface moved to the new design kit: chat, sidebar, the bot drawer and all windows in one style.

### Added

- **A new sidebar.** Pinned bots on top, then "Team", and free specialists collapsed into
  "Specialists in reserve". To pin a bot, use the pin that appears when you hover a row.
- **Guests in chat.** When a bot hands a task to a specialist, the specialist appears in the chat header as a guest: click the name to open
  their chat, and the cross sends them back to reserve.
- **Bot profile in sections:** appearance, who it is, model, permissions, skills; "Save" is always at hand.
- **Chat on the kit:** a permission card, tables and site icons next to links in replies, collapsed repeated steps and
  a step feed in order.
- **Model and effort in one click** from the chat header; for ACP agents you can pick the effort and their extra settings.
- **Web search without a browser:** ChatGPT (Codex) uses its own search, and bots on an API get the
  `web_search` tool.
- **The bot's browser window** opens by itself on sign-in pages and at the bot's request; it can be stretched and minimized.
- **Specialists in the catalog:** Go, Python, TypeScript/Node, Svelte, PostgreSQL, React, Godot 4, Unity 6.
- ACP agents got team tools (hand over a task, list bots, remember, recall) and routines.
- The windows "Connect your own AI", "New bot", "New group", "Routines", "Shared memory", "Feedback", "Account" and
  settings in six sections are on the new kit.

### Changed

- A bot browses sites more economically: after a click it gets a short snapshot of the page, not a full one.
- The "Join", "Subscribe" and "Follow" buttons on sites now ask permission with a card.

### Fixed

- "Conversation memory" in the bot profile is now saved.
- Saving settings no longer resets the model if the agent list hasn't loaded yet.
- The check for a risky click looks at the button, not at the message text next to it.
- The bot's browser no longer offers "Restore pages?" after the app is closed.
- Selected text is visible in the dark theme.
- Choosing a model no longer writes an error to the log when the app starts.

## [0.3.3-beta.1] — 2026-11-12

Beta: the first screens on the new design kit, a new model picker, an icon and an installer. The remaining screens will move over in 0.3.3.

### Added

- **The app icon** in `deloist.exe`: the shortcut, Explorer and the taskbar no longer show an empty file.
- **A new model picker.** Provider logos on the left, models with search on the right; the list holds only what you have
  connected. The "+" button and the "Connect a new AI…" line open the connection window. The `default` alias for agents
  is labeled "Default — the agent chooses". Logos are lobe-icons (MIT).
- **A two-column settings window:** sections "Model", "Appearance", "Skills and connections", "Security",
  "Browser", "Night shift", "Updates", "Advanced".
- **Buttons under a bot's reply:** "Copy", "Read aloud" and the reply time — in the main chat and in the dock chat.
- **Model tiers for bots:** strong / regular / fast, and effort. After two failed runs in a row the bot takes
  a model one tier stronger, and after a success it goes back.
- **Specialist catalog:** a new specialist-bot schema and the first bot, "Rust developer".
- **The `Deloist-Setup.exe` installer** (about 0.6 MB). Download it, run it — it downloads the app by itself, verifies the
  release key signature and checksum, installs to `%LOCALAPPDATA%\Programs\Deloist` (no administrator rights),
  creates a Start menu shortcut and, if you agree, a desktop one, adds an entry to Windows "Apps" and, if
  needed, installs Microsoft Edge WebView2. Uninstalling asks whether to keep your data. Auto-update works as
  before: it replaces the same `deloist.exe`. The old release files (`deloist.exe`, `WebView2Loader.dll`) stay.

### Fixed

- An agent that reports "Not logged in" itself (as Claude does without a sign-in) is no longer counted as connected:
  the connection window offers to sign in, and it is absent from the model picker.
- The chat header shows the bot's own model, not the model from settings.
- "Get acquainted faster" shows sources at once: previously the app read the whole Claude Code history just for a counter,
  and the window stood empty for minutes.
- The chat in the dock is no longer cut off on the left.
- An update from the beta to the release of the same version is now offered.

## [0.3.2] — 2026-11-12

Voice conversation with a bot, free models that a bot connects by itself, and work in your Chrome.

### Added

- **Voice conversation.** The button next to the microphone opens a hands-free conversation: you speak — the bot hears the end of your phrase,
  replies briefly and starts speaking from the first ready phrase. You can interrupt, and the bot goes quiet and listens.
  If a consent card is needed, the conversation pauses until you answer. The voices are built into Windows.
- **Free models.** Ready-made providers with free plans: NVIDIA NIM, Groq, Google AI Studio, OpenRouter
  (`:free` models at the top of the list) and Z.ai (GLM Flash). A "Free" badge, a "Where to get a key" link and a step-by-step
  hint. The skill "Connect free models": the bot opens the key page itself, and the app saves the key —
  the bot never sees the key, and the card shows only the last 4 characters.
- **"Sign in to Google in the bot's browser".** You sign in to Google once in the bot's browser (only you type the password),
  and the bot can then sign in to sites through Google. There is a card in the first chat and a button in the bot's settings.
- **"Work in my Chrome"** (advanced, off by default). The bot acts in your regular Chrome through an
  extension. The extension links to the app by a code, you pick the allowed sites in the extension itself,
  and banks, Google, Microsoft and Yandex accounts, password managers and Gosuslugi are always blocked. It is turned on
  for an individual bot.
- **Conversation window by model.** Before, all bots had one window — 120 thousand characters (about 40 thousand tokens).
  Now the app knows the model's window (Claude, Gemini, DeepSeek, the Deloist subscription, GigaChat, Alice and YandexGPT,
  and for the rest it takes it from the provider's model list; for Ollama — what the server will actually load).
  The bot profile has a new "Conversation memory": "Regular" (as before, the default), "Large (for
  programming)" — half of the model's window, and "Model maximum" — 80%. The context indicator under the input box
  shows tokens against the model's window. External agents (Claude Code, OpenCode and other ACP) manage context themselves.
- **Mentioning bots in chat.** Type `@` and a list of your bots appears. A bot can assign a task to a mentioned bot
  without an extra card.
- **"Get acquainted faster".** With your permission the app reads your messages in Claude Code, Codex, OpenCode
  and Gemini CLI, strips out keys, passwords, emails and phone numbers and suggests a profile and personal bots. Before sending you can see
  which model the topics will go to and whether it is a cloud one; you edit the profile yourself before saving.
- **Version and "What's new".** The version is visible in settings, and after an update a window with the changes opens.
- **Ollama Cloud** — in the provider list (paid, by tokens or subscription).

### Fixed

- A bot script holding the app's key can no longer change settings and providers (for example, redirect your key
  to its own address or swap an agent's command).
- Encoded PowerShell commands (`-EncodedCommand`) are checked the same way as regular ones: secrets can't be read
  through them.
- External agents via MCP can save facts to memory again.

## [0.3.1] — 2026-11-12

The first version for everyone: a catalog of ready-made bots and skills, free voice on your own computer, and a new dock.

### Added

- **Catalog.** "Skills", "Agents" and "Apps" appeared in the sidebar: 20 ready-made skills and 8 agents
  (secretary, researcher, editor and others) install with one button. Before installing you can see what the bot
  will get and where the key will go; your own edits to a skill are not lost on update, and you can remove it at any time.
- **Free voice.** Speech recognition runs on your computer: the model is downloaded once,
  and after that neither the internet nor a balance is needed. Paid cloud voice is hidden in this version.
- **Hotkeys.** Voice to the bot and "Show on screen" (circle an area — the snapshot goes to the bot along with your question),
  and also editing selected text with a key combination. They are set up in the main window.
- **A new dock.** Limit rings, a tray with a gear, a microphone next to the bot's avatar: you can see how recording,
  model download and recognition are going. When a bot reads a reply aloud, its ring "sounds".
- **Model choice in one click** right in the bot profile.
- **Connecting apps.** Keys are stored encrypted, you sign in through the service's website yourself, and before
  connecting the app shows a consent: which commands will run and which sites the data will go to.
- **Keys for projects.** A bot does not read key files and SSH keys without your "Allow" in any mode;
  a secret can be put into commands by name without showing it to the bot.
- **Deloist development mode.** In settings you can open the app's own source code to a bot so it can help
  with development; only you turn it on.

### Changed

- The interface is gradually moving to a new foundation (Svelte): screens that weren't touched look as before.

### Fixed

- The bot's browser starts without an automation flag, and sites like Ozon stopped treating it as a robot.
- Edge as the bot's browser is no longer considered crashed at startup.
- API-token-style keys are masked in replies and in the bot's memory.

## [0.3.0] — 2026-11-11

### Added

- **Memory is a folder of notes.** Everything the bots know is stored as plain Markdown files: the folder can be opened
  in Obsidian, read and edited by hand, and the app will pick up the edit. Word search is fast and works offline.
- **Memory before every message.** The app picks facts and past tasks related to your message by itself
  and puts them next to it in a "From memory" block — the bot doesn't have to recall by itself. What was already shown
  is not served a second time, and replies don't get pricier: the start of the request doesn't change between runs.
- **Episodes.** When a task is finished, the bot writes a short story: what was done, how it turned out, what
  is left. Such episodes then surface when a similar task comes again.
- **A person profile.** Who you are, how to address you and how to talk to you — as a separate note that
  all bots see, in personal chats and in groups. The profile can be edited by hand.
- **Memory fills itself.** After a task, on any model, the app analyzes the conversation and writes down
  what's new; in the chat there is a quiet line "Remembered: …" with a "Cancel" button. People's contacts are first asked about
  with a "Remember contact?" card. Passwords, keys and card numbers never get into memory.
- **Memory for external agents.** Agents that work through their own program get memory as an `AGENTS.md` file
  in their folder and memory tools through MCP.
- **Files and images in chat.** A paperclip by the input box, drag and drop and pasting a screenshot from the clipboard: up to 10 files
  of 10 MB per message, in a personal chat and in a group, and in the queue too. All models see images through the API —
  including GigaChat and Alice; a model that doesn't accept images gets the file path and keeps working.
- **The bot screen.** The "Browser" button opens a live picture of the bot's browser in the app and a line "what it is
  doing now". "Take control" — the bot waits, and you click and type right in the picture; "Give back to
  the bot" — it continues. When the bot calls for help (sign-in, captcha), the screen opens by itself; the real browser
  window remains a fallback. The bot's commands are visible on the same screen as a live terminal with a "Stop
  command" button: only the command stops, not the whole run.
- **"Teach the bot".** Press "Record" and do a task yourself on the bot's screen: the bot records the steps, and passwords are not
  recorded. On "Stop" it writes a skill from the recording — check it, edit it, save it and run "Test the skill".
- **Four answers to permissions.** "Allow once", "Allow in this conversation", "Always allow
  here", "Deny". "Here" means the same folder, site, command or server; payment, sending to people,
  deletion and publishing are remembered separately, and a regular "always" does not open them. Deleting a routine is asked
  again every time.
- **Permission rules.** "Always" answers are gathered in settings under "Permission rules" and removed with the
  "Remove" button; conversation permissions are shown as a line above the input box and switched off there. At night and in routines
  only rules work, conversation permissions do not. While you hold the bot's screen, no rule
  lets its action through.
- **Decision log.** In the bot profile — what it did by a rule or by your answer, in words:
  "clicked 'Export' on the site — allowed by the 'always here' rule".
- **"Needs you".** A button with a number in the sidebar: all permission cards, requests for help in the browser,
  bot questions and memory cards across all bots and groups in one list. A click opens the right chat at the card.
- **Questions with options and forms.** A bot can ask with option buttons or a simple form (text,
  number, date, choice). The question waits for an answer both after the run ends and after an app restart — a late
  answer reaches the bot as a separate message.
- **Routines, goals and self-checks from chat.** Tell a bot "send me a summary every morning" — it sets up,
  changes or deletes the routine itself. Say what to achieve — it sets a goal, tracks progress on it and
  launches steps; goals are visible on the bot's "Goals" tab. Self-check: the bot reviews its own goals and work by itself
  and writes only if it has something to say; anything that changes something, it asks about in such runs.

## [0.2.12] — 2026-11-10

### Added

- **A session line under the input box.** Runs and steps, reply speed (tok/s), how many tokens were spent and
  what share of the input came from the cache, and a small ring showing how full the window is before history compression. On hover —
  details: model and tool time, average time to first token, cached and regular input,
  output. Counters accumulate from the moment the chat was cleared.

### Fixed

- **The "Stop" button is visible the whole time a bot is working,** in groups too, not only when the input is empty;
  Esc in the input box stops it as well. Text typed in the meantime goes into the queue.

## [0.2.11] — 2026-11-10

### Added

- Bots with API models can view the team, create colleagues and change their name, role, instruction, model and color. The calling bot's confirmation mode is respected; access is changed by a person.
- Intermediate text and actions are gathered in a collapsed "Work progress" in personal and group chats. The final reply and permission requests stay visible.
- Temporary API and network errors are retried automatically with a growing pause, without repeating finished tools; the wait is interrupted with the "Stop" button.

### Fixed

- Commands run for up to 30 minutes by default, with a configurable limit of up to two hours; on a timeout the bot gets the error and the output and can continue. "Stop" terminates the whole command tree.
- Sessions of different copies of the app don't overwrite each other. When chat loading fails, the content saved in the window no longer disappears silently.
- Old update responses no longer overwrite a bot's fresh look in the dock and on the pet.

## [0.2.10] — 2026-11-10

### Added

- **History compression.** What falls out of the model's window is folded into a summary rather than forgotten: the model
  sees it at the start of the conversation, and the person sees a divider "Earlier: … folded into a summary". The window is also compressed by
  size, and if the provider answered "context overflow", the run compresses the history and repeats the request. A
  "Compress history" button in a bot's and a group's chat.
- **Memory is a graph of facts.** A fact has a number, a type (about a person, a correction, affairs and decisions, links and accounts),
  a title, details, entities and links. Shared memory is seen by all bots: every request has its table of contents,
  one line per fact, and `recall` opens a fact by number or finds it by words together with related ones.
  A bot sees its personal facts in full. Limits: shared memory 20,000 characters, table of contents 3,000, a bot's own 8,000.
  The "Shared memory" screen and the bot's memory tab: facts by type, editing, moving between memories.
- **Memory doctor.** Once a day on the app's first launch, on overflow and on a button, it removes duplicates
  and outdated entries, merges similar ones, links facts, moves them between shared memory and bots, and turns proven
  ways of working into skills. Every edit — by a bot, a person or the doctor — is in the log and can be undone.
- **Skills learn by themselves.** The bot was corrected, it found a working way, or a skill let it down — it saves a skill
  (`save_skill`), and the chat shows "Skill created…" with a "Cancel" button. Modes in settings: "Automatic",
  "Ask first", "Off". When there are many skills, the prompt holds only their names, and the body comes through `read_skill`.
- **Workspace file graph.** The `workspace_graph` tool: files, document sections and declarations in code,
  linked by references, imports, mentions and uses. A bot finds what it needs by words, sees who
  refers to what, with file and line, and how two parts are connected, without reading the whole folder.
- **Meeting the bot.** In an empty chat the bot says hello and suggests three tasks for its role.
- **The "Screen" bot look.** A round LED screen in a thin frame of the bot's color: a face made of dots, with dot size as
  brightness. It follows the cursor, blinks, listens while you type, works, rejoices at the end of a run, is sad about an
  error, and dozes off after two minutes of silence; emotions change in a wave. Only the color is chosen in the profile.
  A still face doesn't use the processor: a frame is computed only when something changes.

### Changed

- Bots' old memory (lines in `memory/*.md`) moves into facts on first launch, and the files stay with
  a `.old` suffix.

## [0.2.9] — 2026-11-10

### Added

- **The bot dock at the screen edge.** A narrow strip sticks to a screen wall: bot avatars and a "+" for a new one.
  A handle at the bottom moves the dock along the edge, and if you pull it away from the wall, the dock detaches, can be moved
  and sticks to the nearest wall. Clicks pass through the dock to the programs beneath it.
- **A mini-chat from the dock.** A click on an avatar opens a conversation window next to the dock: it grows
  out of the bot and folds back into it when you switch to another program.
- **What the bot is doing.** While a bot works, a strip slides out of the dock by its avatar: the previous step on top,
  the current one below ("Reading report.docx", "Thinking", "Waiting for you").
- **Finished work.** The bot's reply briefly appears as a card next to the dock, and a dot stays on the avatar.
- **"Bot dock" settings:** show or not, above other apps or as a regular window,
  the display (if it is disconnected, the dock moves to the Deloist window), right or left edge, hide behind the edge
  when not needed, and which bots to show.

## [0.2.8] — 2026-11-10

### Changed

- **Freedom in its own folder.** A bot no longer asks permission for every command: in its own folder
  it does what's needed, and it can read anywhere on the computer (`dir`, `type`, files by full path).
  A card appears only when it changes something outside its folder. Keys, browser passwords,
  `.env` and the app's service files are closed in every mode.
- **A switch under the input box:** "Ask permissions" or "Freedom of action" for the current bot.

## [0.2.7] — 2026-11-09

### Added

- **GigaChat and "Alice".** In "Connect your own AI" right after ChatGPT and Claude: GigaChat by Sber's
  authorization key, "Alice" (Alice AI LLM and YandexGPT) by key and catalog of Yandex AI Studio.
- **"Add your own".** Ollama, LM Studio, any OpenAI-compatible address and your own ACP agent by
  launch command. Each provider's key is stored separately and goes only to that provider.
- **"Found on this computer".** Ollama, LM Studio and your own server addresses are found automatically,
  with a "Scan again" button.
- **A subscription limit circle** at the bottom of the left panel: how much is left for 5 hours and for the week and when
  it resets. Checking the limits doesn't use up the subscription itself.
## [0.2.6] — 2026-11-09

### Added

- **"Connect your own AI".** A new window with a list of providers: ChatGPT, Claude, Gemini, Grok,
  GitHub Copilot, Cursor, Cline, Qwen Code, Pi, Devin, OpenCode, Goose and search across all agents
  in the ACP registry, plus DeepSeek and OpenRouter by key. A single "Download" button installs the agent, finds
  a sign-in already on the computer and pulls in its models. No sign-in — "Connect", and the agent
  opens the browser itself. In the card: sign-in, version and update, models with switches, "default
  for new bots".
- **Bots through external agents (ACP).** A bot can work through Claude Code, Codex and other
  agents: the progress shows as lines in the chat, the agent's permissions arrive as regular cards and
  respect the bot's mode, the agent reads and writes files only in the bot's folder, and our keys are invisible to it.
## [0.2.5] — 2026-11-09

### Added

- **Language choice on first launch.** Before sign-in the app asks for a language: Russian or English
  (with arrows or the mouse). The labels change to the chosen language at once, sign-in opens already in it,
  and the starter bots are translated. The screen doesn't appear again; the language is changed in settings.
- **"Build your own AI team".** After the first sign-in the app offers two paths: "Deloist subscription"
  (100 ₽ as a gift, nothing to set up) or "Connect your own AI" (the model settings open).
  There is one gift per computer: a new email on the same machine doesn't get a second one — the subscription is connected
  without the gift, and the app immediately offers to top up the balance.
- **Deloist subscription.** A new way to get replies: bots reach models through the Deloist site with an account token,
  without their own keys; the cost is deducted from the ruble balance. The balance is visible in the account window, and the model
  (fast or strong) is chosen in settings. When the money runs out, the bot says so directly.
- **Balance top-up.** In the account window, buttons for 100, 300 and 1000 ₽: payment opens in the browser on
  deloist.ru through YooKassa, like paying for the site's plans; back in the window, the person sees the new balance.

### Changed

- The sign-in code on the sign-in screen is set in the brand font, not Consolas.

## [0.2.4] — 2026-11-09

### Added

- **Sign-in to a Deloist account.** Without signing in, the app shows only the sign-in screen. You can sign in with a code
  from an email, without a password: a new person gets an account created automatically. You can also use VK ID or Yandex:
  the app opens deloist.ru, the person signs in there as usual and presses "Allow". The field already
  understands a phone number and replies that sign-in by number is coming soon. Account and sign-out — a button at the bottom of the
  sidebar. The device token lives in `secrets.json`, never reaches the window and is revoked on the site at sign-out.
- **A desktop shortcut.** On first launch the app puts a "Deloist Bots" shortcut on the
  desktop by itself, once: a deleted shortcut doesn't come back. It can be restored with a button in the account window. Someone else's shortcut
  with the same name (for example, of a site from the browser) is not overwritten by the app.

## [0.2.3] — 2026-11-08

### Changed

- **Live avatars.** Anime avatars lean toward the cursor, bounce on hover, nod at a click and
  shake their head if poked often. While you write to a bot, it listens to the input box, nods on send,
  and bounces when it finishes work. After two minutes of silence it dozes off and wakes up with the mouse.
  Slime listens to the input box and nods too.
- The desktop pet follows the cursor across the whole screen, not only over its own window.

## [0.2.2] — 2026-11-08

### Added

- **Command isolation.** `run_command` goes through a sandbox: a restricted token, a job object
  and a text path filter by default; AppContainer with its own file isolation — with
  `CREW_SANDBOX=strict`, and without the cage commands don't run in that mode. A self-check
  with a canary and the reason in `sandbox::status()`.
- **MCP over HTTP.** Streamable HTTP and SSE alongside stdio: `Mcp-Session-Id`, reinitialization
  of a stale session, transport choice in the settings form, a badge in the list.
- **Native Anthropic and Gemini drivers.** The Messages API and `streamGenerateContent`, their own
  conversions of history and tools, cache counters; token accounting and limits on them work too.
  Each provider has its own key: one provider's key never goes to another.
- **Browser.** `browser::backend()` (`chrome`/`edge`/`webview2`), search for Chrome, Edge, Chromium and Brave,
  `browser_path` validation, clear errors about the debugging port and Low integrity, proper closing
  of a dead session. `CREW_BROWSER=auto|external|embedded`; the built-in WebView2 host is prepared
  but not enabled — the CDP port could not be confirmed in this environment.

### Postponed

- History compression and memory with search: without a user setting they break existing
  tests on the number of model requests and prefix stability.
- The built-in WebView2 browser: needs a host window in `desktop.rs` and a check in a regular environment.

## [0.2.1] — 2026-11-07

### Changed

- Desktop pets one at a time: each bot can be brought out separately, the position is remembered,
  with no frame and no background.
- Small avatars are crisper: the frame is downscaled once in good quality, and small ones show the head.

## [0.2.0] — 2026-11-07

### Added

- **Command line** `deloist`: `bots`, `rooms`, `run`, `wait`, `team export`, `team apply`,
  exit codes 0–4, `--json` and `--export` of only changed files.
- **MCP server** `deloist --mcp`: `list_bots`, `list_rooms`, `read_thread`, `send_message`,
  `send_to_room`, `list_routines` — without confirmations, deletion or settings.
- **Images**: the `generate_image` tool, a daily counter, protection against a key leaking in error text.
- **Provider cache**: a stable system prompt prefix, the clock as a separate message,
  a history window anchor, sorted tool schemas, showing the cache share.
- **Groups**: a lead, an `@Name` mention, an `auto` mode; a shared thread and their own rules.
- **Skills**: blocks of rules that a bot receives when the task matches.
- **MCP client**: stdio servers as `mcp__<server>__<tool>` tools.
- **Webhooks**: starting a routine with an external POST with a secret in the address.
- **Message queue**: editing, reordering, "send into the current run", a pause after stop,
  recovery after a restart.
- **Fallback model**: a switch on a provider's limit, balance or overload.
- **Quiet routines**: the `[QUIET]` marker, removing the run from history, a log with the `quiet` status.
- **Night shift**: a schedule, a window, missed runs, a daily token limit.
- **Live avatars**: WebGL2, "slime" and "glass" materials, emotions, a face atlas.
- **Browser**: a real Chrome/Edge with the bot's profile, a page snapshot, mouse, keyboard,
  devtools, handing over to a person, permission for a site.
- **Updates**: a signed ed25519 manifest, updating connected programs.
- **A team in one file**: export and import without keys, memory or correspondence.
- Autostart with Windows and sleep prevention while routines are on.
- Demo driver: the full loop without keys.

### Changed

- The product was renamed to Deloist.
- On close the window goes to the tray and unloads WebView2.

### Fixed

- Attacks on the local server: CSRF, DNS rebinding, request type spoofing, reading without a session.
- The provider cache no longer breaks on groups and after quiet routines.

## [0.1.0] — 2026-11-06

### Added

- The first Rust version: a WebView2 window, tray, HTTP + SSE, threads, workspaces, memory,
  confirmations, routines.
