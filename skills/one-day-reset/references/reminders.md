# Schedule observation reminders

At normal completion, after delivering the summary, offer the proposed reminder times alongside the Life Game Board in one short confirmation question. A clear request with sufficient timing details authorizes scheduling. Otherwise ask once about the proposed schedule and wait for the user's confirmation. If they decline or want to stop, leave scheduling there.

| Local time | Reminder text (translate into the user's language) |
| :--- | :--- |
| 11:00 | What are you doing right now? Is it what you meant to do? |
| 14:30 | In the past two hours, did you notice a moment when you put something off? |
| 18:00 | What did you do today mainly out of habit? |
| 21:00 | When did you feel most engaged today? Bring one moment to your check-in. |

1. Use tomorrow by default, or today's remaining times if the user asks to start today. Resolve relative dates in the user's local time. Infer the timezone only when reliably available. Include any needed clarification in the same schedule question, with the date, timezone and destination if relevant. Check that every proposed occurrence is still in the future before creating it.
2. Discover and invoke the current agent's native task scheduler to create the approved reminders as scheduled tasks. A message listing the times, an HTML panel, and a calendar file do not create scheduled tasks. Keep the prompts generic and leave personal answers, identity statements, and excerpts out of the payload. Use the current conversation or the destination the user chose.
3. Read the tool results and report the dates and times actually saved. If only some were created, say which still need attention and retry only failed occurrences after confirming they aren't already saved. When no scheduler is available, say so and provide the times and text for manual setup. Provide a calendar file only if requested.
4. If the user asks for the optional 30-night check-in, schedule one nightly 21:00 prompt with a 30-occurrence limit or a supported equivalent. Start after any one-off 21:00 reminder on the observation day so there is one prompt per evening. Use a brief prompt such as “Which action did you try today? Reply with ‘check in’.” If the scheduler cannot guarantee an end date, tell the user what it supports and let them choose.

When a reminder fires, send the question on its own. Treat the user's reply as an observation. On a check-in, use that observation to revisit the board or the next action when the user wants to. If the original context is unavailable, ask for the action they were trying.
