# Changelog

## 1.11.8 (2026-12-19)

- Fixed: a price summary email could report a change of $0. A fare that moved and was back where it started by
  the time the summary went out (say $500 → $520 → $500) was still listed, as "$500 → $500  -$0", and a move of a
  few cents was listed as a change between two identical whole-dollar prices. Changes are now judged in whole
  dollars, the way the emails show them; trips with no net change are left out of the summary, and when nothing
  is left no email or notification is sent at all.

## 1.11.7 (2026-12-15)

- When a page load can't reach the server (typically a phone waking a background tab before its network is back),
  reads are retried twice, 1 s and 2 s apart, before showing "Can't reach FlightFare" or emailing the admin.
  Saves and other changes are not retried, so nothing is ever submitted twice.

## 1.11.6 (2026-12-12)

- Trip cards: a status that wraps onto two lines on phones ("No flights with reasonable layovers") is now centred
  and evenly rounded, and no longer squeezes the trip name. When the latest check found a problem, the price shown
  is labelled "Last price found <date>" so an old price isn't mistaken for a current one.

## 1.11.5 (2026-12-12)

- Admin tab: your own priority dials (with "Back to 6 / 5 / 5"), and a "Reset priorities" action on every user
  (`POST /admin/users/{id}/prefs/reset`), which puts them back to 6 / 5 / 5 and shows them the dials popup again on
  their next visit. Resetting yourself opens it straight away.

## 1.11.4 (2026-12-12)

- The amp looks used: grain and fine scratches in the faceplate, rubbed-pale patches and worn corners, flaking
  screen print (SVG turbulence filters and masks), tarnished and grimy chrome caps with scratches, grips worn
  shiny on top, a pitted chrome strip, rusty screws at odd angles, and faded, stained grille cloth. All drawn in
  CSS and inline SVG; no image files.

## 1.11.3 (2026-12-12)

- The priorities panel now looks like an amp: a dark brown faceplate with a chrome strip and screws, a lit pilot
  light, black ridged knobs with chrome caps, cream screen-printed numbers and labels, and woven grille cloth
  along the bottom. It's styled as an object, so it looks the same in light and dark mode.

## 1.11.2 (2026-12-12)

- Fixed: saving the dials failed with "Can't reach FlightFare". The save is a PUT, which the API's CORS settings
  didn't allow, so the browser blocked it before it left (server-side tests don't go through CORS).
- The dials pop up once per account (new or existing; `GET /me/prefs` reports `saved`) and afterwards live under
  Your account. Closing the popup keeps the defaults and counts as seen. They're no longer on My trips.
- Admins get an email when something breaks: any unhandled API error (with the traceback), and any request the
  website couldn't complete, either unreachable or a 5xx (`POST /client-error`; not sent when the device is
  offline). One email per kind of error every 15 minutes. Feedback emails now share the same sender.

## 1.11.1 (2026-12-12)

- The options saved with each check are now the *contenders*: every option that no other beats or ties on price,
  stops and time alike (at most 25). Whatever the dials, the winner is always among them. The first any-airline dry
  run kept the 15 cheapest instead, and 13 near-identical Southwest pairings crowded out Delta and United.

## 1.11.0 (2026-12-12)

- **Your priorities:** three amp-style dials on My trips, for price, stops and trip length, each 1 to 11 (default
  6 / 5 / 5), saved per user (`users.prefs`, `GET/PUT /me/prefs`). They replace the Cheapest/Fastest choice on
  every trip. Scoring, in plain units: 10% over the cheapest option, one extra stop, or two extra hours each count
  one point, times the dial; lowest total wins. The layover rules still decide which options are eligible at all.
- Each check now saves every reasonable round trip it found (`price_history.options`, up to 15 plus the winner),
  and the API re-picks each history row with the viewing user's dials, so turning a dial re-ranks trips instantly
  with no new search. Two users sharing a route can see different flights. Alerts and summary emails still use
  the default 6 / 5 / 5 pick.
