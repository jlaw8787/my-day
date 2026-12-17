# My Day

A simple daily dashboard for someone living with Alzheimer's or another dementia, set up and managed by a carer. Built to run full screen on an iPad.

One page (`index.html`) plus an offline helper (`sw.js`), app icons and `manifest.json`. No server, no sign-up. All information stays on the device. Works offline once opened.

## What it does

- **Time of day:** the home screen says it in words, for example "It's Thursday afternoon", to help with orientation.
- **Night screen:** between set hours (default 8pm to 6am) the home screen turns into a dark, calm screen with the time, "It's night time. Time for bed." and an optional comforting line from the carer. Reminders still pop up. "Show my day" brings the tiles back for 3 minutes. Set it in Look and sound.
- **My Tablets:** answers "Did I take my tablets?" Shows each tablet reminder for today as taken (with the time), not taken yet, or later today, with an "I have taken them" button. Add a photo of the tablets to a medication reminder so it shows on the pop-up and this page.
- **Where is everyone?:** answers "Where is Sal?" and "Is anyone coming today?". Carers set routines once (for example Sal at work weekdays 12 to 5) and add visits. The tile and page update through the day, and the morning summary includes them. Set up in the carer area under Where is everyone.
- **Home dashboard** that always fits on one screen. Tiles resize to fill the space, whether there are 2 or 12.
- **Fully customisable tiles:** order (drag), size (normal, wide, big), colour, icon or photo, label, show or hide, live info on or off. Quick layouts: Everything, Simple (4 big tiles), Very simple (2 tiles).
- **Read aloud:** tap anything to hear it. Choice of voice and speed.
- **My Day:** a morning summary of the day in plain words, with who is taking them to appointments, weather and what to wear.
- **Reminders:** full screen pop-up with a chime, read aloud. Repeat daily, weekly, fortnightly, chosen days, monthly or every few days. Done and snooze buttons.
- **Calendar:** add appointments, or import from Google Calendar or Outlook (.ics file or secret iCal link).
- **Weather:** current and 4 day forecast with carer-written clothing advice for each temperature range.
- **Audio messages:** record a familiar voice, pair it with a photo, and put it on the home screen as a tile.
- **About Me and My People:** name, address, medicines, allergies, and big Call buttons for family.
- **How I Feel:** the person taps a face; it goes into the wellbeing log.
- **Carer area (PIN protected, starts as 1234):** medical details, contacts, wellbeing log with trend chart, CSV export, printable GP report, family update to share, full backup and restore (including recordings), help and information links.

## Setting up on an iPad

1. Open the GitHub Pages link in Safari.
2. Tap Share, then **Add to Home Screen**. Do this **before** setting anything up. The Home Screen app keeps its own information, separate from Safari, so anything set up in Safari will not carry across.
3. Open My Day from the new icon and do the setup there.
4. In iPad Settings: Display and Brightness, set Auto-Lock to **Never** and keep it plugged in. Reminders only run while the screen is on. My Day also asks the iPad to stay awake while it is open.
5. Tap the screen once after the iPad is turned on. iPad only allows sound and speech after a tap, so this switches on the chime and read aloud for later reminders.
6. Optional: Settings, Accessibility, **Guided Access**, to lock the iPad to this app.

## How reminders behave

- A reminder pops up at its time with a chime and is read aloud.
- If the iPad was asleep or the app was closed, reminders from the last hour still show when it wakes, marked "Missed earlier". Older ones are skipped.
- Several due at once show one after the other.
- A reminder never shows twice in a day, even after a reload, unless it was snoozed.

## Limits worth knowing

- Reminders pop up while the app is open on screen. There are no background push alerts without a server.
- Calendars are not live-synced. Re-import the .ics file, or press Refresh on a linked address (some providers block this).
- Data lives in the browser on that device. Use **Share and backup** to copy it to another device. On iPad the backup opens the share menu (Save to Files, AirDrop, Mail).
- After an update is pushed, the iPad picks it up the next time My Day is opened with internet. Bump the version in `sw.js` with each change.
- Health information is general and educational only, not medical advice.
