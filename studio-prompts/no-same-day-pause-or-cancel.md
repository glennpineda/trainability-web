Glenn (7 Dec 2026): "Let's not allow the members to cancel or pause their
membership the same day as they are requesting it."

A member's own pause or cancel never takes effect on the day they ask. The
earliest it can start or end is the next day, on the place's own clock. This
covers everywhere a member does it themselves:

- the member portal's Pause (`/api/me/membership/freeze`, `freezeSelf`);
- "Pause instead" on their cancel (`/api/me/membership/save-pause`,
  `savePauseSelf`);
- their cancel (`/api/me/membership/cancel`, `cancelSelf`), the cancel page
  on the website (`/forms/cancel`, CancelPage.jsx), and anything Billy
  can do with a membership, if he can.

The front desk, admins and masters (Concierge) keep what they can do today.

**Pause.**
- In `freezeProblem` (own-memberships.js), a pause the member makes
  themselves starts tomorrow at the earliest. Refuse today with a plain line,
  e.g. "A pause starts tomorrow at the earliest.", and its own code.
- The date picker in the portal and in "Pause instead" doesn't offer today.
  Its first day, and any default, is tomorrow.
- A pause the desk makes may still start today, as now.
- The longest-ahead rule (`PAUSE_AHEAD_MONTHS`) and every other rule stay as
  they are.

**Cancel.**
- A member's ordinary cancel already ends at the close of the paid period.
  Make sure it can never end on the day they ask, for example when the
  paid-through day is today. Then it ends tomorrow at the earliest, and
  the 48-hours' notice rule decides whether the next payment is still
  charged, as now.
- Leave the two that end at once as they are: calling off a membership that
  hasn't started (`rescind`, "before"), and the right to cancel within five
  business days of joining (Civil Code 1812.85, `rightToCancelUntil`). That
  one is the law and ends "that day" in our terms; don't change it. Tell me
  if anything else ends a member's own membership on the same day.

**Words.**
- Wherever the portal, the cancel page and Billy describe pausing or
  cancelling, say it starts or ends tomorrow at the earliest, not today.
- Add it to MANUAL.md where members' pauses and cancels are described, and
  to the CHANGELOG.

Don't test against the live site or change live data. When it's live, tell
me the build number, and what the portal now says about when a pause can
start, word for word.
