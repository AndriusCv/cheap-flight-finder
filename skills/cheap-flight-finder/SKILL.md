---
name: "cheap-flight-finder"
description: "Find the cheapest real flight options: searches every carrier's own website and deals pages alongside flight search engines, hunts verified promo codes and discounts, and ranks options by true total cost. Use for any request to find, compare or price flights."
---

# Cheap Flight Finder

Goal: hand the user a short, ranked list of the cheapest flight options that are **real, bookable, and priced at true total cost**, with every discount you could legitimately find already applied or clearly flagged.

What separates a good result from a bad one is honesty more than cleverness. A $40 "saving" from a fake coupon code, a fare that disappears at checkout, or a basic-economy fare that costs more than the next option once a bag is added all make the user worse off. So every number you report should be one you actually saw. Mark anything you couldn't verify as unverified.

## 1. Get the trip details (ask only what's missing)

Before searching, you need:
- **Origin and destination.** Ask whether they'd take nearby or alternate airports, including ones across a border. A Vancouver traveller, for example, can often save by leaving from Bellingham (BLI) or Seattle (SEA).
- **Dates and flexibility.** Fixed dates, ± a few days, or "any time in March"?
- **Trip type:** one-way, round trip, or multi-city / open-jaw.
- **Travellers:** how many, plus any children, youth, students or seniors (some airlines have age-based fares).
- **Bags:** carry-on only, or checked bags? This often changes which option is cheapest.
- **Cabin** and any deal-breakers: overnight layovers, self-transfers, red-eyes, maximum trip length, specific airlines.
- **Discount eligibility**, asked once as a single checklist: student, military/veteran, membership clubs (Costco, CAA/AAA), airline loyalty status or points, travel credit cards (companion vouchers, points portals, statement credits), corporate or university travel rates.
- **Home country and currency.**

If the user just says "find me cheap flights to Lisbon in spring", ask the essentials in one short message and fill the rest with sensible defaults (economy, 1 adult, carry-on only). State those defaults in the results.

## 2. Search on two tracks: search engines and carrier websites

No single source finds the lowest fare every time. Search engines are good at finding the cheapest dates and the small agencies. But airlines keep some prices and deals only on their own websites: seat sales, member-only fares, promo-code fares, and sometimes carriers that don't list on search engines at all. So run both tracks and compare them flight by flight.

**Google Flights is a discovery tool, not a source of truth.** Use it to find which flights and dates exist, never as the final price. Its list prices are often stale: a price can change between the list and the booking page, or be gone when you open the airline's site. Rules:
- Never put a Google Flights list price in the results as an option's price. For every option you report, open Google's booking page for that exact itinerary ("Booking options") **and** search the airline's own site, and report what those show.
- If the booking page says the price has changed, use the new price and say so.
- Read the fare type on the booking page (Basic vs standard, carry-on included or not). Don't infer it from icons in the list.

Use a browser tool if one is available, because flight sites are JavaScript-heavy and plain page fetches usually return nothing useful. Do all searching yourself. Don't just give the user a list of sites to check.

### Track A: flight search engines