- **Any airline:** a new first (and default) choice when adding a trip. The tracker searches Delta, United,
  American and Southwest in their class just above basic (in random order), pools the options and the dials pick
  the winner; the card shows the winning airline's logo and names it on the Fare line. Delta returns aren't read
  yet, so a Delta option assumes the flight home mirrors the outbound (same stops, same time).

## 1.10.2 (2026-12-12)

- American: going back from the flight-home list to try a second outbound timed out (aa.com changes pages without a
  full load), which failed both American trips in the morning check. It now waits only for the outbound list to
  reappear, and if it can't get back it keeps the round trips already priced instead of failing the search.
- American nonstop flights now get their return too: the row lookup also recognises a row that prints only its
  flight number ("AA 5615"), and never climbs into a box holding another row's buttons.
- Confirmed in a live dry run: American's return-list prices are round-trip totals (the cheapest equals the
  outbound list's quote).

## 1.10.1 (2026-12-11)

- When a trip's fare class is sold out, the tracker steps up one class at a time (e.g. Main Classic -> Main Extra ->
  Comfort+ -> First) instead of reporting "That cabin isn't available", and names the fare it priced, e.g.
  "Comfort Classic (Main Classic unavailable)". It reuses the fare data already downloaded, so no extra searches.
  New trips already default to the class just above basic on every airline.
- Trip cards show the fare actually priced on a "Fare" line above Out / Back.

## 1.10.0 (2026-12-11)

- The posted price is now the cheapest *reasonable round trip*, not the outbound list's "from" price (which assumes
  the cheapest way home, however bad). Rules, judged on both legs:
  1. at most 1 stop each way and every layover 3 hours or less;
  2. failing that, at most 1 stop each way and layovers under 4 hours (domestic) or 6 hours (international);
  3. failing that, international trips only: 2 stops each way, layovers under 6 hours.
  The best level on offer wins, then the cheapest total (or the shortest, for "Fastest" trips). Nothing past level 3
  is ever quoted: the trip shows "No flights with reasonable layovers" instead. A trip is international when either
  airport is outside the US and its territories (tracker/airport_countries.json, from the API's airport list).
- Southwest weighs every outbound/return pairing (each half is priced on its own). United and American price the
  most promising outbounds (up to 3 / 2) with each of their returns, whose list prices are round-trip totals.
  United only answers for the first outbound picked in a session, so it stops at the first empty answer. Delta
  still judges only the outbound until its return step is built. A pinned outbound is never second-guessed; only
  its return is held to the rules.

## 1.9.2 (2026-12-11)

- Checks start at a random time in a 7-10 AM and a 4-7 PM window (a Task Scheduler random delay) instead of on the
  dot, search the trips in a shuffled order, and wait a varied 12-32 seconds between searches, so the airlines
  don't see the same pattern twice a day. The watchdog now waits for the end of each window before calling a check
  missed.
- A failed dashboard upload no longer stops the run: an expired GitHub token left Git waiting on a sign-in window
  nobody could see, and killing it crashed the check before the summary emails. Git is now told never to prompt.
- The watchdog's emails say what to do: when the PC is offline it most likely restarted for Windows Update and is
  sitting at the sign-in screen.

## 1.9.1 (2026-12-08)

- The flight home for United and American. After pricing the outbound, the tracker picks that fare the way the
  airline's site does and records the cheapest return in the same fare (whose price is the round-trip total we
  already track), so trip cards show a "Back" line with its stops, layovers and times. United's return list comes
  from the same fare-stream call united.com makes (cart id + the chosen fare's product id + flight hash); American's
  from clicking through to its second results page, finding our flight's row by the flight numbers printed in it
  (the page's row order doesn't match its embedded data) and accepting Basic Economy's restrictions when needed.
  If the return can't be read, the price is still saved and only the "Back" line is left out.
- Delta's return is still to come.

## 1.9.0 (2026-12-08)

- Stops and layovers. Each trip card, the trip page and the price history now show the flight being tracked as
  "1 stop · IAH 3h 53m · 6:00 AM → 3:42 PM" (or "Nonstop · …"). The tracker records each connection's airport
  and minutes for Delta, American, United and Southwest in a new `layovers` column. Southwest trips also show the
  return flight it priced ("Back"), since Southwest lists both directions on its first page. The return for
  Delta, American and United comes in a follow-up: those sites only show return flights after you pick an
  outbound one. Older checks show stops and times without layovers.

## 1.8.10 (2026-12-08)

- Fix: every United search after the first one in a browser session came back empty and was recorded as "no
  flights", so a United trip added or edited while the worker was running usually failed its first check (a new
  GRR-CZM 5-13 Feb trip did). United keeps its search state in the browser's shared storage, so the separate tab
  each search already got wasn't enough. Each United search now runs in its own fresh browser context. Tested with
  three United searches in a row: $780, $780, $605.
