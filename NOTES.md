# Notes on Fixes

1) Short explanation of a bug fixed
- Bug: Bookings were allowed to overlap because the backend only checked whether the new booking's start date fell inside an existing booking. This missed other overlap cases (e.g., new booking fully contains an existing booking or ends inside it).
- Fix: Replaced the overlap test with an inclusive range overlap check: `start_a <= end_b and start_b <= end_a` so any intersecting ranges are detected.

2) Example overlapping booking the original code allowed but is now blocked
- Existing booking: 2026-01-10 → 2026-01-15
- Attempted booking: 2026-01-08 → 2026-01-12
- Original behavior: Allowed (because the new booking's start date 2026-01-08 was outside the existing booking), but ranges overlap.
- New behavior: Blocked by the improved overlap detection.

3) AI tools used and verification
- I used GPT-assisted coding (local Copilot-style guidance) to propose changes.
- Verification: I inspected the code, updated unit logic, and manually reviewed date math and overlap conditions. I also ran basic static checks by reading the modified files and ensuring consistent use of inclusive-day billing and maintenance filtering.

Files changed:
- `app.py` — fixed rental day calculation, overlap logic, maintenance filtering, and booking validation (inline comments added).
- `index.html` — ensured totals recalc when end date changes and update after equipment load (inline comments added).

If you'd like, I can run the Flask app here and perform a few example API calls to demonstrate the fixes interactively.
