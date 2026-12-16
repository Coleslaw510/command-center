# Command Center

**Live:** https://coleslaw510.github.io/command-center/

A personal command center: one screen for the day's tasks, calendar, email triage and follow-ups, with drag and drop as the main gesture.

This repository publishes the working mockup as a static page. Everything — app, styles, typefaces — is inlined into a single `index.html`, so the page runs with no server, no build step and no account. The **download** button in the top bar saves that same file for offline use.

## What to try

- **Today** — drag a message from *Incoming* onto the 2pm slot. It becomes a time-blocked task in one gesture.
- **Board** — drag cards between Inbox, Now, Next, Waiting and Someday. Counts and the right rail follow.
- **Sidebar** — drag a message onto a project to file it, or onto a person to hand it off.
- **⌘K** — capture in plain language: `Call Elena tomorrow 2pm #northwind !high`.
- **.msg / .eml** — drag a saved Outlook message onto the page and it lands in Inbox, parsed in the browser. Drop it on a board lane instead and it becomes a task in that lane; drop it on an hour and it becomes blocked time. The paperclip in the top bar picks one from disk when dragging is unreliable.
- **Demo data** — the top-bar menu can clear every sample item and leave an empty desk, or put the 34 seeded items back.

## Status

A mockup, not a product. The 34 items are seeded demo data and can be cleared in one click; nothing is connected to real mail or calendar. Edits are saved in the browser's local storage, per browser profile, and never leave the machine.

## Design

Paper Terminal: warm paper, ink, a single phosphor green, hairline rules, dotted stock, perforated card edges. Public Sans for prose, IBM Plex Mono for labels and times.

## Running it offline

Download `index.html` and open it. No network required.
