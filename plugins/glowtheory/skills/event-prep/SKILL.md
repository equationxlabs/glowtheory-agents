---
name: event-prep
description: Build a countdown skincare plan for an event like a wedding, photo shoot, big date, interview or beach trip, saved to the user's GlowTheory app. Use when they mention an upcoming event and want their skin ready for it.
---

# Event prep

1. Ask for the event type and date if they didn't say. Ask if they're open to a professional treatment.
2. Call `get_my_glow_context` so the plan fits their routine and concerns.
3. If they're open to treatments, call `recommend_treatments_for_me` and only suggest ones with enough recovery time before the date.
4. Call `create_event_prep_plan`. It saves the plan so it shows in their GlowTheory app.
5. Summarize the plan by week, then the last 3 days and the day itself. Flag what to stop before the event, like new actives or strong exfoliants in the final week.

Treatment info is educational. Tell them to confirm timing with the clinic.
