# RobAJobBob 🧭

A personal career & travel planning app built for one specific person — Rob (Robert Kirkpatrick),
not a generic product. It's an installable, phone-first PWA — built to live on his iPhone home
screen, with a full responsive web view too — that sits alongside his day-to-day life at
Bespoke Events London and helps him think through five things at once — plus one tab that's about something else entirely (The Rob Tapes, below):

1. **Long-term career** — he's not sure yet, and that's fine. The Career Compass turns his real
   background (Bespoke Events London, running the bar solo at Cheeky Clucker, a Music Management degree
   from BIMM, and real label/artist-management/promotions roles at Open Room Records, Sleeping
   Dog Promotions, Bang Bang Merch and Madway Brewery) into 13 concrete, realistic directions,
   each with the actual steps to get there — spanning the obvious music/events/hospitality paths
   and a wider set of generalist corporate options (project coordination, procurement, business
   operations, recruitment, marketing) that don't need years of retraining to start, so there's a
   genuinely broad set of directions on the table, not just the ones tied to the music industry.
   A filter (Music & Events / Corporate / Hospitality & Travel) keeps 13 cards easy to scan
   instead of one long scroll.
2. **A 5-year working holiday** across New Zealand, Australia and Canada — sequenced against
   realistic working-holiday visa lengths (with UK-specific rules baked in, since that's his
   passport), with a Casual Jobs Explorer naming real platforms and employers per country, not
   just categories.
3. **Actually applying for jobs** — the Apply tab checks a pasted job spec against his real work
   history, surfaces what to lead with, flags what's worth covering off first (with free options
   named where they exist), and drafts a tailored pitch, CV bullets and STAR-format interview
   prep — no external AI calls, just a transparent keyword-matching engine running entirely
   on-device. It isn't fixed to what was known when this was built either: a "Your own talking
   points" section on the About Rob tab lets him add anything else worth using — a project, a specific
   achievement — and **every Experience Log entry from the Kit tab is matched too**, so the tool
   gets better at its job every time he records having done something. Saved applications track a
   real status (applied / interview / offer / rejected) plus free-text notes and a "next step by"
   date that surfaces on the home screen once it's due — so it works as an actual job-search
   tracker, not just a pitch-generator history.
4. **Knowing how to say it** — the Skills tab. Having done something and being able to write it
   down in the words an application wants are two different skills, and the second one is the
   one that actually loses people jobs. Thirteen transferable skills are drawn out of his real
   history — working unsupervised, leading a shift, logistics, running an event on the day,
   suppliers and costs, coordination, client-facing work, music-industry credibility, marketing,
   on-the-spot problem solving, unsociable hours, self-teaching, whole-business fluency — each traced back to the
   named jobs that prove it and each written **three ways**, because an application asks for it
   three ways: a CV bullet, a sentence for a cover letter, and something he'd actually say out
   loud in the room. Every line is one tap to copy. A lookup box takes a phrase straight out of
   an ad ("able to work on your own initiative") and returns only the skills that genuinely
   answer it, and a **By job** view flips the question round — pick a past job, see what it
   proves and how that role reads as CV bullets, copyable role by role or as a whole CV.
5. **What happens after** — the Kit tab's Experience Log lets him record a dated entry every time
   he works something, anywhere, optionally tagged to a Career Compass path. Each entry immediately
   becomes matchable evidence in the Apply tab, and the whole log copies out as CV bullets in one
   tap. Five years from now that's real, specific evidence for whatever comes next — travelling
   on, a role picked up locally, or heading home — not a vague "went travelling" line on a CV. The Route tab also
   covers the practical side of coming home: the UK State Pension/National Insurance implications
   of years abroad, and that the same tax-residency test applies in reverse on the way back.

None of these compete — travel-era casual jobs feed evidence back into the long-term career
paths, the Skills tab turns all of it into words he can paste into an application, and the Apply
tab draws on the lot. A prominent home-screen callout also flags the
thing that matters most given where he's starting from: UK applicants are eligible right through
age 35 on Australia 417, NZ Working Holiday and Canada IEC alike, so the real cut-off on all
three is the 36th birthday, not the 35th as it's easy to assume — he's 32 with no firm start
date, so timing is the one thing worth not letting drift.

