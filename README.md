# Flowstate

A timer in your Mac's menu bar, made for people with ADHD. Reserve a block
of time, keep one task in front of you, and watch the time you have left as
liquid in a reservoir. Press Control–Space in any app to open Flowstate, and
again to put it away.

Free. Needs **macOS 27.2 or later** (macOS 27 runs on Macs with Apple
silicon).

## Install

1. Download `Flowstate-<version>.dmg` from the
   [latest release](https://github.com/xyiencefiction/flowstate-releases/releases/latest).
2. Open the DMG and drag **Flowstate** onto **Applications**.
3. Open Flowstate from your Applications folder.

### The first time: "Flowstate" Not Opened

Flowstate is free and made by one person, without Apple's paid developer
program, so Apple has not checked it. The first time you open it, macOS stops it:

!["Flowstate" Not Opened](images/01-not-opened.png)

Click **Done** (not Move to Trash). Then:

1. Open **System Settings › Privacy & Security**.
2. Scroll down to **Security**. It says "Flowstate" was blocked. Click
   **Open Anyway**:

   ![Privacy & Security: "Flowstate" was blocked, Open Anyway](images/02-open-anyway.png)

3. macOS asks once more: Open "Flowstate"? Click **Open Anyway**.
4. Use Touch ID, or type your password.

You do this once. Flowstate lives in the menu bar, as a small timer, and a
short welcome shows you around.

**If you like Terminal,** one command does the same, after you dragged the app
into Applications:

    xattr -dr com.apple.quarantine /Applications/Flowstate.app

### New versions

Flowstate checks for a new version about once a day. When one is ready, a
small dot appears on the **Settings** tab inside Flowstate: open
**Settings › About** and click **Install**. You can also ask any time with
**Check Now** in the same place. Updates install inside the app, so you should
not see the "Not Opened" message again, and your tasks, blocks and settings
stay where they are.

## Connect an assistant

Flowstate works with local Mac assistants (Antigravity / Gemini, Claude
Desktop, Claude Code, Codex and ChatGPT Desktop) over MCP. It is **off by
default**. To turn it on:

1. Open **Settings › Connect › Assistants** and turn on **Let assistants
   connect**.
2. Choose **Read only** or **Read and change**.
3. Choose your assistant under **Copy setup for**, then paste or run the
   copied setup where the line under it says, while Flowstate is open.

If an assistant changes your tasks or blocks, **Settings › Connect ›
Assistants** shows what changed with an **Undo** button.

## Import from Reminders and Calendar

Since 0.3, Flowstate can bring in reminders as tasks and calendar events as
blocks. Both are **off by default**: turn on **Import from Reminders** or
**Import from Calendar** in **Settings › Connect › Import**, and macOS asks
once whether Flowstate may use them. Then pick what to bring in; nothing is
imported by itself. Checking an imported task checks its reminder, and
Flowstate never changes your calendar.

## Music while you work

Since 0.4, the **Ambience** tab plays twelve kinds of music on a turntable,
and the music plays and pauses with your timer. It stays silent until you
press Play. The music is part of the app, so the download is larger than
before and nothing is streamed.

If you prefer your own music, turn on **Apple Music** in **Settings ›
Connect** while the Music app is open. macOS asks once whether Flowstate may
control Music. Flowstate is then a remote for that app: it plays and pauses
your playlists with the timer. It is **off by default** and never changes
your library.

## Privacy

In Flowstate's own words:

> Your tasks, blocks and settings stay on this Mac. No account, no
> analytics. Only the update check goes online: it reads a list of versions
> from GitHub. If you turn on the assistant connector, a connected assistant
> on this Mac receives only the tasks and blocks it asks for. If you turn on
> an import, Flowstate reads only the reminders and events you choose; it
> checks off or deletes a reminder only when you do that to its task, and
> never changes your calendar. If you turn on Apple Music, Flowstate
> controls the Music app on this Mac and reads the song that is playing and
> the names of your playlists. It changes nothing in your library.

- Your tasks, blocks and settings are files in Flowstate's own folder on your
  Mac. No account, no cloud, no analytics.
- About once a day, Flowstate reads a short list of versions from this page
  on GitHub. It downloads a new version only when you click **Install**
  (or if you tick "Automatically download and install updates in the future").
- The assistant connector stays off until you turn it on, talks only to
  assistants on this Mac over a private local socket inside Flowstate's
  container, and never opens a network port.
- The imports stay off until you turn them on. Nothing is read in the
  background: Flowstate looks at Reminders and Calendar on this Mac only when
  you open the picker, or when you check, uncheck or delete an imported task,
  and brings in only what you choose. Flowstate writes to Reminders in three ways only, each for a
  reminder you imported: it checks it off, unchecks it, or deletes it when you
  do that to its task (a delete asks first). It never writes to Calendar.

- Apple Music stays off until you turn it on. Flowstate then asks the Music app
  on this Mac for the song that is playing, its cover, and your playlists and
  their songs. It uses no network for this and changes nothing in your library.

## Found a problem?

Open Flowstate and choose **Settings › About**, and note the version and
build shown there. Then
[open an issue](https://github.com/xyiencefiction/flowstate-releases/issues/new)
on this page with those two numbers and what happened. You need a free GitHub
account. Issues are public, so leave out anything private.