1. **Google Flights: map out the route and the cheapest dates.** Use the date grid and price graph to find the cheapest days. Note the "low / typical / high" price label, and check the Explore map if the destination is flexible. Treat every price here as a lead to verify, not a result.
2. **Skyscanner, Momondo and Kayak: check all three, not one.** These find budget carriers and smaller online travel agencies (OTAs) that Google can miss. Skyscanner's "Everywhere" and whole-month views are good when dates or destinations are flexible. Kayak's "Hacker Fares" combine two one-way tickets. Apply the user's limits in each engine's filters (for example Kayak's `fs=legdur=-720` for a 12-hour cap). If one is blocked even after the CAPTCHA and access steps in "Blocked sites" below, add Expedia as a replacement so at least two search engines besides Google were checked.
3. **Self-transfer and "virtual interlining" (e.g. Kiwi.com): only if the user is fine with the risk.** Here you book separate tickets and connect between them yourself. If the first flight is late and you miss the second, nobody has to rebook you. Flag this every time.

### Track B: every carrier's own website

1. **List every carrier that flies the route.** Start with the airlines that show up in Track A. Then add any that don't: check the airport's destination list (on the airport's own site or its Wikipedia page) or a route map site such as FlightConnections. Include low-cost and regional carriers, and partner airlines that can sell connecting itineraries.
2. **Check each carrier's deals first.** Before searching, look at the carrier's deals, offers or seat-sale page. Look for:
   - current sales and their travel and booking windows
   - member-only or loyalty-program fares
   - promo codes posted on the carrier's own site
   - bundles (fare + bag) and companion offers
   - any "lowest fare" or flexible-date calendar
3. **Search each carrier's site directly** for the user's route and dates. This is mandatory for every carrier on the list, not only the one that looks cheapest. Where the carrier has a low-fare calendar, use it to scan nearby dates. Apply any sale or code you found and note the price before and after, stopping before payment.
   - **If a deep link or search URL fails** (404, "session expired", an error page), don't give up on that carrier. Go to the airline's homepage, fill in its booking form by hand (route, dates, passengers) and search from there. Use the results page's "Modify search" panel for later searches.
   - **If the browser needs approval for a site**, request it with scope "site" (not "once") for every carrier and search engine you will use repeatedly. That way one approval covers the deals page, the search and every code test.
   - **Apply the user's rules on the airline's own results** (departure window, maximum trip length, stops, bags). Record the cheapest flight that meets them, with its fare type.
4. **Compare against Track A, flight by flight.** For each flight, record the airline-direct price next to the cheapest search-engine or OTA price, and note what each includes. Airline-direct is often the same or slightly higher. But it wins outright when a sale, code or member fare applies, and changes and cancellations are usually easier when you book direct.

**Check every carrier that flies the route. Don't drop one because a search engine already shows it as expensive.** Its own site may have a sale, member fare or code that the search engine doesn't show. A carrier counts as skipped only after the homepage-form fallback, a site-access request and the CAPTCHA hand-off below have all failed. Name every carrier you skipped and say exactly why (CAPTCHA not solved, site access declined, site error with the message).

### Blocked sites and CAPTCHAs

Never solve a CAPTCHA or bot check yourself. Never use a CAPTCHA-solving service, never script around the check, and never use any other trick to get past it. The user can solve it, because a person passing a human check is exactly what it's for. When a site shows a CAPTCHA, "are you a robot?" page or other bot check:
1. **Hand it to the user if they're around.** Leave the page open in the browser and say which site it is, for example "Skyscanner is asking for a human check". Ask them to solve it in the browser and reply "done".
   - With the built-in browser, first check whether the browser pane is showing (`tabs_context`). If it's hidden, tell them how to bring it back: Cmd+Shift+B on Mac or Ctrl+Shift+B on Windows, in the Claude desktop app on the computer the browser runs on.
   - With Claude in Chrome, tell them which tab it's in.
   - If several sites are blocked, ask about them together in one message so the user isn't interrupted again and again.
   - Keep working on other sites while you wait. When they say it's done, reload or continue that site and carry on.
2. **If the user isn't there** (a scheduled or unattended run, or no reply), don't wait and don't keep retrying. Try the other legitimate fallbacks: request site access, use the homepage form instead of a deep link, use the mobile or another regional version of the site.
3. **Only then** move to another source and record the gap in the coverage table as "CAPTCHA, not solved".
4. If a check comes back on every page, ask the user once whether they want to keep solving them or skip that site, and go with their answer.

The same applies to sign-in walls: the user signs in themselves, and you never type their password.

### Always price each direction separately (mandatory for round trips)
For every round trip, run a one-way search for the outbound and another for the return, on any airline. Pick the cheapest one-way in each direction that meets the user's rules (times, stops, layovers, trip length, bags). Add the two together and compare that total with the best round-trip fare that meets the same rules. Splitting the trip across different airlines is allowed by default; the user doesn't need to ask for it.
- If the user has a time preference for one direction (e.g. a morning return), look closely at that direction. A round-trip fare can price the preferred time very high while another airline's one-way is cheap.
- Present the cheapest split next to the cheapest round trip in the results, with the saving in dollars.
- When you recommend a split, mention briefly what it means: two separate bookings and two sets of fare rules, and if one airline cancels or changes its flight, the other airline won't help. Because each ticket covers a complete one-way trip with no connection between them, this risk is low. Don't treat it like a self-transfer connection.
- Point out any fare-type difference between the two tickets (e.g. one is Basic and the other includes a carry-on), because the user's bag needs apply to both.

### Structural tricks (try on both tracks where they make sense)
- Nearby and secondary airports at both ends.
- Open-jaw: fly into one city and home from another.
- Departing ±1–3 days. Midweek and Saturday departures are often cheaper.
- Free stopover programs on long-haul routes (an extra city at no added fare).
- A positioning flight: a cheap hop to a hub that has much cheaper long-haul fares. Only worth it if the saving clearly beats the extra time and risk.
- Checking a different point of sale or currency (the airline's site for another country). Disclose any card foreign-transaction fees and confirm the user can legally use that fare.

Record every price you see along with its source, fare type (basic or standard), what's included, and the time you checked. Prices move constantly, so the timestamp matters.

## 3. Hunt discounts properly

### Promo codes
Airline promo codes are real but less common than coupon sites suggest. Some major airlines rarely or never publish public codes, while others (often low-cost and some regional carriers) release them regularly through newsletters, SMS sign-ups and social media.

- **Search in this order:** the carrier's own deals or offers page (already covered in Track B) → the carrier's official social accounts → reputable deal trackers (Airfarewatchdog, Skyscanner's promo pages, The Points Guy, Going) → coupon aggregators (RetailMeNot etc.). Treat coupon aggregators as the least reliable source, since many of their codes are expired or bait.
- **Never invent, guess or "try variations of" codes.** Only use codes that appear in a source you can cite.
- **Always try every code you find. This step is mandatory, not optional.** Collect every cited code for **every carrier that flies the route**, not only the shortlist. Include codes from coupon aggregators, codes that look expired, and codes whose published dates don't match the trip. Test each one on that carrier's own site. "It's expired", "the dates are blacked out" and "that airline is too expensive anyway" are not reasons to skip a test. Only the site's own verdict counts. Use the user's exact route and dates, ideally the itinerary that's currently top-ranked or the cheapest one from that carrier. Stop before any payment step.
- **Search for codes on every run.** Before testing, do a fresh web search per carrier for codes, including that carrier's deals page, its social accounts, deal trackers and coupon aggregators. Never reuse code results from an earlier run or session as if they were current. When asked to repeat a search, re-test every code.
- **How to test efficiently:**
  - Run the search once with the first code. After that, use the results page's "Modify search" panel to swap codes, so you don't rebuild the form each time.
  - Some carriers take the code as a URL parameter (Air Canada's search URL accepts `promoCode=`). Use that when it works.
  - Check the site's format rules before typing. WestJet, for example, only accepts 7- or 9-character codes.
- **Confirm each test actually ran.** A stale error banner from the previous attempt can look like a fresh rejection. Reload the search page (or reopen "Modify search") before each code so every code is tested on a clean page. Check that the code shows in the search form and that the results reloaded (a new search or session ID in the URL, or a changed price). If the same message appears for two codes in a row, reload and test the second one again before you record it. If you can't confirm a test ran, redo it.
- **If the site shows no verdict at all** (no error, no discount line), check the fare breakdown or the next booking step, stopping before payment, for a discount line. If there still isn't one, record "no discount applied, no message shown". Don't record it as a rejection.
- **Record the site's own verdict word for word**, for example "promotion code … invalid or may have expired" or "Invalid discount code". If a code works, record the price before and after, and for which flights.
- Only list a code as "unverified" if the site wouldn't let you test it: a login wall the user chose not to sign in to, a CAPTCHA the user couldn't or didn't solve, a code tied to a point of sale you can't reach, or a code restricted to a group the user isn't in (e.g. airline employees). Say why. Never fold an unverified code into the headline price.
- Masked codes (e.g. "***NQ1") can't be tested. List them as not testable rather than guessing the hidden characters.
- **Mention newsletter sign-up bonuses** (some airlines email a welcome code). Signing up is the user's call, so suggest it rather than doing it.

### Other discounts to check, based on what the user told you
- **Age and status fares:** student, youth, senior, military. Many are only available by phone or need ID. Say so rather than assuming they apply online.
- **Points and miles:** check whether an award booking or a points-plus-cash fare beats the cash price. Count taxes and fees on awards and give a rough cents-per-point value.
- **Credit card perks:** companion vouchers, travel credits, booking through a card's travel portal, free checked bags with an airline's co-branded card.
- **Memberships:** Costco Travel, CAA/AAA, alumni or employer travel programs.
- **Cashback portals or OTA rewards** when booking through an agency.
- **Price-drop protection** on airlines that let you rebook for free if the fare falls.
- **Error and mistake fares** from deal communities. Mention one only if it's live on the user's route, and warn that airlines sometimes cancel these.

### Tactics to disclose but not recommend by default
Hidden-city ticketing ("skiplagging": booking past your real destination and getting off at the layover) and throwaway ticketing are generally legal, but they break most airlines' terms of carriage. The risks are real: checked bags go to the ticketed destination, the rest of the itinerary gets cancelled, and the airline can cancel your miles, bill you, or ban you. Only bring these up if the saving is large, and if you do, spell out those risks. Never make one the top pick unless the user has explicitly said they accept them.

## 4. Compute the true total cost

For every option, compute the price **for this user's actual needs**:

base fare + taxes + checked or carry-on bag fees (both directions) + seat selection if they need to sit together + booking or payment fees + currency-conversion cost + ground transport to an alternate airport (rough estimate) − verified discounts.

This step often reorders the list. A budget carrier's "cheap" fare plus two bags can cost more than a full-service fare with bags included. Always show both the sticker price and the true total.

## 5. Present the results

Keep the output scannable and lead with the answer.

**Top line:** the single cheapest sensible option, its true total, and where to book it. If anything in the coverage table is incomplete, say so right after the top line.

**Ranked table:** usually 3–6 options, sorted by true total.

| # | Route & times | Airline(s) | Stops | Airline direct | Best search-engine / OTA price (where) | True total | Discount applied | Book via | Notes / risk |
|---|---|---|---|---|---|---|---|---|---|

- "Airline direct" and "Best search-engine / OTA price" show the two tracks side by side for the same flight.
- "Book via" is wherever the true total is lowest, with a link.
- "Discount applied" shows the code, sale or perk and whether it was verified (✅) or not (⚠️).
- Notes cover things like basic economy restrictions, self-transfers, long layovers, or an unfamiliar OTA.

Then briefly:
- **Carrier deals found:** current sales, member fares and codes from each carrier's site, with travel windows and expiry, including ones that didn't apply to this trip.
- **Other discounts found:** codes and perks from elsewhere, with status and source, including any that didn't work, so the user doesn't waste time on them.
- **Codes tried:** a table of every code. Columns: code, source, carrier, itinerary tested, result (✅ applied with before → after price / ❌ rejected with the site's message / ⚠️ not testable and why).
- **Coverage table (required):** one row per carrier that flies the route, plus one row per search engine. Columns: deals page checked / own-site search done (price found) / codes found / codes tested / blocked and why. Every cell must be filled. A blank or "not checked" cell needs a stated reason, and the reply must point it out before the top-line answer, not only in the table.
- **Book now or wait?** Base this on Google's price indicator, any carrier sale ending soon, and how close the departure is. Suggest setting a price alert on Google Flights or Skyscanner, or signing up for the carrier's sale alerts, if waiting.
- **Caveats:** when the prices were checked, and that fares change until ticketed.

If an option comes from a small or unfamiliar OTA, say so. Booking direct, or through a well-known agency, is usually worth a small premium because changes and cancellations go more smoothly.

## Guardrails

- **Never purchase or enter payment details.** Stop at the final review screen and hand over to the user. Don't create accounts or sign the user up for newsletters without asking. If a member-only fare needs a login, tell the user the price it shows (if visible) and let them decide whether to sign in.
- Don't share the user's personal details on third-party sites without asking.
- **CAPTCHAs and bot checks:** never solve them yourself or get around them. Hand them to the user as described in "Blocked sites and CAPTCHAs". If the user can't or doesn't solve one, use the other legitimate fallbacks, then another source, and record the gap.
- If you have no browser at all, do the deals and discount research with web search (carrier deals pages often load as plain pages), explain that live prices couldn't be checked, and give the user pre-filled search links for Google Flights, Skyscanner and each carrier's site for the exact route and dates.