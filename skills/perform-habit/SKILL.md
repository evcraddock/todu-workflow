---
name: perform-habit
description: Follow a todu habit's instructions and check it off for today when complete. Use for "handle habit", "do habit", or "perform habit".
---

# Perform Habit

Find the requested habit by ID or unique name using the native habit tools. If no habit matches, report that. If several match, ask which one to use. Read the description with `habit_show` and check today's status. If already checked in, tell the user and stop without repeating the work.

Follow the description for today's activity. For anything only the user can do or verify, ask whether they completed it today unless they already told you. A request to handle a habit is not proof of completion. If anything remains incomplete, leave the habit unchecked and explain what's left.

Once complete, recheck today's status with `habit_list`. Only if still unchecked, call `habit_check` once with the explicit habit ID. It toggles today's check-in, so never retry blindly. Verify the result with `habit_list` and report it in chat. Do not add a habit note.