- Note: on united.com the "United Economy" column's "From" price is the Basic Economy fare. A United Economy trip
  tracks the regular Economy fare, which is higher ($811 vs $681 on UA6013/UA1919 for 5 Feb).

## 1.8.9 (2026-12-07)

- Fix: United Economy trips never got a price. United's fare stream nests the standard Economy fare inside each
  Basic Economy product (and the unrestricted fares inside their parents), and the tracker only read the top-level
  products, so it reported "United Economy isn't available". It now reads the nested products too. On GRR-CZM
  29 Jan-6 Feb the cheapest United Economy fare is $735, against $605 for Basic Economy.

## 1.8.8 (2026-12-07)

- Fix: trip messages always said "Delta" — "No Delta flights found", "Delta doesn't fly there", "Checking Delta for
  the current fare…" and "Getting the first price from Delta…" — even on American, United and Southwest trips.
  They now name the trip's own airline. The empty-trips and how-it-works copy no longer say Delta either.
- Fix: when United answered a burst of searches with its "can't process this request / restart your search" page,
  the tracker recorded the route as having no flights. That page is United pushing back, not an empty route, so it
  now counts as a temporary error and is retried, with no red warning on the trip.
- Ops (no code): the PC's 8 AM / 6 PM task triggers were stored with a fixed -05:00/-04:00 offset, so after daylight
  saving ended on 1 November the checks ran at 7 AM / 5 PM and the watchdog emailed "didn't save any prices" for
  every one. The triggers are now plain local times, so they follow daylight saving.

## 1.8.7 (2026-10-18)

- Research and Analysis are now one tab, called Research. The route cards come first, with the analysis charts and
  the price-movement summary underneath, and the separate Analysis button is gone. Anyone whose browser remembered
  the old Analysis tab lands on Research instead. One fewer button also gives the trip tabs more room on a phone.

## 1.8.6 (2026-10-18)

- Fix: the oil price recorded against each research observation was about a week stale. FRED publishes its daily
  WTI series in arrears, and the tracker took "the most recent published figure" and filed it under today — so
  four weeks of data carried just five distinct values, and a real 11% one-day drop on 25 September was recorded
  as no change at all. The series is now stored under each close's own trading date, observations take the price
  for their own day (carrying forward from Friday across weekends), and a later run fills in days FRED had not
  yet published. Existing data was backfilled: 349 observations now span 16 distinct oil prices from $85.23 to
  $101.91, matching FRED exactly.

## 1.8.5 (2026-10-17)

- "Price by day of the week" now labels all seven days. Chart.js was skipping every other one when space was
  tight, so Tuesday, Thursday and Saturday had no label at all — including Saturday, which is the most expensive
  day in the data so far.
- "Price by time before departure" uses short bucket names (0–7d, 1–2wk, 2–4mo…) so more of them fit; the tooltip
  still spells each one out in full.

