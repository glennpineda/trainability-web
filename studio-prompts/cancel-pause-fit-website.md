Glenn (22 Dec 2026): make the cancel and pause page fit the website too, the
same way fit=website already works on the contact, PT inquiry, gift card, join
and service pages.

trnblt.com now frames these with fit=website, each in a pop-up on the contact
page (trnblt.com/contact, from the Canceling card and the contact form's
Membership (cancel) and (pause)):

- https://trainabilitystudio.com/forms/cancel?theme=dark&fit=website
- https://trainabilitystudio.com/forms/pause?theme=dark&fit=website

The pop-up already has its own heading ("Cancel membership" or "Pause
membership"). Today, with fit=website, the page is drawn a size bigger (the
18px from applyFormTheme), but it still shows the logo (StudioMark) and the
"Your membership" title, with the line under it (src/public/CancelPage.jsx).

With fit=website:

- Leave out the logo, the business's name if shown, the "Your membership"
  title and the line under it, as ContactPage.jsx does with `fitSite`.
- Keep every step's own wording: the "To pause, first confirm it's you…"
  and the cancel intro, the code step, the membership choice, the reasons
  a membership can't be paused, and what's said when it's done.
- Keep fit=website (and theme=dark) on every address the page moves to,
  through formHref.
- Keep telling the website the page's height every time it changes, and the
  "sent" message, as now.

Without fit=website (the page opened on its own, or from the member portal),
nothing changes.

Don't change the cancel or pause rules, the notice wording, or what a member
can do here. Wording and layout only.

Check, on a phone and a desktop, in a frame with fit=website and on its own:
no logo or title in the frame, everything else the same, and the frame fits
each step with no empty band or cut-off. Use a demo member only; don't send a
code to a real member, and don't cancel or pause a real membership.
