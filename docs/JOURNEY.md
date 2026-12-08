# Des & Jett — build log

## Where it started
Jett made a budget spreadsheet (dashboard, two personal budgets, a Shared Expenses tab). Its first computed number was "Balance (Jett minus Desiree)" / "Who's Ahead". Des wanted an app, not a spreadsheet, and no scoreboard.

## Decisions
- **Us first, who-paid second.** Recorded on every item, shown per trip, never summed into a lifetime balance.
- **Awareness, not control.** No alarms or red bars; cost vs plan is said in words.
- **Two kinds of money.** Envelopes between visits (a number, never logged); trips itemized.
- **The unit is a moment.** Message + optional photos / polaroid / voice / song / cost.
- **Days are co-authored.** Every item carries its author's pal.
- **Hiding never deletes.** Calendar events can be hidden from the other person; they stay in Google.

## Design rounds
1. First sketches: serif, colour blobs, explainer text in UI. "Looks AI."
2. One sans, white ground, glass over colour. Still too much colour.
3. Auro reference: one pale sage tint, frosted layers, Geist everywhere. This is the look.
4. Palm pals (bunny = Des, puppy = Jett) as avatars, stickers, countdown. Trips expanded. Calendar with hidden events. Profile.
5. Speech/thought bubbles. One calendar. Photos grid. Export to Drive via share sheet. Between visits in Profile.
6. Trip snapshot as the main trip screen. Three-tier calendar marking.
7. From email: paste/forward a confirmation → review → into the trip. Flight-day card on Home.
8–9. Author pals on every day item; both pals on shared calendar rows.
10. Every 23rd (anniversary Jul 23): pals together and a blush Home each month, a heart under the date on the calendar, the day page headed with the month count, and Memories reorganised by month with "Month N ♥" above the month name and tappable future months.
Skies: morning (blue→peach), day, sunset (blush, orange low), night (violet dusk). Two-skies top bar with each person's date, time, weather; the other pal glows in their time of day.

## Final product
Installable web app (PWA), vanilla HTML/CSS/JS, Supabase for shared storage + magic-link auth, Netlify hosting. See README.md for the feature table and setup.

## Left out on purpose
Lifetime balance, per-person totals across trips, over-budget alerts, visible gift amounts, prominent light/dark switch.

## Phase two
Inbound email address, live flight status, Google Calendar live sync, direct Google Drive export, a sticker pack from plushie photos.

## V2 (after the first click-through)
Two evenings of feedback rounds on real screens produced V2:
- Home: fixed sides (Des/Vancouver left, Jett/Toronto right), your small pal on your side opens Profile, hint until the first bubble, the line under the pals opens Chat, spacing fixed, pals together on trips.
- Chat: every bubble ever, messenger style, all in the tint colour; said with a squared corner, thought italic with trailing circles.
- New memory: tall sheet, Trip / No trip with the trip list dropping down from the chip, categories from the trip's budget plus "+ Other", "Transport".
- Budget: Actual / Planned columns, who-paid pals right-aligned, category pages, add / rename / remove categories.
- Calendar: taller band with the heart directly under the 23rd, plans with a Who, Google Calendar live sync from the secret address with a "show my events" switch.
- Tints: six (sage, pink, butter, sky, silver, ink), all on the sage template (pale ground, white glow, one colour glow), day mode only, buttons and chat in the tint's dark colour, Profile always in daylight.
- How it works: six cards in Des's voice, the Trips card as a framed miniature.
- Memories: Month N counted in calendar months (Sep = 2), a Chat row per month.
- Setup: no Subscriptions envelope by default; the tutorial plays right after setup.