## 1.8.4 (2026-10-17)

- The Research price chart is now hidden on phones, where it was too cramped to read, and replaced by a line
  pointing to the full table of observations underneath. On a computer it is much larger: 560px tall at full
  width (420px on smaller laptops), up from 300px. The price-history chart on a trip is unchanged.

## 1.8.3 (2026-10-17)

- The whiskers on the Analysis charts are now the 95% confidence interval of each average instead of ±1 standard
  deviation. The old bars showed how far fares swing (about ±12%), which barely moves however much data arrives;
  these narrow as checks accumulate, which is what you want from an error bar. With today's data Saturday
  (+2.6% ±2.4) and Tuesday (−2.3% ±1.8) now separate clearly, where ±12% whiskers buried the difference. The
  spread of the fares themselves is still in the tooltip, and the chart zooms in now that the bars are smaller.

## 1.8.2 (2026-10-17)

- Fix: the Research chart plotted every observation on top of itself in a single vertical line, with no labels on
  the "days before departure" axis. The axis was a category scale, which cannot place numeric points. Prices now
  spread across the axis as intended, and each departure date's line runs in order.

## 1.8.1 (2026-10-17)

- Fix: on a phone the trip tabs were squeezed out of the toolbar by the Analysis, Research, Admin and Add trip
  buttons, leaving only the trip you last opened reachable and no way to tap "My trips". The tabs now get their
  own row on narrow screens, and the selected trip scrolls into view. Admins and researchers saw this worst,
  because they have the most buttons competing for the row.

## 1.8.0 (2026-09-23)

- Groundwork for the iPhone app: the API now accepts a sign-in straight from the app, remembers which phones belong
  to you so we can notify them, and lets you delete your own account and everything attached to it.
- Price alerts and the daily summary now also arrive as a notification on your phone, once the app is installed.
  Nothing changes if you don't have it: email is unaffected.
- Sign in with Apple. The button appears wherever Google's does; Apple verifies you and sends the result to our API,
  which matches it to an existing account by email or creates one. No password and no secret to rotate.
- Note for anyone choosing "Hide My Email": Apple gives us a relay address, which becomes its own account. Choose
  "Share My Email" to land on an existing account.

## 1.7.1 (2026-09-21)

- Fix: on a phone the buttons at the bottom of the Add trip and Study a route dialogs could sit off screen and
  couldn't be scrolled to. Tall dialogs now scroll, and the buttons stay pinned in view.

## 1.7.0 (2026-09-21)

- Research tab for researchers and admins: pick a route and we price that same trip every week out to six months,
  every day, recording the price, how far ahead it was booked, the day of the week, and the price of oil (WTI, from
  the St. Louis Fed). Delta, American and United; three routes per person, unlimited for admins.
- The day's searches are spread over about 19 hours with random gaps, and only run when nobody is waiting on an
  instant check, so research never delays a real trip.
- Chrome fixes from the Linux work: it is pinned to X11 (on a Wayland desktop it would silently refuse to open its
  debugging port) and stale profile locks are cleared before each run.

## 1.6.0 (2026-09-20)

- Admin: click a user's email to unfold the flights they're tracking underneath — airline, route, dates, cabin,
  latest and lowest price, checks and status. The arrow beside it still opens the full account page.

## 1.5.0 (2026-09-20)

- Southwest Airlines, alongside Delta, American and United. Its cabins are Basic, Choice, Choice Preferred and
  Choice Extra. Southwest prices each direction separately, so a tracked round trip is the chosen outbound plus
  the cheapest return.
- Real airline logos on the trip form, trip heading, My trips cards and Archived.

## 1.4.0 (2026-09-20)

- Admin can disable or remove an account. Disabling blocks every way in (emailed link, password, Google), signs them
  out everywhere and stops their trips being priced or emailed, while keeping everything so it can be undone.
  Removing deletes the account and its trips after you type the email to confirm; price history stays, because it
  belongs to the route and other people may be tracking it. Neither can be done to your own account.
