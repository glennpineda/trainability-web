# Changelog

What changed on the website from one release to the next. The version and
build are in the footer of every page, e.g. "3.0.1 · Ianthine".

## 3.0 Ianthine

3.0 opened on 23 October 2026 at build 3.0.1.

- **The gym's website.** Rebuilt from the WordPress site at trnblt.com: home,
  Mission, Potrero Hill, personal training, open gym membership, reserve
  a studio, assisted stretching, nutrition guidance, our team, contact and the
  privacy policy (word for word). Built around the slogan, You belong here.
- **The team from Studio.** Trainers and staff, with names, titles, bios,
  photos and locations, come from Studio's public team list (`npm run team`).
  Trainers are anyone who trained a client in the past 90 days; locations are
  where they trained, else their default place.
- **Fuad on the team page and the nutrition page.** Fuad Al Qudsi of FuadFit,
  who isn't in Studio, is a website-only card with the staff
  (src/partners.json). The nutrition page has his headshot and a food photo,
  both from fuadfit.com, used with his OK.
- **Filter the team by location.** All locations, Mission or Potrero Hill,
  from Studio's places; the choice is in the address (team/?location=mission).
- **Studio's PT inquiry form** is embedded on the personal training page.
- **Reserve a studio with Studio.** The reserve a studio page embeds Studio's
  website reserve page for Potrero Hill, in place of GloFox's booking page.
- **Free day pass dialog.** The Free day pass buttons open a dialog instead
  of leaving the page: what a day pass is, that it's usually $30 and the first
  is free, Potrero Hill's opening hours, its address (opening the phone's
  maps app) above a map, and that there's no booking: come in and the front
  desk sets you up.
- **Opening hours from Studio.** Potrero Hill's hours across the site come
  from the location's hours in Studio (`npm run team`), with the site's own
  as a fallback.
- **Member login.** A Member login link in the header and footer opens a
  panel that asks for the member's email and whether to email or text the
  code, then hands over to Studio's member portal to finish signing in.
- **Apps.** An Apps menu with pages for Trainability Studio (the member
  portal) and Trainability Coach (the coaching app for trainers), using the
  "What this is" content from each app's sign-in page.
- **The whole menu fits on tablets.** From 768px wide up, every menu item
  stays on one line, set smaller on tablets and small laptops (the wordmark
  gives way to the mark below 920px); phones get the ☰ menu.
- **App screenshots on the Studio and Coach pages.** Each hero has three of
  the app's screens, tilted and floating on a slow magenta and cerulean glow
  (still when the device asks for less motion), from the apps' own
  screenshots (`npm run app-shots`). Coach's logo is the new side-by-side one
  from its kit.
- **Holiday hours from Studio.** Read live in the browser from Studio's team
  list: a bar under the header in the 14 days before, a note next to Potrero
  Hill's hours, and "Today we're closed" in the day pass dialog.
- **Google reviews on the location pages.** "What people say" above Find us
  on Mission and Potrero Hill: the Google rating, the number of reviews and up
  to five of them, loaded from Google's Places API on each visit.
- **Initials for now on the team page** while the photos are redone
  (`teamPhotos` in site.json); "Our team" (the trainers, with Fuad) and "Our
  staff".
- **A quieter first screen.** The home hero is the name and "You belong
  here." only, with a bouncing chevron that fades once you scroll; the intro
  and buttons sit just below it.
- **Pick your gym slideshows.** Each location card fades through four photos
  of its gym, each slowly zooming; still with reduced motion.
- **A note from Glenn.** The home page's "Not a big-box gym" section has a
  welcome from the owner, with his photo, his signature and a link to Our
  story.
- **Our story as a timeline.** The chapters branch left and right off one
  magenta-to-cerulean line, each with its year or label and an icon.
- **Contact form and Cancel membership.** The Contact page embeds Studio's
  contact form, which lands in Concierge › Messages, and a Cancel membership
  dialog posts straight to it. The business email is no longer shown anywhere
  on the site; the privacy page points to the form.
- **Fresh styles after every change.** Pages link to styles.css, main.js and
  hexes.js with a fingerprint of the file, so browsers never mix a new page
  with old styles.
- **Join online with Studio.** The membership page's Buy online buttons go to
  Studio's Join page (trainabilitystudio.com/forms/join) instead of Glofox.
- **Old links still work.** `/t2/bookstudio` forwards to Reserve a studio;
  more old addresses can be listed under `redirects` in src/site.json.