## V2.1 (second click-through)
- Pals actually touch on the 23rd on real phone widths (the meeting point is computed from the screen width, not a fixed number).
- Memories: the month number is the calendar-month difference from July, so October says 3.
- Between visits left the Profile (it lives on Home / Memories).
- Calendar: "+ Mine" is gone. One "+ Plan" sheet with Who (both / Des / Jett) and a "Hide from …" switch that works for any Who — a hidden couples plan is visible only to whoever wrote it, and shows a small "hidden" tag for them.
- Google Calendar: the page explains the relay when the browser blocks the fetch, with the two-minute Cloudflare steps inline.
- Trip emails: paste, upload (PDF read in the browser, photos OCR'd), or forward; forwarding steps live on the page instead of pointing at a guide. Round trips parse as legs; the review sheet shows every leg editable, a trip picker with "+ New trip from this", Who flies and Paid by. Days shows "Des lands 4:10 pm" on the first flight day and "Des flies home 9:00 am" on the last; the flight is one Budget line; the trip stretches to cover both legs.
- Paid by is editable on any cost (tap edit on the moment).
- Tests: the smoke walkthrough now adds a hidden couples plan and a two-leg round trip and checks both.

## V2.2 (third click-through — "is delete actually deleting?")
- Traced deletion end to end and wrote a test for the exact steps: add a real Flair round trip, tap Fun on a flight and Close, delete the outbound, reload. Records are gone and stay gone.
- The real bug behind "it moved to Fun": edit sheets worked on the saved record's own cost object, so a chip tapped and then Closed still stuck. Edit sheets now work on a true copy; Close discards. Delete shows a "Deleted" toast.
- Reader: "25 September 2026" no longer reads as the 20th; F8603-style flight numbers; the date nearest a flight line wins whether it's above (WestJet) or below (Flair).
- Flights say lands / flies home by destination — landing in the other person's city vs flying back to your own — not by which flight came first.
- Calendar: the whole month's plans, flights, events and the 23rd listed under the grid, grouped by day; the selected day is highlighted and carries "+ Plan".
- Category pages: "Add a booking from an email". A new trip from an email is named after the city (Vancouver), not the airport code.
- Home: "2 months!"

## V2.3
- Calendar list keeps rolling past the month (month dividers), "2 Months" everywhere.
- Home bubbles follow the pals and use the chat shapes; tapping a bubble opens the chat; a quiet "Chat ›" sits at the end of the line.
- Budget planning per category: Total / Per day (Per night for Stay) × Both / Each, with the maths shown ("$200/day together · 5 days").
- A cost can be paid by Both, split by % or $ (the other side fills itself in); who-paid bars and exports use the real shares.

## V2.4 (first QA on the real home screen app)
- Saves are local-first: the phone updates instantly and a background queue syncs to Supabase, retrying when offline. Nothing waits on the network any more.
- The app catches up whenever it comes back to the front (iPhone pauses home screen apps). Something deleted on the other phone stays deleted instead of being re-uploaded.
- Photos and voice notes made before signing in upload on sign-in. Blobs are stored as bytes (iPhone is unreliable storing Blob objects).
- Buttons ignore a second tap while working; re-adding the same email updates the flights instead of duplicating them.
- Google Calendar events are written in one batch, and only the ones that changed; the calendar list shows ~4 months with "Show more".
- iOS: no zoom when tapping text boxes, no double-tap zoom, no rubber-band page.
- Flights: first flight of a trip lands, last flies home (connecting legs handled); "Who flies" defaults to whoever doesn't live where the first flight lands; flight numbers come from the leg's own line (the PDF had given both legs F8 603). The uploaded confirmation file is kept on the booking.
- Voice: records in a format the iPhone supports, Save waits for the recording to finish, clear messages when the microphone is blocked.

## V2.5 (memories, photos, flights, occasions, birthdays)
- Memories hold any number of photos, voice notes, songs and cost lines; every item has a ✕. Cost lines have a label, category, who paid (or Both with a % / $ split) and each lands in its own Budget category. Old memories convert when edited; nothing is lost.
- Tap any photo for a full-screen viewer: swipe, caption, comments (their own records, so two people commenting never overwrite each other), save to phone, delete (the file is removed from storage too).
- Flights have their own sheet: "Shows as" title, route, number, date, times, who flies, cost / paid by, trip, the uploaded confirmation, link to the return flight.
- Occasions: a one-off budget for a date or range (birthday, anniversary, Christmas), optionally hidden from the other person — the occasion and every cost in it. Memories pick Trip / Occasion / None. Occasion costs don't count toward the monthly envelopes.
- Birthdays: in Profile, on the calendar every year, a birthday sheet (present, hidden birthday budget, wishlist, calendar reminder a week before / your own: wish, wishlist), a wrapped present that opens at midnight in their time zone and becomes a memory, a wish capsule sealed until next birthday, a wishlist where "I got this" is invisible to its owner, a birthday Home (party hat, present, confetti), and a week-before line on the giver's Home.
- Honest limit: "hidden" is enforced by the app, not the database — both accounts can technically read every record.

## V2.6 (notifications)
- Real phone notifications (Web Push) from a Supabase Edge Function. Instant: bubbles, new memories, comments, new plans, "opened your present". Reminders every 15 minutes: trips (a week and a day before), flights (an hour before landing, and landed), birthdays (a week before, the day of, and your own), the morning of the 23rd.
- Only ever about the other person; nothing hidden triggers anything; each reminder is sent once; old records syncing for the first time don't replay as a flood; every type has its own switch.
- Tests: the function's logic runs against a fake database, push service and clock (20 checks, including time zones — the 23rd arrives at 9am Toronto for Jett and 9am Vancouver for Des).

## V2.7 (joining)
- A new phone can join from the Setup screen ("Joining someone? Sign in instead") instead of accidentally setting up over the first person's profile.
- Sign-in by a 6-digit code typed into the app (the email link opens Safari, which is a separate app on iPhone).

## V2.8 (budget categories, trip emails)
- A cost can no longer vanish from the Budget: anything in a removed category shows under "Other". Removing a category no longer relabels its costs, and removed categories come back with one tap ("Removed: Flight ↺"). Flight costs always count as Flight.
- Deleting an item and removing a category are separate: every item on a category page has its own ✕ (a flight is deleted like "Delete flight"); "Remove the … category" sits apart at the bottom and, if the category has costs, asks whether to move them to another category or delete them.
- Trip emails list shows dates, trip, amount and when it was added; tap to open the trip; ✕ removes it from the list (what it added stays).

## V2.9 (chat, stickers, lists, songs, map, photo import, backup)
- Fixes: a visible "+ Plan" on the calendar (and a + in the calendar's top bar: a plan for us, or just mine); long Home bubbles stop at the middle, two lines, then "…"; the Home trip card says "This trip · day 5 of 7", "Upcoming trip · Toronto" or "Last trip".
- Chat page has a composer: type, Enter to send, 💭 for a thought, photos (camera or library; they stay, tap to see big / save to phone / delete your own), stickers. What you send also shows as your bubble on Home. A draft survives incoming messages.
- Stickers: the two pals plus your own, shared between you. Add from a cut-out (press and hold in Photos → Copy → Paste here) or any picture; kept as a small PNG so the cut-out stays transparent. Hold one in the tray to remove it (ones already on photos/in chat stay). Same tray on photos and in chat.
- Voice: "Record now" or "Choose an audio file" (a Voice Memo saved to Files, a clip); file name and length show.
- App icon badge: unread chat messages + new memories from the other person; a dot on "Chat ›" on Home. Notifications add to it when the app is closed.
- Things to do together: To cook / To do / Places to go / To watch + your own lists. Each item: who added it, notes, link, a city. Tick it → "Make it a memory?". A trip shows "On your list for Toronto".
- Our songs (every song from every memory, newest first, + Add a song), Our map (homes, trips, and places from imported photos; OpenStreetMap), On this day on Home (a month / months / a year ago today).
- Import photos (on a trip): pick a pile; each photo's own "taken at" time sorts it into days and into moments (a new one after a 90-minute gap or a move of 1.5 km). Names come from your plans at that time ("Dinner at Alo"), else time of day + the place if the photo has a location. Review: rename, keep/skip, split at the biggest gap, merge, leave single photos out; screenshots and photos outside the trip dates start skipped; photos with no time get a day picker. Nothing saves until "Make memories". The other phone gets one notification for the lot.
- Export everything: one zip — photos by date and trip, voice notes, chat photos, stickers, booking files, Memories/Plans/Chat/Lists as text, a budget per trip, and backup.json. The other person's surprises are left out. Restore takes the zip (or an old .json) and never rolls back anything newer.
- Tests: every earlier test still passes (the calendar ones with the clock set back to when they were written); new: 60+ checks across the features above, a two-phone sync run (chat photo, shared sticker, list tick), the notification function (25 checks).

## V2.10 (Des's notes on V2.9)
- Send a photo (or a sticker) from your pal on Home; the Home bubble shows a little thumbnail. It lands in Chat like any message.
- Trips has a Now tab while you're on a trip (Happening now · Day 5 of 10, Today / Days / Budget, Import photos) and opens there; Upcoming is only trips that haven't started.
- Import review: a round tick on each moment (✓ = becomes a memory; untick and it shrinks to "Skipped · tap to include"). Tap photos to select them → New moment / Move to… / Leave out. A ✂ between any two photos splits right there. "+ Add more photos" sorts new ones into the moments you already have (names and edits stay).
- Import from anywhere: the + on Home (New memory / Import photos), a day page, Memories, a trip. Moments go to whichever trip matches their date.
- What's new: after each big update, a few cards the first time each of you opens the app (skippable; Profile → What's new replays them). A brand-new phone gets How it works instead.

## V2.11 (bookings, trips from bookings, photo walls)
- Any booking, not just flights: movie tickets, concerts, restaurant reservations, trains, rentals. The reader looks for the labelled bits ("Movie:", "Date:", "Time:", "Total:", seats, reference) instead of guessing; "Total" beats the biggest number, the show date beats the email's sent date. A flight now needs a route between two airports or an airline word — your Landmark PDF had been read as a flight because of the tax number "RT0001".
- The review sheet has type chips (Flight · Stay · Event · Food · Transport · Other) to fix a wrong guess. Events, reservations and transport become a plan on the calendar at their time, with the cost (Fun / Food / Transport) and the ticket attached; the plan sheet shows both.
- "From a booking" on the calendar's +, Home's +, and Trips' + (which now asks Plan a trip / From a booking). From a booking on Trips makes the trip itself: the city where the first flight lands, first to last flight dates, who flies, flights and cost included.
- Import: no more ✂ — select photos → New moment does it (and keeps moments in time order).
- Day pages with more than 4 photos show 3 (featured first) + "See all N photos": a grid like Photos (grouped by moment) or a scroll with captions you can edit; tapping opens the full viewer. Each moment shows a small row of thumbnails (+N). ☆ Feature in the viewer keeps a photo on the wall.
- Tap your pal: Say · Think · Photo (pick a few, caption, send).
- What's new now remembers which cards you've seen: someone who saw October's first set only gets the 4 new ones.
- YouTube videos: ▶ Video next to Song — paste a link (youtu.be, watch?v=, shorts, a timestamp) and it plays inside the memory.

## V2.12 (photos that arrive, look sharp, and don't sprawl; our days; your side)
- Chat photos not showing for the other person: the message used to sync before its photo. Now a record that points at a photo waits until the photo is uploaded (chat photos first in line), and a phone that still can't find a photo keeps retrying (2s, 6s, 15s, 40s, 90s) instead of giving up.
- Sharper, upright photos: decoded through the browser's image (honours the camera's rotation), shrunk in halves with high-quality smoothing, kept at 2048px / 90%. Every new photo also gets a 480px preview used by grids, strips, chat and Home — "See all" loads fast, only what's on screen, four at a time. Older photos get a preview made once and kept on the phone.
- ⇋ Flip on any photo (mirrored selfies); comments follow the flipped photo. Save works on each other's photos (the photo is fetched when it opens, so the tap shares straight away) and files are named des-jett-date.jpg.
- Busy days (5+ photos): a mosaic — one big (featured first), two beside it, "+N" — then See all. Days with up to 4 keep the polaroids.
- Trip page opens on "Our days": each date with its memories (photo strip, time, place, cost, ✎ notes), flights and plans; today in pink; empty days one line with + add; newest first or ⇅ day 1 first. The Days page shows every day the same way. Budget · Photos · Days · Import sit above.
- Your side: each of you writes what you remember about a memory (separate records, so you never overwrite each other). In the memory sheet, and under the memory on the day page ("+ your side of this").

