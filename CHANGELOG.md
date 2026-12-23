# Changelog

Release notes for Node (called Nizam before v2.15). The latest installer is on the [releases page](https://github.com/Omar-Aqel/Node-App/releases/latest).

### v2.17.0 — 2026-12-23

**Motion**

- Dialogs close with an animation instead of vanishing. On phones they slide up and down like a sheet and can be pulled down to close.
- Ticking a task slides it to its new place and the rest of the list closes the gap. The selected tab and the sidebar's active bar slide over, the calendar moves in the direction of the month you chose, and date and time pickers open from their button.
- Undo messages wait while the pointer is on them.
- Everything respects *Reduce animations*.

**Look**

- The water card fills its space with glasses that fill up, the calendar uses its full height and shows up to three titles a day, and drop-down lists have one arrow style.
- On phones, tasks and expenses give the title more room (tap it to edit).

**Fixes**

- The update banner was off-centre and the floating timer could not be dragged.
- Browsers that refuse direct notifications (Chrome on Android) could crash the app when a reminder was due.
- Importing a backup now restores the focus timer's totals and lengths, and a damaged backup file can no longer crash a page.
- Weekly bills older than about eleven years lost their next due date.
- English text in the Arabic and Hebrew app was cut at its beginning instead of its end.
- Long words and links no longer widen the calendar page or run under buttons; large amounts and percentages fit their cards.
- Hebrew weekday names in the calendar; no empty labels on events without a category; Escape closes one dialog at a time.

### v2.16.0 — 2026-12-16

- **Timer sound:** a chime plays when a focus session or a break ends. The switch is in the focus timer window.
- **Stays in the tray (desktop):** closing the window now keeps the app running next to the clock, so reminders and the timer keep working. Right-click the icon and choose *Quit* to close it, or turn this off in *Settings → Widgets*.
- **Error screen:** if something breaks, you get a screen with *Reload* and *Download my data* instead of a blank window.

### v2.15.0 — 2026-12-15

- **New name: Node.** This repository is now `Node-App`; the old address redirects, so existing installs keep updating. The app is called Node in every language; the Arabic name is gone. The logo is unchanged. Your data, backups, widgets and updates carry over. The installer is now `Node-Setup-x.y.z.exe` and the installed program is `NodeApp.exe`.

### v2.14.0 — 2026-12-14

- **Repeating tasks:** daily, weekly or monthly. Ticking one adds the next and unticking takes it back, in the app and in the desktop widget. A late task jumps to its next coming date instead of piling up missed ones.
- **Postpone:** open tasks have a button for *Tomorrow* or *In a week*, with Undo.
- **Bills on the calendar:** bills show on their due days; the current or overdue one can be marked paid there. Hidden when the Expenses page is hidden.
- **Category limits:** an optional monthly limit per expense category, shown in the breakdown (amber from 85%, red over the limit). Included in export, import and sample data.
- **Search:** `Ctrl + K` also finds tasks, your own events and job applications, and opens the item.
- **Notebook storage:** pages moved from `localStorage` to IndexedDB, so they no longer share its few megabytes with everything else. They move over on first launch, and backups keep the same format. An older version of the app does not show pages that have moved; they reappear in this one.
- **Effects:** background strength now changes the colour itself (Bold differs from Medium), the playground animates and previews the see-through window, and the Sand theme lets the art show through.
- **Tests:** Playwright covers the new features, moving the notebook, export and import, and restoring a backup.

### v2.13.0 — 2026-12-10

- **Hebrew:** Nizam is now in English, Arabic and Hebrew. Hebrew is laid out right to left like Arabic and covers the whole interface, notifications, the right-click menu, notebook templates and the *Did you know?* facts. Hebrew text uses Heebo next to every font choice. Sample data and the assistant's commands stay in English or Arabic.
- **Globe language menu:** the language button at the bottom of the sidebar is now a globe that opens a menu with the three languages, each in its own script. On phones the *More* sheet has the same choice; the command palette lists one command per language.
- **Pause or archive a habit:** pause a habit for a week, two weeks, a month or three months (it comes back by itself on that day) or archive it until you bring it back. Habits on hold leave the Overview, the sidebar badge, the desktop widget, the weekly review and the focus timer, keep their history, and sit under *Paused and archived* on the Habits page with *Bring back*. Included in export, import and backups.
- **Template gallery:** *Templates* opens a searchable gallery of 17 templates in four groups: Personal (daily journal, weekly plan, goals, trip planner, recipe, checklist), Work (meeting notes, one-on-one, project brief, status report, decision record), Study (Cornell lecture notes, book notes, exam prep) and Documents (formal letter, memo, résumé). Each card draws the real layout of its page instead of an emoji. Templates use property tables, callouts, columns and toggles, in all three languages.
- **Template dates:** dated templates now put the real date in the title ("Meeting — 10 Dec 2026") instead of "Today".
- **Ocean Depths palette:** deep navy, teal and seafoam, under *Settings → Appearance → Fine-tune*.
- **Nizam Indigo:** the accent is now a warm apricot instead of cyan; two saturated cool colours side by side were hard on the eyes.
- **Tests:** Playwright checks the gallery, every template in every language against the editor schema, pausing and restoring a habit, and switching to Hebrew.

### v2.12.0 — 2026-12-07

- **Text control:** text colour, highlight colours, text size, sub- and superscript, alignment (start / centre / end / justify, logical so it follows the text direction) and a button to force a paragraph right-to-left or left-to-right.
- **New blocks:** tables, callouts (info, success, warning, idea), collapsible toggles and two or three columns, from the *Insert block* button or the `/` menu. Included in Markdown and PDF export.
- **Free board:** *Templates → Free board* is an endless sheet you pan and zoom, with text, sticky notes, images, pen, highlighter, eraser and arrows placed anywhere, undo / redo and PNG export. Images stay in IndexedDB and travel with export, import and backups.
- **Tests:** two more Playwright flows cover the rich blocks and the board.

### v2.11.0 — 2026-12-06

- **Weekly review:** a *Weekly review* button on the Overview summarises the last seven days from your own data: tasks due, habit check-ins, spending against the week before, health averages, reminders ticked, and bills coming up. *Save as notebook page* turns it into a page with a "Next week" checklist.
- **Bills & subscriptions:** on Expenses. Add rent, internet or a subscription once (weekly, monthly or yearly). The list shows what is due or overdue, what it all costs per month and what is left to pay this month. *Mark paid* ticks that due date and logs the expense for you. Included in export, import, backups and sample data.
- **Daily check-in:** on Health. Hours slept, mood and energy for the day, with a 7-day average. Stored on the day's health log, so it travels with exports and backups.
- **Notebook templates:** *Templates* next to *New page*: meeting notes, daily journal, weekly plan, project brief, reading notes and a checklist, in Arabic or English.
- **Update message redesigned:** it now uses the dialog surface, so it follows the design style, colour theme, dark mode, font and RTL like everything else.
- **Flatter logo:** the mark is now a flat-cut geometric N in solid off-white on a solid graphite tile, with the orange "now" dot; no gradient or glow. App, installer and Android icons are regenerated.
- **Wordmark:** the mark with the app name ("نظام" / "Nizam") on the welcome screen and in Settings → About.
- **Icons:** full-bleed maskable icons (192 and 512) for Android's adaptive icons.
- **Tests:** `npm run test:e2e` runs Playwright tests against a throwaway dev server (Edge, no download needed).

### v2.10.0 — a calmer, sharper design

- **New default font:** Geist for English and numbers, Vazirmatn for Arabic, with taller Arabic line heights so letters and marks are never cut. Classic users who never changed the font move to it once; other themes keep their fonts.
- **Overview redesigned:**
  - The hero now holds the date, weather, greeting and one day-progress ring, with quieter quick actions.
  - A new numbers strip shows only what the page doesn't already show: safe to spend per day, focus time today, calories left and what's next across the calendar, reminders and interviews. A number is hidden when you hide its page.
  - The cards alternate wide and narrow sides.
- **"Now" marker:** the logo's orange dot now marks today and the current time: before the date, as a line in the schedule and today's reminders, on today in the calendar, the habit heatmap and the charts.
- **Quieter header:** the slogan under each page title is gone, *Create* is a plain button with a menu, and the sidebar no longer repeats the task count.
- **Calmer charts:**
  - Spending trend, weekly calories and the weight chart are taller and grey.
  - The selected bar is the only colour, and going over a limit shows in red text.
- **Habits load much faster:** each year heatmap is now one drawing with a single tooltip. It also works from the keyboard: Tab to the map, arrows move between days, Home / End jump to 1 January / today, Enter edits the day.
- **Fixes everywhere:**
  - Fields and buttons no longer change shape when focused, and dialogs follow the theme's corners and colours.
  - No letter-spacing on Arabic text.
  - Hover effects no longer glow, and dark scrollbars and menus appear in dark mode.
  - Big numbers no longer get cut on phones, and the phone create button no longer covers content.
  - Toasts and the update banner no longer overlap.
  - The drawing toolbar no longer sits above dialogs.
  - Clearer contrast for small grey text.
  - Budget pace text is honest when you're on track to go over.

### v2.9.0 — themes as whole looks

- **Each theme is a whole look:** picking a theme now changes the shapes, buttons and fonts as well as the colours, with an Arabic and a Latin font for each. **Fine-tune** below still changes only colours or only the font.
- **Sand (new):** cream paper with fine lines, a deep green banner, lavender buttons with an ink outline, black main buttons, sticker-style counters and serif headings and numbers (EB Garamond; Arabic in Noto Naskh). On large screens the content sits on one rounded sheet.
- **Tonal (new):** Material-style: a tinted page, borderless cards with large corners, pill buttons, tonal chips, switches and menu. Nizam Indigo with Google Sans Flex and Rubik.
- **Flat** is sharper: small corners, outlined buttons, uppercase labels, light large numbers, IBM Plex Sans Arabic. **Soft** uses Readex Pro.
- Each theme card in Settings shows a sample of its fonts.

### v2.8.0 — your workspace, your way

- **Reminders:** recurring reminders with a notification at their time — every day, every few days or on chosen weekdays. Today's reminders sit on the Overview with a tick; see the last 7 times and the next date; pause, edit, delete with undo.
- **Weather** at the top of the Overview: your city, the sky and the temperature (Open-Meteo).
- **Did you know?** A new general-knowledge fact every time you open the app (104 facts, Arabic and English, offline).
- **Customise the Overview:** hide anything, reorder cards by dragging, make each card narrow, wide or a full row, with a live preview.
- **Collapsible sidebar** (Ctrl + \) and **your own menu:** reorder pages, move them between groups, hide pages.
- **Welcome tour** on first run: what the app does, your name (shown in the greeting) and city, then how to start. New installs no longer show the developer's name.
- **Right-click menu** in the desktop app: cut, copy, paste, paste as plain text, select all, undo / redo, links, images, Google search.
- **New Settings window:** sections on the side, content in its own scroll area with an easy-to-grab scrollbar.
- **Notebook:** drawing pen with highlighter and eraser, export a page as PDF, full screen (Esc exits), page list left / right / hidden, links with your own text, customisable toolbar, images you can copy or drag to the desktop / WhatsApp, text that sits on the paper lines, sources as a clear separate section.
- **Effects reworked:** the see-through window now works (it needs Windows *Transparency effects*; the app tells you and offers a restart), new mesh and contours backgrounds (bubbles, leaves and rain removed), one consistent hover language, refined arrow / circle pointers.

### v2.7.1 — About

- **Settings → About:** app version, the developer (Omar Aqel) with LinkedIn and GitHub links, copyright and licence. Click the version under the logo in the sidebar to open it.
- The Windows installer and `Nizam.exe` now carry "Copyright © 2026 Omar Aqel" and the author name (file Properties → Details); `LICENSE` added.

### v2.7 — files in the notebook (v2.7.0)

- **Attach any file to a notebook page:** PDF, Word, Excel, PowerPoint, text, audio, video, zip… up to 25 MB each. Use the paper-clip in the toolbar, type **/file**, or drag files onto the page.
- **A card by default, the file in the page when you want it:** every file shows as a card (type icon, name, size, download, delete). **Show in page** opens it right there: PDFs in a full viewer (zoom, pages, print), images, video and audio players, and text / code files. Your choice is saved with the page.
- Attached files are part of automatic backups and the JSON export, like images; file names are searchable.

### v2.6 — notebook, year view for habits, graphite logo (v2.6.0)

- **Notebook:** a new page in the sidebar for notes, ideas and research. Each page is a clean document with headings, bold / italic / underline / highlight, bulleted, numbered and check lists, quotes, code and dividers. Type **/** on any line for the block menu, select text for quick formatting, **Ctrl + K** on selected text adds a link.
- **Images in pages:** insert from your device, paste a screenshot or drag photos in. They are shrunk automatically (a phone photo becomes ~100–300 KB) and kept apart from the rest of your data, so they never fill the app's storage.
- **Sources for every page:** title, link and a note for each paper, article or video you use.
- **Page style:** plain, lined, grid (squares) or dotted paper, per page.
- **Arabic and English in one page:** every paragraph takes the direction of its first letter.
- **Pin, search, duplicate, download as Markdown;** pages save themselves as you type. Search pages by title from `Ctrl + K`.
- **Notebook data is backed up:** pages are in automatic backups and the JSON export (with their images); on the desktop app images are also copied next to the backups, so a restore brings them back.
- **Habits — a whole year at a glance:** a GitHub-style heatmap per habit (January → December), darker on days you spent more time, with a year switcher.
- **Time per habit:** log time (+15 m, +30 m, +1 h or exact minutes) for today or any past day, see the total hours per habit and per year, and pick a colour for each habit.
- **Focus timer → habits:** choose a habit in the focus timer and every finished focus session adds its minutes to that habit.
- **New logo in Graphite colours:** a white N on a graphite gradient with an orange dot.

### v2.5.1 — faster, calmer effects, one settings gear

- **Faster typing and clicking.** We measured what the background art cost and rebuilt it: typing 40 characters went from about 445 ms of work to about 60 ms, and an idle window with rain went from about 2.7 s of work every 4 seconds to about 0.2 s.
  - The art is now **still by default**. Turn on **Movement → Animated** in Settings → Effects if you want it to move.
  - Moving art pauses by itself while a dialog is open, for a moment while you type, and while the window is hidden.
  - Rain is drawn as two layers of streaks instead of dozens of separate drops; leaves and bubbles each move in one smooth path.
- **Calmer, more natural art:** softer light fields without visible rings, leaves that turn over as they fall, plain bubbles, rain with near and far drops. The light that followed the mouse is gone; hover now means a small lift and a soft shadow on clickable cards, and buttons that step up and press down.
- **One gear for all settings.** The sidebar footer now has language, dark mode, a **Settings** gear and the **Data & backups** shield. Appearance, Effects, Widgets, Profile and export are all inside Settings.

### v2.5 — effects and desktop widgets (v2.5.0)

Everything new is optional and can be switched off in **Settings → Effects** or **Settings → Widgets**.

- **Background art behind the pages:** aurora, waves, bubbles, falling autumn leaves, rain, grid or dots, in your theme's colours. Choose animated or still and soft / medium / bold, or turn it off. The art moves slowly, pauses while the window is hidden and stays still if you reduce animations.
- **See-through window** (desktop app, Windows 11): Mica or Acrylic, like on a Mac, with three transparency levels. Cards stay solid so text is easy to read. Switch back to the normal window at any time.
- **The title bar follows the app's light / dark mode.**
- **Hover effects:** off, subtle (cards lift a little) or rich (cards lift with a soft shadow, buttons step up and press down).
- **Custom mouse pointer:** arrow, dot or ring in your theme, accent or ink colour, normal or large, with its own look over buttons and links. Or keep the system pointer.
- **Desktop widgets** (desktop app): notes, tasks, calendar, focus timer and habits as small windows on your desktop that stay in sync with the app. Pin any of them on top of other windows.
- **Start with Windows** (desktop app): opens Nizam minimised when you sign in, so your widgets are ready.
- **Tasks:** when everything is done, the page says so ("All done") instead of showing an empty space.

### v2.4 — redesign (v2.4.0, v2.4.1)

- **New logo:** a bold geometric white **N** on an emerald → deep-forest gradient, with a **gold dot** where the stroke ends. It uses the colours of the default *Forest & Gold* theme. The app, taskbar, installer and PWA icons were all regenerated.
- **Calmer, more premium look** across every page. Cards are hairline-first with barely-there shadows, primary buttons are solid, selected filters are shown in ink, headings are semibold and tighter, and section icons sit in neutral tiles.
- **New Overview:**
  - **Hero:** the date, a greeting, a one-line summary of the day ("Today: 3 left to do · 2 on your calendar") and quick actions.
  - **Today's progress panel:** a ring with a single centred percentage (a check mark at 100%) plus a tasks / habits breakdown.
  - **KPI strip:** today's tasks, habits, month spending and what's next.
  - **Bento layout:** the wide card alternates sides from row to row.
- **Refined sidebar:** the active page has a tinted background and a slim brand bar, group labels are small and muted, and the progress bar is slim.
- **Faster:**
  - Entrance animations are shorter and capped, so a page settles in about 0.4 s instead of about 1 s.
  - Every page's code is preloaded in the background once the app is idle.
  - Page switches keep the current page on screen until the next one is ready, so there are no loading placeholders.
- **Colour themes reduced to four that belong together:** Forest & Gold, Azure & Navy, Nizam Indigo and Graphite. Anyone who used a removed theme is moved automatically to the closest one.

### v2.3 — data safety and new features (v2.3.0)

- **Data protection:**
  - The app never fills itself with sample data.
  - A first-run Welcome dialog offers four choices: start fresh, sample data, import a backup, or restore an automatic backup.
  - Automatic backups run in the background, and every destructive action saves a backup first.
  - Restore any backup from **Settings → Data & backups**.
- **Google Calendar sync** (desktop app): subscribe to any calendar's secret iCal address. Events appear read-only in the calendar, Overview and reminders, with time zones, recurring events and exceptions handled.
- **Focus timer:**
  - Any length you choose (presets or custom, up to 240 minutes), plus a +5 minutes button.
  - Breaks start automatically, with a long break every 4th session.
  - A draggable timer bubble inside the app, and a small always-on-top timer window while the app is minimised. You can hide either.
- **Habits** can have a description and resource links, such as the course you're following.
- **Tasks are grouped by day:** each day shows its done / total count, with completed and open tasks together.
- **Expenses:** move between months, see the spending trend and compare with the previous month.
- **Health, inspired by Lose It:**
  - A personal calorie budget from your sex, age, height, weight, activity level and weekly pace (Mifflin-St Jeor).
  - An exercise log with calories estimated from MET values, so remaining = budget − food + exercise.
  - A weekly under / over summary and a projected date for reaching your goal.
- **Soft (One UI) design style**, plus the Azure and Graphite themes.

## All versions

| Version | Date | Highlights |
|---|---|---|
| **2.8.0** | 2026-11-26 | Reminders, weather, Did you know?, customisable Overview and sidebar (collapse, reorder, hide), new Settings window, welcome tour with your name, right-click menu; notebook drawing pen, PDF export, full screen, named links; reworked effects with a working see-through window |
| **2.7.1** | 2026-11-24 | Settings → About (developer, links, copyright), copyright in the installer, LICENSE |
| **2.7.0** | 2026-11-24 | Notebook: attach files (PDF, Office, media, text, up to 25 MB) as cards that open in the page |
| **2.6.0** | 2026-11-24 | Notebook (rich-text pages, images, sources, page styles, Markdown export), habit year heatmap with logged time and colours, focus timer counts toward a habit, Graphite logo |
| **2.5.1** | 2026-11-22 | Faster: background art rebuilt (still by default, pauses while typing / in dialogs), calmer art without glows, one Settings gear in the sidebar |
| **2.5.0** | 2026-11-22 | Background art (aurora, waves, bubbles, autumn leaves, rain, grid, dots), see-through Mica / Acrylic window, title bar follows dark mode, hover effects, custom mouse pointer, desktop widgets (notes, tasks, calendar, timer, habits), start with Windows, "All done" tasks state |
| **2.4.1** | 2026-11-19 | Logo in Forest & Gold colours (emerald gradient, gold dot) |
| **2.4.0** | 2026-11-19 | Redesign: calmer design system, new Overview hero + progress panel + KPI strip, refined sidebar, faster page switches, 4 matching colour themes |
| **2.3.0** | 2026-11-19 | Data safety (Welcome dialog, automatic backups, restore), Google Calendar sync, custom-length timer with in-app bubble and mini window, habit resources, tasks by day, expense months, Lose It-style health, Soft style |
| **2.2.0** | 2026-11-13 | Health tracker with food diary, job board, `Ctrl + K` assistant (Arabic / English, voice), visual polish, Flat style |
| **2.1.0** | 2026-11-12 | Colour themes, font picker, custom date / time pickers |
| **2.0.0** | 2026-11-12 | Forest & Gold design, animations, Windows installer with auto-update |