- **Found in search, shared well.** Each page has a canonical address and
  link-preview tags with a whole image address (previews in iMessage,
  WhatsApp and Slack show the gym). The build writes sitemap.xml and
  robots.txt, and the home and location pages carry the gyms' business
  details for Google (addresses, phone, Potrero Hill's hours from Studio).
- **A friendly "page not found".** src/pages/404.html, written as 404.shtml
  and 404.html, with links that start from the site's top.
- **A tidier footer.** Two rows of three: the slogan, Mission and Potrero
  Hill (their titles on the slogan's line), then the links grouped under Train
  with us, Members & apps and About us, in lighter titles. Privacy policy sits
  on the bottom line.
- **Full-width text and forms.** The contact and personal training forms sit
  below their text at the full width, and intros, section intros and
  paragraphs are no longer capped narrower than the page.
- **Our story, reordered and refocused.** "A home for orphan trainers" comes
  before "For Jon", and the apps chapter is now "Behind the scenes / More
  time for you", about what our clients get rather than the software. The
  last chapter is "Beyond 2026", its year kept current by the page.
- **Book assisted stretching.** The stretching page's Book a session buttons
  open a dialog (name, email, phone, best times of day, a note) that's sent
  to Concierge › Messages. It and Cancel membership share one request-dialog
  script, and their thank-yous point to the contact form, not the phone.
- **Terms and conditions.** Moved from trnblt.com/terms word for word, its
  contact lines pointing to the contact form and trainability.org; linked
  beside Privacy policy in the footer.
- **Pause and cancel in one step.** The membership page's links open the
  contact form set to a pause, or the Cancel membership dialog; the contact
  page passes ?topic= and ?place= to Studio's form and opens #cancel.
- **More old addresses forward:** /t1, /t2, /t2/stretching, /pt and /main/pt.
- **Search engine tune-up.** Titles name what and where (e.g. "Private
  Personal Training in the Mission, SF"), descriptions fit in results, the
  home heading names the business for search, gallery photos describe the
  place, and each page's first big picture is fetched first. A server rules
  file (htaccess → dist/.htaccess) sends http and www to
  https://trainability.org and lets browsers keep files, acting only on
  trainability.org addresses.
- **Why are you cancelling?** Cancel membership asks an optional reason,
  picked from Studio's list (choices.cancelReasons), with their own words for
  Other (live with Studio 3.1.1950). If Studio ever sends no list, a plain
  box asks for it in their own words instead.
- **Stretching requests by topic.** Book a session sends topic "stretch" with
  its times, so Messages lists it under Stretching for assigning.
- **Powered by Studio.** Member login ends with "Powered by" and the Studio
  logo and wordmark, linking to the Studio page.
- **Meet the team here.** Mission and Potrero Hill link to the team page
  filtered to that location.
- **trnblt.com is the address.** Every page, link preview and search listing
  names https://trnblt.com; trainability.org (and www, and http) forwards there.
- **Terms brought up to date** (effective 26 Oct 2026): texting as Studio
  sends it today (48 and 36 hours, HELP, sign-in codes, Refill by text, opt-in
  news), independent trainers, phone calls and the assistant, sign-in codes,
  a Memberships section (automatic renewal, 14 days' notice, no refunds, the
  $50 early fee, pauses), reservations and no-shows, refills, electronic
  signatures. The membership page's cancel line now says 14 days too.
  Checked against California law: the five-business-day right, every way to
  cancel (app, form, email, mail, in person), refunds for moving, disability,
  death and reduced facilities, 7-30 days' notice of a price change, the
  annual reminder, calls with the assistant transcribed (said so), and no
  release of gross negligence.
- **Membership policy of 26 Oct 2026.** 48 hours' notice before the next
  payment (Contact's card and Cancel membership dialog, the membership page,
  the Terms); a payment taken after a request that came in time is refunded.
  Five business days to change your mind, with a full refund; the $50 fee
  after only one billing cycle, with no fee for moving, disability or a
  reduced facility; pauses of 14 days to 2 months, twice a membership year;
  the Monthly plan renews monthly, its price locked for the first 12
  months, then changeable with 30 days' notice. Privacy
  policy: phone calls answered and transcribed by Billy.
- **Dispute resolution and arbitration** (Terms section 24): the same as
  section 11.2 of the Membership Agreement, (a) to (m), saying "you" for
  "Member"; section 23 points to 24(l).
- **Analytics with Umami** (cookie-free), on once site.json has the website
  ID, counting on trnblt.com only: free day pass, member login and code sent,
  call, directions, buy online, Put Studio on your phone, Meet the team here,
  cancel and stretching opened and sent, team filter, other sites visited,
  read to the end, not found, and Studio forms sent (once Studio says so).
  The privacy policy's cookies section says what it records.
- **IndexNow.** Each deploy tells Bing (and the other IndexNow engines)
  which pages changed (scripts/indexnow.mjs), with its key file at the
  site's top.
- **Ask Billy.** A chat button at the bottom right of every page opens a
  panel to ask the app's assistant (Studio's /api/forms/billy, no cookies):
  his greeting, typing indicator, links in his answers, the conversation
  kept for the visit with Start over, errors in his place (429 waits, 503
  hides the chat), full screen on phones. Umami counts opening it and
  questions asked, never what was asked.
  The privacy policy says where chat questions go (Studio, and Anthropic).
  Billy's face (Glenn's drawings, from Studio's assets/billy) is the chat
  button, waving and turning like a coin into a chat bubble and back, with an
  "Ask me" label beside it, and in the panel he waves hello, listens while you type, thinks
  while he waits, talks as his answer arrives and looks sad at an error.
- **Team filter:** anybody with no location in Studio shows under both
  Mission and Potrero Hill.
- **Mission page:** no longer says the studios are sanitized every hour.
- **Home page wording: private microgyms.** New lines for the Mission and
  Potrero Hill cards, Reserve a studio and the page description; Our Story
  opens with "In 2020, we built Trainability around a simple idea…".
- **Member login links to installing Studio** on a phone or tablet.
- **No Apps menu.** The top menu is about the gyms now: Studio, Coach and
  Billy are under Members & apps in the footer.
- **What people say, on the home page**, between "Not a big-box gym" and
  "Visit us": four short quotes from our Google reviews (Michael Neri, Riley
  Smith and Karen Madero at Potrero Hill, Brad Stam at the Mission), word for word, in
  the page itself (src/highlights.json, kept by hand, since Google's terms
  don't allow copies of its review data), and each location's live Google
  rating and count as a chip linking to its reviews. "Read Mission reviews"
  and "Read Potrero Hill reviews" go to the location pages' reviews
  (#reviews), which now scroll into view once loaded.
  A monthly check (scheduled task monthly-review-check, 1st of the month)
  looks for new reviews and suggests better quotes; it never changes the site.
- **Meet Billy** (billy/): a page about Billy, the personal assistant across
  the website, Studio, Coach and the phone, in the Apps menu and the footer:
  where he is, what he does for members and for trainers, his moods, and
  what he won't do. "Ask Billy now" opens the chat.
- **Footer: Install Studio on your phone or tablet** (was Put Studio on your
  phone; "or tablet" to match Studio's page)
  now comes before Trainability Studio and Trainability Coach, which lose the
  ® in the footer.
- **Put Studio on your phone.** trnblt.com/app forwards to Studio's
  install page (trainabilitystudio.com/install, Studio 3.1.2044), for emails;
  linked from the Studio page and the footer.
- **Services menu:** Open gym membership first, then Personal training.
- **Versioning.** The site carries a version, build and code name, the same
  way Studio does.
- **Magenta and cerulean.** The brand colours are magenta (`#c44e9b`, from
  the Trainability and Studio logos) and cerulean (`#007ba7`, from Coach's).
  Buttons, the header's edge, the featured card, step numbers and highlighted
  words use a gradient between the two. Behind white text (buttons, step
  numbers) the magenta is deepened to `#b8448f` so the text stays readable.
- **Dark, like a gym.** The site is dark throughout: near-black backgrounds,
  big condensed uppercase headlines (Barlow Condensed), and the brand colours
  glowing against them.
- **Floating hexagons.** Studio's drifting hexagons, in shades of magenta and
  cerulean, behind every page; the heroes sit on top. Still for people who
  turn motion down, gone for those who ask for more contrast.
- **The real logos.** The Trainability mark and the TRAINABILITY® wordmark
  (from Studio's lettering) are in the header and footer; the mark is also
  the favicon. `assets/logos/` also holds the Studio and Coach logos.
- **Potrero Hill tour video.** Glenn's 2½-minute walk-through of the gym sits
  at the top of Inside the gym on the Potrero Hill page (1080p, 59MB, loads
  only when played). Umami counts each play as Video played.
- **"Verify you are human" on our own forms.** Cancel membership and Book a
  session (stretching) show Cloudflare Turnstile above Send. It loads only
  when the form is opened, and the form won't send until it's ticked (if
  Cloudflare can't load, it sends without it). Studio checks the token. The
  privacy policy says so under Spam protection.
- **Our Story: Built by us, for you.** The software chapter left the timeline
  and became its own section after the buttons: an introduction to the apps,
  with cards for Studio, Coach and Billy linking to their pages. Billy has a
  wordmark to match Studio's, BiLLY, in the TRAINABILITY® lettering with a
  lowercase i and a purple to blue gradient (scripts/billy-wordmark.mjs). The
  word alone stands for his name in "Ask BiLLY" on the chat and "Meet BiLLY."
  on his page.
- **Cancel membership is Studio's own page.** The contact page's dialog no
  longer asks for name, phone and a reason and sends a message: it shows
  trainabilitystudio.com/forms/cancel, where the member confirms who they are
  with a code and cancels from their member page. The frame loads only when
  the dialog opens, sizes itself from the page's height messages, and Umami
  counts each finish as Form sent (cancel). The membership page's link says
  "cancel your membership online".
- **Billy's chat checks for a person, once.** When the chat opens it draws
  Cloudflare Turnstile in its "only when needed" mode, so most visitors never
  see a box. The first question carries its token; Studio answers with a pass
  that the rest of the conversation uses instead, and the box goes once it's
  given, so nobody ticks twice.
- **Studio's forms are dark.** The contact form, training inquiry, studio
  reservation and cancel page are framed with `theme=dark`, so they match
  the site instead of standing out as white boxes.
- **Call us reaches Billy.** The contact page's Call us card now calls Billy
  at (415) 800-1425, shown in its title, and says he picks up 24 hours a day for most
  common questions; the front desk at Potrero Hill, (415) 594-6019, is a blue
  link of its own in the text below.
- **BILLY in capitals again.** The wordmark's i is the TRAINABILITY® wordmark's
  own capital I, in the Our Story card, "Meet BILLY." and "Ask BILLY".
- **Links without underlines.** Links in the text are known by their colour
  and underline only under the pointer.
- **Terms and Privacy match Studio.** Both checked against Studio's code and
  updated, effective 7 November 2026: what's kept of Billy's calls (a short
  summary, no recording or transcript) and who carries them (Twilio, Anthropic,
  ElevenLabs); the full list of texts, STOP stopping all of them, news by email
  only, and quiet hours for scheduled messages; Anthropic beyond the website
  chat; sign-up photos; Turnstile on Billy's chat; the cancel page and the fee
  charged when you cancel; saved-card limits; Refill automatically only once
  the client accepts; what's shared with your trainer; under-18s only with a
  parent or guardian; and no email address in the arbitration opt-out.
- **Membership prices say more.** Monthly mentions the $50 fee for cancelling
  after only the first month (instead of the 12-month price lock); Single
  month is now Prepaid, from $149: one month at $149, or two or three at $129
  a month, with no commitment; With a trainer goes back to the regular
  monthly rate when you stop training with them.
- **Gift cards.** A new page at /gift-cards/: how a gift card works, what it
  pays for, and buttons to Studio's gift card form. Linked from the Services
  menu, the Membership page and the footer.
- **How busy is it?** Each location page has a new section that shows how
  busy the place usually is, hour by hour, for today and the next six days:
  Quiet, Steady or Busy, never a head count. It also says how busy it is
  right now. It reads Studio's `/api/forms/busy` on every visit and shows
  only the hours the place is open. It stays hidden for a place Studio has
  no estimate for, or when Studio doesn't answer.
- **Holiday hours on the Potrero Hill page.** Under the opening hours in
  Find us, a list of every holiday and special day Studio has coming up
  (the next 60 days): the date, the holiday's name, and "Closed" or the
  hours. It's read from Studio on each visit, so a day saved in Studio shows
  right away and drops off once it's past. With none coming up, the list
  doesn't show.
- **A team photo on Our team.** The page's hero background is now the
  team's holiday group photo, instead of the Potrero Hill gym. Between the
  trainers and the staff, a wide photo of the team together outside.
- **Contact form: Membership (cancel) and (pause) open at the top.** Picking
  either opens Studio's cancel or pause page inside the contact form's frame.
  The page now scrolls back up to the top of the frame, so the new page's
  title shows, and the frame shrinks to fit that page instead of staying as
  tall as the contact form.
- **Billy's tip on cancelling and pausing.** On the contact page, the first
  time Studio's cancel or pause page opens (from the contact form's
  Membership (cancel) or (pause), or the Cancel membership box), Billy pops
  up in the middle and explains how it goes on that page: the email, a code
  by email or text, then Cancel membership or Pause, with the notice rule
  for cancelling and the pause rules. He adds that it can also be done in
  the member portal. **Got it** goes back to the form, and **Go to my
  member portal** opens the sign-in. It shows once per topic per
  visit.
- **Membership (cancel) and (pause) open in a pop-up.** Picking either in
  the contact form now opens Studio's cancel or pause page in a pop-up, as
  the Canceling your membership? card does (a new **Pause membership** one
  for pausing). In the contact form's place, a note says it's open in its
  own window, with **Open it again** and **← Back to the contact form**. trnblt.com/contact/#pause
  opens the pause one directly, as #cancel does the cancel one.

- **Studio page demo videos.** Short looping videos of the app on the Studio
  page: reserving a studio on the phone, Momentum, checking in at the kiosk
  with a key tag or by name and PIN, the foyer's schedule screen, the
  nightly mix Billy writes, and the team's side (the desk booking a studio,
  a client's record, adding a trainer). They play only while on screen, use a
  phone version on phones, and show a still under reduced motion.

- **Studio page: for members, for clients, for trainers.** The page's
  sections are grouped by who uses them, in three panels side by side. Swipe
  (or pick a title) to change role; the next panel peeks in on the right.
  trnblt.com/studio/#for-clients and #for-trainers open on that one.

- **Studio page: four more demo videos.** For clients, buying more sessions by
  replying BUY to a text. For trainers, taking time off in one go, getting
  paid by clients, and ringing up a sale at the desk's Store.

- **Studio page hero screenshots.** The three phones behind the Studio
  page's title show the app as it is now: the sign-in page, the Schedule and
  Clients, from Studio's manual (21 Nov 2026). Clients takes the place of the
  old Momentum screen.

- **Studio page headline, typed.** The headline is now Studio's sign-in
  page's: "Your training." typed, then "Your schedule.", "Your clients.",
  "Your members." and "Your studio’s day.", over "All in one place.", with the
  same timings and the colour pouring down over both lines on the last one.
  With motion reduced, "Your training. All in one place." simply stands.

- **Studio page: Billy, at your side.** Above "Who this is for", Billy
  happy, done (animated), with what he does in Studio: the Billy panel, the
  phone line, the trainers' and desk's day, and the nightly playlist. The
  line under the role titles is now one centred line that changes with the role.
- **Studio page: For owners.** A fourth role panel with two more demo videos:
  clocking in and out at the time clock with a picture and a PIN, and the pay
  period's hours reviewed and sent to QuickBooks payroll, overtime worked out
  under California's rules. Studio keeps the hours; QuickBooks payroll pays.
- **Release dates.** The Studio page says it was released on October 1, 2026,
  and the Coach page says Coach is coming in early 2027.
- **Home page and new hero photos.** Potrero Hill now comes first under "Pick
  your gym". New hero photos: Our Story, the storefront on Valencia Street;
  Personal training, a trainer and client on stability balls with the dogs
  resting beside them; Gift cards, the open gym floor at Potrero Hill.
- **Potrero Hill tiles.** "Open gym" over "$129 / month", and the middle tile now
  matches the Mission's: Personal training, "Work with our experienced trainers."
- **Membership: With a trainer.** The $49 a month rate is now for members who
  train with one of our trainers at least once a week.
- **Assisted stretching: book on the page.** "Book a session" goes to a booking
  section with Studio's own booking page: pick a stretch specialist and a time.
  The pop-up request form is gone.
  The booking frame is as tall as its page, with no empty space under a short
  list of specialists.
- **trnblt.com/wallpaper.** A page to download the Trainability logo on purple
  (2000 × 1125) as a wallpaper: wallpaper.jpg, .png and .webp. Not in the menu
  or in search.
- **Studio's frames fit the site.** The contact form, the personal training
  form and Assisted stretching's booking page are framed with fit=website, so
  they leave out Studio's logo and title (the page above already says it) and
  are drawn a size bigger. Studio's frames have no least height any more: each
  is as tall as its page says.
- **Cancel and pause fit too.** The contact page's cancel and pause pop-ups
  frame Studio with fit=website as well.
- **Oura in the privacy policy and terms.** Privacy: section 7, Health
  Tracker Data (Oura), for Trainability Coach's Oura ring connection. Terms:
  section 27, Connecting a Health Tracker. Both dated 28 December 2026.
- **Studio and Coach pages caught up with the apps.** Coach: no Open Coach
  button while it's coming in early 2027; each trainer has their own Coach
  account, linked once to Trainability; the opening line no longer mentions
  the day's schedule; current screenshots. Studio: cancelling and reminders
  follow each trainer's cancellation window; asking to move a session; the
  time clock's Clock in, Clock out or My schedule.
