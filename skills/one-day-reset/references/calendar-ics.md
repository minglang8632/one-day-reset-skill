# Calendar Reminders Spec (`.ics`)

Generate standard RFC 5545 `.ics` files that users can double-click to import into **Apple Calendar, Google Calendar, or Outlook** — zero cron jobs, background daemons, or OS permissions required.

Use floating local time (`YYYYMMDDTHHMMSS` without `Z`) unless the user gives an explicit IANA timezone, so the alarms fire at their local clock time across devices. Always place `DTSTART` before `DTEND`. Escape commas (`\,`), semicolons (`\;`), and newlines (`\n`) inside values.

---

## File 1: `./autopilot-interrupts.ics` (Generated after Part 1)

Contains the **6 exact timed Autopilot Interrupts** for the reset day (`YYYYMMDD`), plus **3 optional downtime contemplation reminders** (e.g., morning commute `08:30`, afternoon walk `16:15`, pre-sleep `22:00` — or bundled into a single all-day reference note if the user prefers fewer pings).

### Privacy Modes
- **Full Mode (Default)**: Put the question directly in `SUMMARY` so it breaks autopilot the instant the lock screen lights up.
- **Discreet Mode**: Put `Reset Interrupt #1` … `Reset Interrupt #6` in `SUMMARY`, and place the exact question inside `DESCRIPTION`.

### RFC 5545 Template (Full Mode)

```ics
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//One-Day Reset//Life Reset Skill//EN
CALSCALE:GREGORIAN
METHOD:PUBLISH
X-WR-CALNAME:1-Day Life Reset Interrupts
BEGIN:VEVENT
UID:reset-int-1-YYYYMMDD@one-day-reset
DTSTAMP:YYYYMMDDT000000Z
DTSTART:YYYYMMDDT110000
DTEND:YYYYMMDDT110500
SUMMARY:What am I avoiding right now by doing what I'm doing?
DESCRIPTION:Autopilot Interrupt 1/6. Pause for 60 seconds. Be brutally honest — don't rationalize.
BEGIN:VALARM
ACTION:DISPLAY
DESCRIPTION:Autopilot Interrupt 1/6
TRIGGER:-PT0M
END:VALARM
END:VEVENT
BEGIN:VEVENT
UID:reset-int-2-YYYYMMDD@one-day-reset
DTSTAMP:YYYYMMDDT000000Z
DTSTART:YYYYMMDDT133000
DTEND:YYYYMMDDT133500
SUMMARY:If someone filmed the last 2 hours\, what would they think I want?
DESCRIPTION:Autopilot Interrupt 2/6. Trust only movement\, not intentions.
BEGIN:VALARM
ACTION:DISPLAY
DESCRIPTION:Autopilot Interrupt 2/6
TRIGGER:-PT0M
END:VALARM
END:VEVENT
BEGIN:VEVENT
UID:reset-int-3-YYYYMMDD@one-day-reset
DTSTAMP:YYYYMMDDT000000Z
DTSTART:YYYYMMDDT151500
DTEND:YYYYMMDDT152000
SUMMARY:Am I moving toward the life I hate or the life I want?
DESCRIPTION:Autopilot Interrupt 3/6. Check your trajectory right now.
BEGIN:VALARM
ACTION:DISPLAY
DESCRIPTION:Autopilot Interrupt 3/6
TRIGGER:-PT0M
END:VALARM
END:VEVENT
BEGIN:VEVENT
UID:reset-int-4-YYYYMMDD@one-day-reset
DTSTAMP:YYYYMMDDT000000Z
DTSTART:YYYYMMDDT170000
DTEND:YYYYMMDDT170500
SUMMARY:What's the most important thing I'm pretending isn't important?
DESCRIPTION:Autopilot Interrupt 4/6. Name the thing you're quietly ignoring.
BEGIN:VALARM
ACTION:DISPLAY
DESCRIPTION:Autopilot Interrupt 4/6
TRIGGER:-PT0M
END:VALARM
END:VEVENT
BEGIN:VEVENT
UID:reset-int-5-YYYYMMDD@one-day-reset
DTSTAMP:YYYYMMDDT000000Z
DTSTART:YYYYMMDDT193000
DTEND:YYYYMMDDT193500
SUMMARY:What did I do today out of identity protection vs genuine desire?
DESCRIPTION:Autopilot Interrupt 5/6. Notice where you defended your old self today.
BEGIN:VALARM
ACTION:DISPLAY
DESCRIPTION:Autopilot Interrupt 5/6
TRIGGER:-PT0M
END:VALARM
END:VEVENT
BEGIN:VEVENT
UID:reset-int-6-YYYYMMDD@one-day-reset
DTSTAMP:YYYYMMDDT000000Z
DTSTART:YYYYMMDDT210000
DTEND:YYYYMMDDT211500
SUMMARY:When did I feel most alive today? When did I feel most dead?
DESCRIPTION:Autopilot Interrupt 6/6 + Evening Synthesis.\n\nBonus walk/downtime prompts:\n1. What would change if I stopped needing people to see me as <Q9_OLD_IDENTITY>?\n2. Where in my life am I trading aliveness for safety?\n3. What's the smallest version of the person I want to become that I could be tomorrow?\n\nOpen your agent now and type "evening" to synthesize your day and build your Life Video Game Board.
BEGIN:VALARM
ACTION:DISPLAY
DESCRIPTION:Evening Synthesis Ready
TRIGGER:-PT0M
END:VALARM
END:VEVENT
END:VCALENDAR
```

---

## File 2: `./daily-levers.ics` (Optional — Offered After Part 3)

If the user wants recurring calendar blocks for their next 30 days after generating `life-game-board.md`:
1. **Daily Levers Block**: `RRULE:FREQ=DAILY;COUNT=30`, at the user's chosen timeblock (default `08:00`–`09:00`), listing their 2–3 Daily Levers in `DESCRIPTION`.
2. **Weekly Cybernetic Steering**: `RRULE:FREQ=WEEKLY;BYDAY=SU;COUNT=4`, Sunday `18:00`–`18:15`, prompting them to open their agent and type `steer`.
