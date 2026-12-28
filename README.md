# Command Center

**Live:** https://coleslaw510.github.io/command-center/

A personal command center for one machine: a three-column board you drag cards across, a place for forwarded mail to land, the week's calendar, and a shelf for notes.

Everything — app, styles, typefaces — is inlined into a single `index.html`, so the page runs with no server, no build step and no account. The **download** button in the top bar saves that same file for offline use. Data lives in the browser's local storage, per browser profile, and never leaves the machine.

## The board

Three columns: **To Do**, **Working On**, **Done**.

- **Drag a card** between columns to move the work. Done stamps a completion date and sorts newest first.
- **Add a card** at the bottom of any column, type a title, press Enter.
- **Click a card** for the panel: status buttons (To Do / Working On / Done / Shelf), priority, project, person, due date, blocked time, notes.
- **Drop anything on a column** — a `.msg`/`.eml` file from disk, a snippet of text, a card from Inbox — and it becomes a card in that column. Dropping mail on a column promotes it to a task instead of leaving it in the inbox.
- **Sidebar** — drag a card onto a project to file it, onto a person to hand it off.

## Mail without Outlook

Forward the mail you want tracked to your own Gmail address, tag it, and let the app pull it in:

1. In Gmail: **Settings → Filters → Create a new filter.** Match `to:you+cc@gmail.com` (a plus-address) or `subject:CC`, and apply the label `command-center`.
2. In the app: press **GMAIL** in the top bar, paste an OAuth **client ID**, and press **check gmail now**. Every new message under that label arrives as a card in To Do, deduplicated by message id.

The Gmail panel walks through the one-time Google Cloud setup (project, Gmail API, consent screen, OAuth web client, authorised origin). Access is read-only: the app never sends, deletes or modifies a message. The token stays in the tab and expires after about an hour.

Dragging `.msg` files out of Outlook still works, so the same page is usable on a work machine where forwarding is not an option.

## Also here

- **Inbox** — forwarded mail that has not been triaged yet: turn it into a task, a calendar block, or archive it.
- **Week** — the calendar. Drag a card onto an hour to block time for it.
- **Notes** — the shelf for reference material.
- **⌘K / Ctrl-K** — capture in plain language: `Call Elena tomorrow 2pm #northwind !high`.
- **Demo data** — the top-bar menu clears every sample item (empty desk) or puts the 34 seeded items back.

## Design

Paper Terminal: warm paper, ink, a single phosphor green, hairline rules, dotted stock, perforated card edges. Public Sans for prose, IBM Plex Mono for labels and times. Three text sizes in the top bar (100 / 112 / 124%).

## Running it offline

Download `index.html` and open it. No network required, except for the optional Gmail check.