## V2.13 (my money, cycle)
- My money (Profile → My money, or Home + → Log my spending): a personal budget for everything, shown only to whoever made it. Categories with monthly limits (bars turn amber near the limit, pink over), "every month" bills that add themselves on their day, spending with receipts (photo or PDF), optional income ("left after spending"), savings goals with "+ Add money" (optionally tied to a trip), month and year views, export to Excel. Your share of every shared cost in the app — including secret presents and occasions — flows in under "Together (from the app)" (can be turned off).
- Cycle (Home pill + Profile → Cycle): period days and daily logs (flow, symptoms, mood, notes). Phases by the science — menstrual, follicular, ovulation, luteal (and late luteal) — with what the hormones are doing, what you might notice and what helps; after a couple of logged cycles, your own pattern per phase. Predictions from your last six cycles: next period as a range (wider when cycles vary), ovulation 14 days before, fertile window; "late" handled honestly. Day (ring), Month and Year views; history from the old app pre-filled with one tap. Jett sees the day and phase on Home and can open the tracker, read-only.

## V2.14 (back where you were, Photos-style viewer, videos, search, Spotify)
- Back goes back: every page remembers how far you'd scrolled, so the back button, the phone's back and the new swipe from the left edge land you where you were (back from a day returns to the trip, not the Days page). The edge swipe follows your finger and lets go smoothly.
- Photo viewer like iPhone Photos: photos sit side by side and swipe smoothly (only the ones nearby load); pinch or double-tap to zoom, drag while zoomed, one tap hides everything but the photo, swipe down to close. Same in chat.
- Videos in memories and chat, up to 50 MB each (a still frame is made for grids; ▶ badge on walls). Profile → Storage shows how much of the free 1 GB you've used.
- Search (Profile, or ⌕ on Memories): memories, your sides, songs, captions, places, trips, lists and chat — tap a chat result to jump to that message.
- Import checks for duplicates: a photo already in the app (same time taken and size, or the same picture by its fingerprint) is set aside under "Already in the app".
- Our songs → Spotify: connect once, "Make playlist" creates a private, shared "Our songs ♡"; "Update" adds only songs not already in it.
- What's new cards now size themselves to each phone.
- Update notifications: app/version.json says whether a release is a "build" (notify: true, with the message) or a quiet fix (notify: false). Netlify tells the notify function when a deploy finishes; it sends once per version.
- (V2.14c) Videos everywhere photos go: every picker (Photo/video, Polaroid, Home's photo share, chat, Import) shows videos. Import sorts videos with the photos: it reads when and where each video was taken from the video itself (iPhone's creation date and location; other phones' movie header), shows ▶ and length in the review, sets aside videos already in the app, and leaves out any over 50 MB.

## V2.15 (long videos: choose the part)
- A video over 50 MB (the free plan's limit per file) opens "Choose the part", like Instagram: a filmstrip with yellow ends to drag (or drag the whole part), play just that part, and a meter showing how many MB it will be. Works in memories, chat, Home, and Import (long videos wait in the review with ✂ Trim; saving asks before leaving them out).
- Full quality: the part is cut straight out of the MP4/MOV with no re-encoding (instant; frame-for-frame the original, date and place kept). The movie's sample tables are rebuilt for just that part and the bytes copied; it starts on the nearest keyframe (≤1s earlier). About 45 seconds of 1080p, ~12 of 4K.
- Smaller · 720p: plays the part once into a 720p recording (takes as long as the part; keep the app open), up to 5 minutes.
- Includes V2.14b (Spotify's new playlist endpoints) and V2.14c (videos from every picker, videos in Import with their own date and place).

## V2.16 (reminders)
- Reminders (+ on Home → Set a reminder, or Profile → Reminders): a message for the other person, yourself, or both; a time in that person's own time zone; once, every day, weekdays, or picked days. Pause, edit or delete any time; each of you sees the ones set for you.
- ✓ check-in: tapping the notification opens the reminder with "✓ Done"; the ✓ (its own small record) shows for both of you on Home under "Reminders today", with the time.
- Nudge: if there's no ✓ 45 minutes later, one more gentle notification ("Still time ♡").
- Skip days we're together: weekday reminders don't go on trip days.
- The notify function now runs every minute so reminders land on time (trips, flights, birthdays and the 23rd still check every 5 minutes). A reminder set after today's time starts tomorrow; changing the time lets it go again today.

- (V2.16.1) Updates arrive by themselves: iPhone keeps a Home Screen app running, so after a deploy (and when tapping the update notification) the old version kept showing. Now the app checks app/version.json whenever it opens or comes back and reloads into the new version — or, if you're mid-way through something (a sheet, typing, an import), shows "New version ready — tap to update". APP_BUILD in app.js must match version.json.

## V2.17 (drop them in)
- On the laptop, drag photos and videos from Finder or Photos onto the app. Where you drop decides: an open memory → added to it (long videos still get "Choose the part"); Chat → sent; a day → one memory on that day, or sorted into days (asks when there are several); a trip (or its Budget/Photos/Days) → Import for that trip; the Import review → added to it; anywhere else → Import, sorted into whichever trips and days they fit. A card shows where they'll go while you drag; other files are skipped with a note.
- ⌘V pastes a copied photo or screenshot the same way; pasting text works as before.

## V2.17.1 (videos that load fast; seeing reminder ✓s)
- Videos stream: opening one plays from a link straight away (it used to download the whole file — twice — and copy it onto the phone first, and also download the videos on either side). Only the video you're on loads; the ones beside it show their still.
- Uploading: big videos go on their own in 6 MB pieces (Supabase resumable uploads) that pick up where they left off if the app closes or the connection drops, with a small "Uploading video · 45%" pill. They no longer hold up messages, memories or photos queued behind them — the memory arrives with its still, and the other phone shows "On its way" on the video until it's there. If resumable uploads aren't available it falls back to the ordinary upload.
- Save works for videos: "Getting the video ready… 45%", then tap Save again → Save Video. (It used to name videos .m4a, an audio type, so iPhone never offered Save Video.)
- Reminder ✓s: when Jett ticks a reminder you set, you get a notification ("Jett ✓ Eat lunch 🍱 · Done at 12:41pm Jett's time (9:41am yours)"); for "both of you" reminders the other one is told. Profile → Notifications → Reminder ✓s turns it off. The Reminders page shows the last 7 days for each reminder with the time it was ticked.

## V2.18 (surprise gifts — quiet release, no What's new card, so it stays a surprise)
- Wrap a surprise: a secret gift only its sender can see. Lines to tap through, a big reveal (huge letters + a poster), a closing line with a photo, and a ticket at the end (date, place, countdown, "Add to our calendar", an optional link button such as a playlist). Preview it any time.
- Send it now, or set a date and time; until then the other person sees nothing and gets no notification. When it goes out they get "Des has sent you a gift!" (within a minute) and a present on Home. The sender is told when it's opened.
- Opening it: "What's this?" → three taps on the present → confetti in the app's colours + the first line → the second line → the reveal → the closing line + photo → the ticket.
- Music (optional): a song clip starts on the third tap; the two lines after it run on the song's clock so the reveal lands on the drop (a number of seconds you set). It plays to its end, and stops when the gift is closed.
- The way in before you've ever wrapped one: Search → type "gift" (so it isn't sitting in a menu for the other person to find). After the first gift, Gifts appears in Profile and "Wrap a surprise" under +.
- (V2.18.1) Gift music on iPhone: the song was silent on a real iPhone. It's now decoded up front and played through Web Audio (starts exactly on the third tap, and its clock times the reveal), with a silent <audio> loop beside it so the ring/silent switch doesn't mute it, and a plain <audio> of the song as the fallback. Every tap re-wakes the sound system. In the preview, the first screen says whether the song is ready on that device.
