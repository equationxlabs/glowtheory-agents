---
name: routine-check
description: Check the user's GlowTheory skincare routine for active conflicts, too many actives, repeated ingredients and products they own but don't use. Use when they ask "is my routine ok?", "am I overdoing it?", "what should I skip tonight?" or want their routine reviewed.
---

# Routine check

1. Call `get_my_glow_context` to load their profile, concerns, routine and shelf.
2. Call `analyze_my_routine_safety` for conflicts, irritation load and scheduling cautions.
3. Call `get_my_ingredient_overview` for repeated ingredients and shelf overlap.
4. Reply in this order, in plain words:
   - What's working, in one or two lines tied to their concerns.
   - Anything to change, most important first. Say which step, AM or PM, and what to do instead (move it, alternate nights, drop it).
   - Shelf products that could replace a step, so they use what they already own.
5. If their skin feels irritated right now, suggest a short, gentle night: cleanser, moisturizer, no actives. Offer to log it with `log_skin_checkin`.

Keep it educational. Say "may" where the evidence is mixed, and suggest a dermatologist for anything painful, spreading or long lasting. Never diagnose.