The Travel Route tab turns that birthday into arithmetic rather than a warning. It computes the
cut-off date from his birth date (the deadline to have each visa *lodged* — or, for Canada, been
invited — not to have finished travelling, since eligibility is assessed at that point), then
works the whole route backwards from it:

- **A verdict on the plan as drawn** — whether every leg fits inside the cap, fits but only just,
  or doesn't fit at all.
- **The one date that actually matters** — the latest the trip can *start* and still have the
  final country begin before the cut-off. With the current default route that's a specific day,
  and pushing the start past it costs a country. That number is the whole point of the tab: it
  turns "don't let this drift" into a deadline that can be put in a calendar.
- **A lodge-by date per leg**, on a conservative lead time per country (Canada's is longest,
  because IEC needs a pool profile, an invitation and a permit, and only the invitation has to
  beat the birthday), shown once it's close enough to act on.
- **A per-leg verdict** — `ok`, `tight` (starts after the cut-off but inside the roughly
  12-month first-entry window a granted visa gives, so it works only with no slack) or `blocked`
  (starts so far past it that no application lodged in time could still be used).

Two dates are stricter than "before the 36th birthday" and the tab shows both. Australia's
deadline is midnight Australian Eastern time on the day *before* the birthday, so the app
treats that day as the last one for every leg. New Zealand only takes UK applicants who
normally live in the UK, meaning not away for more than two years when they apply. On a
route with a long Australian stretch first, the New Zealand leg gets its own earlier
"apply by" date, two years after leaving.

### Visas & dates

A page of its own, reached from the switcher at the top of the Route tab (and a Home card), built
to make the paperwork as hard to get wrong as possible:

- **Your dates** — every date that matters, in order, with a countdown: when to apply for each
  visa, the latest day the trip can start, when to get into Canada's IEC pool (six months before
  the 36th birthday, because an invitation can take a few rounds), and the very last day. With no
  start date set yet, each one is the *latest* it can happen; set a start date on the Route tab
  and they come forward.
- **One tap into the phone's calendar.** "Add all the dates to my calendar" builds a calendar file
  on the phone (nothing is sent anywhere). Every date gets three nudges: a separate "3 months to
  go" event, then alerts 30 days and 1 week before, at 9am. On an iPhone it opens the Calendar
  "Add All" sheet. Not yet tried on a real iPhone, so worth checking once.
- **How to apply, step by step** — for Australia, New Zealand and Canada: a big button straight to
  the official application, the key facts, five or six numbered steps, what to sort out in the
  first week after landing (tax file number, IRD number, SIN, bank account), and the official
  links. UK passports are exempt from Australia's new second/third-year registration and
  invitation process from 1 March 2027.
- **Before you leave the UK** — passport expiry, ACRO police certificate, P85 for HMRC, voluntary
  National Insurance, each with its gov.uk link.
- **Roughly what it costs** — visa fees, flights, insurance and the "landing money" each visa
  expects, converted to pounds at rough rates. For the default route that's roughly
  £12,500–£17,500 for the whole five years *if he earned nothing at all*, and about £4,750 needed
  before leaving. He already has savings in place, and a savings figure on the About Rob tab
  checks the estimate against it.

### Country guides (Places)

In the Route switcher and the menu. Pick a country (the chips follow his country order) and it
breaks down by place: ten per country, from the cities to the ski towns, harvest regions and
remote resorts. Each one says what's there, the jobs that suit travellers, when to go, where
to stay, and, where it applies, why it matters for his own background (music, events,
production hire). Under that, per country:

- **Finding work**: job sites, seasonal boards, shift apps and agencies, with links.
- **Somewhere to stay**: hostels for the first week, room-share sites and Facebook groups,
  house-sitting, work-for-board, and staff housing where that's the only realistic option
  (Whistler, Banff's "need to reside" rule).
- **Groups and communities**: the Reddit and Facebook groups worth joining.
- **Tickets and licences for work**: RSA/RCG, White Card, forklift and traffic control in
  Australia; duty manager, Site Safe and forklift in NZ; each province's bar certificate,
  WHMIS and an International Driving Permit for Canada.
- **Money, health and admin**: working holiday tax, claiming super back, Medicare under the
  UK agreement, ACC, Canada's insurance condition, provincial driving rules, banks, phones
  and rental scams.

The data is `COUNTRY_GUIDES`, with its own `GUIDES_CHECKED` date. Casual jobs also gained
**Warehouse & logistics** (his current job) and **Labouring & traffic control**, and the Apply
tab now recognises those tickets in a job ad.

The Kit checklist picked up the licence and admin items that are easy to miss: an
International Driving Permit before Canada, checking the photocard's expiry (it can't be
renewed from abroad), Medicare, Canada's health insurance, and claiming super back. Before
any start date is set, the Home screen now says "First stop: Australia" rather than claiming
he's already there.