- Groundwork for Sign in with Apple (inactive until the Services ID is configured).

## 1.3.0 (2026-09-19)

- One price summary email a day instead of one per change: every trip that moved is listed with where it started and
  where it ended up. Target alerts stay immediate and now fire only when a price crosses below the target, rather
  than on every check while it sits below.

## 1.2.0 (2026-09-15)

- American Airlines and United Airlines fares alongside Delta. Pick the airline on a trip and the cabin list becomes
  that airline's own cabins: Delta (Main Basic/Classic/Extra, Comfort+, First), American (Basic Economy, Main Cabin,
  Main Cabin Extra, Business), United (Basic Economy, United Economy, Economy Plus, Business). A trip is now
  route + dates + airline + cabin; existing trips stay Delta with their history intact.
- Prices still come straight from each airline's own site: American's results page carries its fare table, United's
  results page is linked to directly and streams its fares. Each search gets its own tab and they are paced apart.
- Airline badges (our own initials mark in each airline's colours) on the trip heading, My trips cards and Archived.

## 1.1.2 (2026-09-15)

- Fix: Delete on a My trips card did nothing. The card's "don't open the trip" click handler ran first and
  cancelled the delete. Delete from a trip tab and from Archived were unaffected. Covered by the live test now.

## 1.1.1 (2026-09-15)

- Smoother price charts: when two checks are under 6 hours apart, the chart plots only the later one, so the line
  doesn't kink sharply. The lowest and highest prices always stay on the chart; the history table lists every check.
- Test copy (flightfare.io/dev/) is private: its API only accepts the emails in `PRIVATE_TO` and answers
  everyone else with "This test site is private."; signed-out visitors see sign-in only; search engines are
  told to skip /dev/ (robots.txt plus a noindex tag). The live site doesn't set `PRIVATE_TO`, so it's unaffected.

## 1.1.0 (2026-09-15)

- My trips: an overview of all active trips (latest price, change, lowest seen, status) with Edit, Archive and
  Delete on each card; opens by default when you have more than one trip.
- Roles: basic (own trips), researcher (plus Analysis), admin (everything); admins set roles in the Admin tab.
- Analysis tab for researchers and admins: price by day of week, time of day, and time before departure, each vs.
  the route's own average, as dots with ±1σ whiskers (hover shows ±1 standard error too); how often and how much
  prices move; per-route ranges. Real checks only (gap fill-ins excluded); all-routes view shows routes, not trip names.
- Watchdog on the AWS server (`deploy/watchdog.py`, every 5 minutes): emails when the Windows price checker
  goes offline for 10+ minutes, when it's back, and when an 8 AM / 6 PM check saves no prices.

## 1.0.1 (2026-09-15)

- Fix: the word "null" appeared under the header for anyone without archived trips.

## 1.0.0 (2026-09-15)

First versioned release.

- Accounts: sign up by email link then choose a password; sign in with email and password; forgot password;
  Continue with Google; emailed sign-in links as a backup.
- Welcome step asks for a home airport, which pre-fills "From" when adding trips; changeable in account settings.
- Trips: searchable airport list (4,000+ airports, including region and alternate names), two-month date range
  picker with drag selection, cheapest or fastest flights, or specific flight numbers.
- First price appears within a minute or two of adding a trip; then checked every morning and evening.
- Validation: unknown airports and malformed flight numbers are rejected; flights Delta doesn't offer are flagged.
- Editing: renames save directly; changing dates, airports, flights or cabin offers "replace" or "keep both".
- Archive (stops checking, keeps history), restore, delete; trips archive themselves after departure.
- Email alerts on price changes and below-target prices, from alerts@flightfare.io.
- Admin tab: usage stats, page views, recent activity, feedback, user details, grant or remove admin.
- Feedback button on every page.
- Test copy at flightfare.io/dev/ with its own API and database.