### Van life

The fourth page in the Route switcher (also in the menu), for living out of a van in Australia
and New Zealand. Written for Rob as he is, about 6ft 3 and driving on a UK car licence, so
there's nothing to fill in. It skips the basics he already knows.

- **The short answer** up top: a long-wheelbase, high-roof van, a standard double bed (1.88 m)
  running front to back with the foot end left open, 3,500 kg or less on the plate, lithium and solar, and in NZ a certified
  self-contained van.
- **Vans that fit you.** Each make with its inside height and one line on why or why not:
  Sprinter, Crafter/TGE, Transit H3 and Ducato marked as good picks; Master, LDV Deliver 9,
  HiAce (pop-top only), Staria/Transporter, and the buses that are over his licence. A
  dropdown covers buying one already built (ex-rental fleets, Trakka, Jayco and others).
- **Layouts that work.** Three small floor plans drawn in SVG: a fixed double at the back,
  a sofa that slides out to a double, and a double plus a washroom for NZ certification.
- **Storage and where everything goes.** A side view of a fitted-out van with numbered spots:
  shelves and a wardrobe against the bulkhead (the steel wall behind the seats, worth keeping),
  overhead lockers, the kitchen, router and roof aerial, solar and fan, the water tank, one
  electrics cupboard, the under-bed "garage" and the grey tank. Cards cover each one, plus
  keeping the weight under 3,500 kg. The floor plans show the bulkhead and its shelves too.
- **Kitting it out.** Power (lithium battery, DC-DC charger, solar, inverter), fridge, gas and
  diesel heat, water tanks, the bed itself (a standard
  double mattress to keep it cheap, foot end left open so he fits at 6ft 3) and security.
- **Internet in the van.** Phone hotspot (Telstra outside the cities), a 4G/5G router with a
  roof aerial (boosters are illegal in Australia), and Starlink Mini for off-grid stretches.
- **Build order** for a self-build, so nothing gets ripped out later: weigh, rust and
  insulation, holes, cables before walls, bed and bulkhead storage first, electrics and gas
  signed off, certify and weigh again.
- **Keeping it legal.** The 3,500 kg category B limit, the NZ and NSW time limits on a UK
  licence, WoF/rego/road user charges, the green warrant, the electrical warrant (EWOF) and
  gas certificate, and insurance and breakdown cover.
- **Rough prices** (AUD unless marked NZD, checked late 2026): cheap and better prices for
  the essentials (battery, DC-DC, solar, fridge, heater, fan, water, mattress, build materials,
  router, Starlink, the NZ toilet and EWOF), rough totals for a basic and a comfortable build,
  and asking prices for vans in both countries. Data: `VAN_PRICES`, `VAN_LISTINGS`.
- **Washing**, **where you can sleep in it** (NZ's self-contained rules since 7 June 2026),
  **on the road** (distances, wildlife at dusk, the Cook Strait ferry, the camping apps) and
  **buying, hiring and selling**.

The data is `VAN_MAKES`, `VAN_READY`, `VAN_PLANS`, `VAN_SIDE_KEY`, `VAN_STORAGE`,
`VAN_BUILD_STEPS`, `VAN_FITOUT`, `VAN_WIFI`, `VAN_LEGAL`,
`VAN_WASH`, `VAN_CAMPING`, `VAN_TRAVEL` and `VAN_BUY`, with their own `VAN_FACTS_CHECKED`
date. Inside heights are rough makers' figures; the page says to measure the real van.

The Apply tab also has **"Your CV, once you're over there"**: what changes in each country (no
photo or date of birth, a right-to-work line near the top, local phone number, the bar-work
certificate each place needs: RSA in Australia, Serving It Right or Smart Serve in Canada).

**Fewer tabs.** The bottom bar is Home, Career, Route, Apply, Kit, About, Trials. Route has a
switcher for Route / Visas & dates / Places / Casual jobs / Van life, and Apply has one for Check an ad / How to say
it (the Skills tab). Old links to `#jobs` and `#skills` still work.

**His own corrections.** On the About Rob tab every job in the work history has an ✎ Edit button
(title, company, dates, description). Edits are kept separately, so "Back to the original" is
always there, and they flow through to the Skills tab and CV copy. Cheeky Clucker is set to
Jul 2022 – Jul 2024 as a best guess; he can fix it there.

Plus concrete advice on making the most of each scheme before then, and the reasoning behind the
default Australia → New Zealand → Canada order and what would change it.

The plan also treats "funding the trip" and "staying funded and engaged for five years" as two
different problems. The Route tab names real music/events hotspots per country (Melbourne,
Wellington, Toronto, alongside the more obvious Sydney/Bondi, Queenstown/Wanaka, Whistler) tied
to his actual background, and points at real ways to stay plugged into the UK music industry
while he's away (Music Managers Forum, Association of Independent Music) so reconnecting with
his old label/promotions contacts on return is a warm re-entry, not a cold restart. Each Career
Compass path also notes how portable it actually is — useful in every country on the route, and
usable when he's back in the UK, or not.

## Running it

No build step, no dependencies — it's four static files.

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Or open `index.html` directly in a browser. To actually install it on an iPhone: open the
GitHub Pages URL in Safari, tap Share → **Add to Home Screen**. From then on it launches
full-screen, works offline, and updates itself in the background (with a one-tap rollback if
an update ever looks wrong — see Settings below). Each tab has its own URL (`#apply`, `#roadmap`
and so on), so the phone's back gesture moves back a tab instead of closing the app — which
matters once it's installed and there's no browser chrome to navigate with — and a link straight
to one tab opens on it. On a wider screen it automatically switches to
a full web-app layout with a docked sidebar instead of the bottom tab bar — see Settings to pin
it to Phone view or Web view regardless of window size.

## Structure

Everything lives in one file on purpose, matching the pattern used across this account's other
personal apps (ThornProcurement among them) — one HTML file is easy to keep, easy to host on
GitHub Pages, and easy to hand-edit without a build step.

- `index.html` — the entire app: markup, styles, content data, and all the logic (tabs, the
  colour engine, the travel-date maths, the job-spec matching engine, localStorage persistence).
  Search for the `DATA` comment block near the top of the `<script>` section to find:
  - `CURRENT_EMPLOYER` — who he actually works for, looked up from public sources rather than
    assumed: Bespoke Events London, a London event design and production company whose technical
    hire arm (Bespoke Hire) runs audio, lighting and rigging out of the Kent production warehouse
    on the Medway City Estate, about fifteen minutes from Chatham. The split inside it is
    deliberate — `about`/`what`/`hire` is what the *company* does and is checkable; `yours` is
    what *Rob* does and comes from him. The venue list (V&A, Natural History Museum, Kensington
    Palace, Tower of London and others the company officially supplies) is rendered explicitly as
    a **prompt, not a line to paste**: the app will not turn "my employer supplies the Tower of
    London" into "I worked the Tower of London", because inventing a CV is the one thing this
    tool must never do. Carries its own `checked` date and source links, same convention as
    `FACTS_LAST_VERIFIED`.
  - `EMPLOYMENT_HISTORY` — his real, dated work history (source of truth for the Apply tab).
    Each role also carries a `cv` array: that role written the way a CV writes it, present tense
    for the current job and past tense for the rest. Those bullets live on the role rather than
    being assembled from `SKILL_STORIES`, because a skill's wording deliberately spans several
    jobs ("three separate employers handed me the shift") and pasting that under one employer
    would put other people's jobs in it.
  - `EVIDENCE_BANK` — keyword → real-experience mappings the Apply tab matches job specs against,
    each also carrying a `star` field (an interview-prep prompt for that piece of evidence).
    Anything he adds himself via the About Rob tab's "Your own talking points" lives in
    `localStorage` under the same shape and is merged in at match time — `EVIDENCE_BANK` alone
    isn't the full picture once he's used that.
  - `SKILL_STORIES` — the Skills tab: one entry per transferable skill, each carrying the jobs
    that prove it (by `EMPLOYMENT_HISTORY` id, so the two can't drift apart), the same claim
    written three ways (`cv` / `letter` / `interview`), a `star` prompt, and the `keywords` a
    job ad would use when asking for it. Deliberately *not* fed into the Apply tab's fit
    scoring — it's the same underlying experience as `EVIDENCE_BANK`, re-phrased, so counting it
    twice would inflate every match. It only ever adds a "how to actually say it" section.
  - `GAP_SUGGESTIONS` — common job-spec asks (certs etc.) not covered by the evidence bank, each
    with a real next step and whether it's free
  - `FACTS_LAST_VERIFIED` — the date every fee, scheme length and tax rule below it was last
    checked against an official source. The Route tab prints it, and once it's older than
    `FACTS_STALE_AFTER_MONTHS` the tab shows a "these were checked N months ago" warning of its
    own accord. **Bump it only when the numbers are actually re-checked**, not whenever the file
    is edited — its whole value is that it can be trusted to mean what it says.
  - `LODGE_LEAD_MONTHS` / `FIRST_ENTRY_WINDOW_MONTHS` — the deadline engine's two assumptions:
    how far ahead of arriving each country's visa realistically needs lodging, and how long a
    granted visa gives to make first entry. Deliberately conservative rules of thumb, not quoted
    service standards.
  - `JOB_SEARCH_PLATFORMS` — real job boards/agencies, grouped UK-corporate vs AU/NZ/Canada
  - `CAREER_PATHS`, `CASUAL_JOBS`, `VISA_DEFAULTS`, `TOOLKIT_CHECKLIST_TEMPLATE` — the rest of
    the content. **These are the blocks to edit** if specifics change.
- `manifest.webmanifest` / `sw.js` / `robajobbob-icon-v2.png` — makes it an installable,
  offline-capable PWA. `sw.js` also powers the Settings panel's "use previous version"
  rollback by keeping one snapshot of the app from before the last update.
- `robajobbob-icon-v2.svg` — the editable source of the home-screen icon. The `.png` is that
  file rendered at 1024×1024; edit the SVG and re-render rather than touching the bitmap.

## The Apply tab

Paste a real job ad in and it's checked against three merged sources — the built-in
`EVIDENCE_BANK`, his own talking points from the About Rob tab, and every Experience Log entry from the
Kit tab — by simple, inspectable keyword matching. Nothing is sent anywhere, there's no API call
and no AI model involved, just word-boundary matching against real, named experience (single-word
keywords like "av" match as whole words only, so they don't false-positive inside words like
"available" or "average"). It renders:

- **A fit-strength line** up top — strong / decent / a bit of a stretch / no match — scored on
  two things, because either alone lies: *breadth* (how many different areas of his background
  the ad touches) and *depth* (how many specific things it asks for that he can point at).
  Breadth alone rated a bar-supervisor ad "a stretch" because it hit only one evidence area,
  ignoring that it hit that one area a dozen times over; depth alone would over-rate an ad that
  just repeats "customer service". Both are measured against the fixed built-in bank, so his own
  additions can lift a score but never lower one — scoring against the merged bank meant every
  piece of real evidence he added made every job look like a *worse* fit, which is backwards.
- **What matches** — which parts of his real history line up, sorted by how strongly each one
  matched, each traceable back to a named employer (Bespoke Events London, Cheeky Clucker, Foot Asylum,
  Tesco, Open Room Records, Sleeping Dog Promotions, Bang Bang Merch, Madway Brewery) or, for
  the two self-extending sources, labelled *Added by you* / *From your Experience Log* so a hit
  off something recorded last month is as traceable as one off the built-in bank.
- **Worth addressing** — job-spec asks with no match (first aid, food hygiene, RSA, etc.), each
  flagged free or paid with a real, current way to close the gap.
- **Already covered** — the flip side of that: job-spec asks he already has sorted (a degree, a
  driving licence) get their own explicit reassurance instead of just silently not appearing
  anywhere.
- **A draft pitch and CV bullets**, generated from the matched evidence, with one-tap copy.
- **If it gets to interview** — collapsible STAR-format prompts (Situation/Task/Action/Result)
  built from the same matched evidence, so there's real prep material the moment an ad matches
  well, not just a pitch.
- **Saved applications**, each tracked through an actual status (not sent / applied / interview
  arranged / offer / rejected / withdrawn) with a live summary count, plus free-text **notes**
  (who he spoke to, what was said) and a **"next step by" date** — anything dated today or
  earlier shows up on the home screen as a chase, so a follow-up can't quietly get forgotten.
  Loading a saved application back into the box marks it as the one being edited, so re-analysing
  and saving *updates* it rather than leaving a second copy behind, and re-running it later picks
  up whatever evidence has been added since. A first-ever open seeds one real worked example
  (`EXAMPLE_APPLICATION`) — an actual Artist Management Assistant listing from Crisp Music, run
  through the tool for real — so the tab shows a genuine result immediately instead of an empty
  state; delete it any time and it never comes back.

A "Before sending anything" card covers the things that help every application regardless of this
tool: a LinkedIn profile matching the CV, a proper professional photo for LinkedIn/CV specifically,
and two references lined up in advance. A "Where to actually look" card names real platforms —
LinkedIn Jobs, Indeed UK, Reed.co.uk, Totaljobs, CV-Library and Hays/Reed Specialist
Recruitment/Michael Page/Adecco/Randstad for UK corporate roles now, plus Seek.com.au, Seek.co.nz,
Trade Me Jobs, Indeed.ca and Job Bank Canada for once he's travelling.

## The Skills tab

The Apply tab answers *does this ad fit me?* The Skills tab answers the question that lands
immediately afterwards and is genuinely the harder one: *I've done that — but how do I say it?*

It's browsable without pasting anything, and it works from either end:

- **By skill** — thirteen cards, each one a transferable skill with **Where it comes from** (the
  actual named jobs and what he did in them) and **Say it like this**: the same claim as a CV
  bullet, as a cover-letter sentence, and as something he'd say out loud in an interview, each
  with its own Copy button. A collapsible *Prep the story behind it* gives the STAR prompt.
- **By job** — the same material the other way round: each role from `EMPLOYMENT_HISTORY` with
  its own ready CV bullets, a **Copy this role as a CV block** button (heading line plus
  bullets, formatted the way it's actually pasted), and tappable chips for everything that role
  proves, which jump straight to that skill's wording. One button at the bottom copies every
  role as a full CV.
- **The lookup box** — type the phrase straight out of an ad and it returns only the skills that
  answer it. Matching runs in two passes and the second only fires if the first finds nothing: a
  direct hit (the ad's own phrasing in a skill's keywords, or the whole typed phrase appearing in
  the skill) is a real answer, and once there's one of those the loose word matches are noise.
  Scoring everything on one scale instead returned ten of twelve skills for "able to work on your
  own initiative" — the same as returning nothing. The loose pass is the fallback for wording the
  keywords don't cover: it strips the obvious English endings off each word and looks for what's
  left at the *start of a word* in the skill's text, so "promoting" finds "promotions" without
  "live music" finding every mention of a de-**live**-ry.

The Apply tab picks the same material up automatically: analyse a job ad and a **How to actually
say it** section appears alongside the matches, showing the cover-letter and CV wording for
whatever the ad asked for, with the ad's own phrases quoted back so it's obvious *why* each one
surfaced. It's excluded from the fit score on purpose (see `SKILL_STORIES` above) — it changes
what he writes, not how good a fit the app claims he is.

## The look

The icon is a sunrise over a road with a flight path arcing across it, framed as a passport
stamp — the whole app in one picture: somewhere to get to, a way of getting there, and a
deadline stamped around the edge. Inside, the app is styled as a warm travel print rather than
a form: an illustrated night-into-sunrise hero on the home screen, colour-coded tiles on the
navigation cards, section headings with an accent rule, hand-drawn underlines under page
titles, passport-stamp marks on the route tickets, and a light paper grain over the whole page.

All of it is derived from the same design tokens the colour engine sets, so every one of the
fifteen themes, dark mode and the brightness slider still work exactly as before —
and **high contrast switches the decoration off entirely** (no grain, no gradients, no tinted
surfaces) so legibility always wins when it's asked for. Motion is equally optional: the
staggered entrance, the drifting plane and the two confetti moments — finishing the Prep Kit
checklist, and marking an application as an offer — are all off under `prefers-reduced-motion`.

## The menu

On a computer the side menu has a dropdown under each tab listing what's inside it: the
sub-pages (Visas & dates, Casual jobs, How to say it) and the main sections (What it costs,
Saved applications, Work history, Dad-isms…). One tap opens the tab and scrolls straight to
that section. On a phone, the ☰ button at the top left opens the same menu as a slide-out
drawer, so nothing is more than two taps away. The tree is the `MENU` list in `index.html`;
each entry names a tab and the opening words of the heading to jump to.

## The Rob Tapes

(It used to be called "Life and Trials of Rob". That's now the line above the title.)

The one tab that isn't about a job or a visa. It's the history of Rob and Emma's friendship,
year by year, set up as a shelf of home-video tapes. The running joke is a custody hearing:
two grown adults taking turns being the dad. Mostly Rob, sometimes Emma, and now and then
nobody at all. Good and bad both go on tape, because the point isn't that he always got it
right. The point is that he turned up.

- **The custody hearing** is a camcorder-viewfinder card at the top. The score is a **tug of
  war**: Rob and Emma heave on a rope, and the knot gets hauled toward whoever has more *dad
  points* (one per memory where that person was on dad duty). A "current ruling" changes with
  the score. Buttons: record a memory, **▶ Play all the tapes**, and 🎲 Random.
- **The telly.** The year that's playing is on an old CRT TV: scanlines, a rolling bar, a VCR
  on-screen display with a ticking tape counter, and that year's first photo slowly drifting
  across the screen. A year with words but no pictures shows colour bars; a blank year shows
  snow and NO SIGNAL. Changing tape bursts into static. Under it, a VCR with chunky ◀◀ ▶ ▶▶
  keys and a green LED readout.
- **Press play** (the big ▶ on the screen or the VCR key) and every memory from that year
  onwards plays back to back, full screen: photos drift for 6 seconds, videos play through
  (with sound where the phone allows it, otherwise a "tap for sound" button), and memories
  with no pictures get a title card that stays up long enough to read. Progress bars across
  the top, tap right to skip, left to go back, the middle (or space) to pause, and an END OF
  TAPE screen at the finish.
- **Photos develop** like a polaroid as they appear, and the rubber stamps slam down.
- **The tape shelf** has one VHS spine per year, from the year it started up to now. Each spine
  shows the year, its nickname, how many memories are on it, and a trophy if someone won
  *Dad of the year*. To move between years, tap a spine, swipe across the tape that's playing,
  use the ◀◀ / ▶▶ keys on the VCR, or press the arrow keys on a keyboard. An empty year says so,
  in character.
- **Each memory** is a slightly crooked polaroid. It holds a title, an optional month, the
  story, any number of photos and videos (tap to open full screen), and two rubber stamps.
  One says **who was being the dad** (Rob / Emma / joint custody / no adults present). The
  other says **how it went** (Dad of the year / Meant well / Questionable parenting). There's
  a separate **"Rob's version of events"** box on every memory, left for him to argue back in.
- **Prompts, not invented history.** Nothing about the friendship is made up. Instead the
  page offers tappable starters ("The worst advice he ever gave (and I took)", "A lift home
  he didn't have to give", "The time I had to be the grown-up"…), and each one opens the
  recording form with that title already filled in.
- **Dad-isms** is a wall of speech bubbles: things one of them says that the other now says too.

**Where it's stored.** The words go in `localStorage` (`robajobbob-journey`), so the normal
backup includes them. Photos and videos go in IndexedDB (`robajobbob-journey-media`),
because a single phone video is bigger than localStorage's whole allowance. Photos are
scaled down to 1800px when saved; videos are kept as they are. Nothing is uploaded. To get
memories from one phone to the other, **Pack up the tapes** puts everything, media included,
into one file and opens the phone's share sheet (AirDrop, WhatsApp…). **Unpack** on the
other phone merges that file in and never overwrites what's already there.

**Built-in memories.** `JOURNEY_BUILTIN` in `index.html` can hold memories that ship with
the app and appear on every phone. Their media files go in a `journey/` folder next to
`index.html`. Note that **this repository and its GitHub Pages site are public**: anything
put there can be seen by anyone who has the link. That's why it ships empty, and why
recording on the phone is the default. The service worker never caches `journey/` and
never caches ranged requests, because Safari refuses to play a video served whole out of a
cache.

## Search (the magnifying glass, top right)

Where the profile initial used to be. It searches the words on every page (jobs, places,
visas, licences, the van, the work history, the checklist, even the Rob Tapes) and lists
matches with the page and section they're on, the matching words highlighted. Tapping one
opens that page, unfolds the panel it's inside and scrolls to it with a brief outline.
There are suggestion chips before anything's typed, Enter opens the top result, and on a
computer `/` or Ctrl/⌘+K opens it.

It reads the rendered pages rather than a separate copy, so anything added to the app is
searchable straight away. The country guides for the countries not on screen, and casual
jobs or career paths hidden by a filter, are indexed too, and jumping to one switches the
country or clears the filter. The profile photo and details still live on the **About Rob**
tab.

## Settings (the cog, top right)

Tap the gear icon on any screen for:

- **Colour theme** — 15 full-app colour themes (not just an accent swap — background, text
  and all four accent colours shift together), generated at runtime from one seed hue per
  theme rather than hand-written per colour.
- **Brightness** — an 80–120% screen filter, with Dim/Normal/Bright presets.
- **Dark mode** — **on by default.** Dark surfaces lean most of the way to midnight blue
  whatever theme is picked, so the page reads as night rather than a muddy copy of the light
  colours; the theme still sets every accent. In dark, cards get a hairline highlight along
  their top edge, callouts glow with their colour rather than being filled with it, buttons
  carry dark text on the bright accent, and the bottom bar is frosted glass. Switch it off
  for the light version; it never follows the phone's own setting.
- **High contrast** — overrides the chosen theme with a fixed, maximum-clarity black/white
  palette.
- **Layout** — Auto (follows window width live) / Phone view / Web view. Only shown at
  desktop widths — a phone always gets the phone layout no matter what's saved.
- **First name** — synced with the same name shown on the **About Rob** tab.
- **Backup / restore** — exports everything (profile, route, checklist, notes, photo, saved
  applications) as one JSON file, and can restore it back on a new phone.
- **Use previous version** — if an update ever looks wrong, swap back to the version from
  before the last update, without touching any saved data.

## Personalizing it

Open the **About Rob** tab to set his name, contact details, role, education, background, nationality,
visa status, driving licence and certificates — everything saves to `localStorage`, so it's
private to whoever opens it on that device. It also shows his real work history timeline, which
is what the Apply tab's matching is built on, with a link straight through to the **Skills**
tab for what each of those roles proves and how to word it. Above it, a **Who you actually work
for** card carries the researched picture of his current employer — what the company is, what he
does there, and the venue-name caveat — because "an events company" and "an event design and
production company that supplies the V&A and the Tower of London" are the same job described two
ways, and only one of them gets read twice. His birth date is already known and baked in
(`DEFAULT_PROFILE.birthDate`), so there's no birth-date field to fill in — the Age shown is
computed live from it instead of a manually-typed value that would silently go stale. The
**Travel Route** tab lets the visa month-lengths, country order and travel start date be edited
directly, with the whole 5-year timeline recalculating live, a computed hard cut-off (the exact
date his age locks him out of lodging a fresh application), concrete guidance on making the most
of each country's scheme before then, an age-cap warning on any leg that would land him past a
typical visa age limit, and what the practical side of coming home looks like once the trip ends.
The **Kit** tab's Experience Log is the other ongoing one: a dated, optionally career-path-tagged
record of everything worked, anywhere. It isn't a diary the rest of the app ignores — every entry
is turned into keywords and matched by the Apply tab alongside everything built in, so the tool
gets better at pitching him with each thing he records, and the whole log copies out as CV
bullets in one tap when it's time to write the real thing.

## A note on the visa numbers

Working-holiday visa lengths depend on nationality, age and rules that change over time. The
defaults in `index.html` (`VISA_DEFAULTS`) reflect a UK passport as of `FACTS_LAST_VERIFIED` (see
the "what we checked, and when" disclosure on the Travel Route tab, which prints that date and
starts warning about its own age six months on) — they're a reasonable starting point, not legal
fact. Where a figure moves often enough that quoting it precisely would do more harm than good —
the Australian application charge, the voluntary National Insurance classes — the app deliberately
gives the shape of the decision and a link to the official page instead of a number to budget
from. The app links out to the official NZ, Australia and
Canada immigration sites. Always verify before booking anything around these dates. The same
goes for the Apply tab's certificate suggestions and named employers/platforms — real and
current as of when they were checked, but worth a quick verify before relying on any of them.
