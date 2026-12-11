# idiosync.site

GitHub Pages + Jekyll. Push to `main` = live in ~1 min. No local build needed.
Always `git pull` before starting — Shep edits and commits from his own machine.

Marketing site for **idiosync**, a Shopify email app. Same setup as
`therealheroesofecommerce.com` (`~/heroes-github`) — look there for the
pattern on anything this file doesn't cover yet.

## The product, and therefore the site

idiosync is **the most toned-down email app for Shopify** — no bells, no
whistles, nothing but the core functions you need to do email (Shep's
framing, 2026-10-13).

That pitch constrains the site, not just the copy. **A page that oversells
contradicts the product on sight.**

As of 2026-12-11 the homepage is **a two-column hero, a rule, and Shep's
letter**, ending in the beta box. It is not a marketing page — the feature cards, the not-list and
the pricing panel were all deleted, because the letter argues for an app you
leave as fast as you can and a page of cards to compare would be arguing
back. Anything you want to add has to beat *nothing*, which is a higher bar
than it sounds. Concretely, the homepage has:

- **a two-column hero** (2026-12-11, Shep's call): headline, sub and the
  install button on the left, `paper-plane.png` on the right at **a third
  of the width** — `2fr / 1fr`, and the third is the constraint that keeps
  the drawing a mark rather than a banner. Don't let it grow. Below 760px
  the hero stacks and the drawing goes back *above* the headline at half
  the measure, which is where it sat before the hero went two-up; a
  third-width plane under the button reads as a stray mark. It was one
  column with the plane left-justified at half the measure from 2026-10-13
  until 2026-12-11.
- white page, white header. `--bg` is #ffffff, not the app's grey, so
  nothing floats on a backdrop. The header carries no fill, only a rule on
  `.bar` — inside the wrap's gutter, so it starts and stops where the
  headline does. A rule on `.site-header` would run window-wide and read as
  a toolbar; that is the thing this page is avoiding.
- one accent (`--ink`, #303030) — there is no brand colour yet and the page
  does not need one
- **one text colour, site-wide** (Shep's call, 2026-10-14). #303030, with
  no muted grey anywhere. `--text-sub` and `--text-dim` are gone, not
  merely unused — the hero sub, the signoff and the footer were all lighter
  and are not now. Since 2026-10-24 this is literally true: the white
  inside the black header pill was the one exception, and the pill is
  gone, so #303030 is the only colour the site sets text in. If something
  needs to recede, it recedes by size or position, never by going grey.
- **a 1px rule between the hero and the letter** (2026-12-11, Shep's
  call) — `.hero-divider`, inside the wrap's gutter like the header's, so
  it starts and stops where the writing does. From 2026-10-14 until then
  the headline and the body were deliberately *one* block, because the
  hero sub was the letter's opening line; Shep's rewrite gives that line
  back to the letter ("We left the bells and the whistles at home"), so
  the join had nothing left to hold and the rule is honest. If the sub
  ever becomes the letter's first line again, the rule should go.
- one typeface: **Bryndan Write**, self-hosted. See "Type" below.
- nothing animated beyond hover transitions
- **exactly two things to click in the body** (2026-12-11): the
  "Install on Shopify" button in the hero, and the beta box under the
  letter. Both are the same ask twice over — once before you read, once
  after. A third is a thing to argue about, not a thing to add.
  **The install button has no destination.** It points at `#install`,
  which goes nowhere, because idiosync has no App Store listing yet. Shep
  asked for the button anyway on 2026-12-11, having removed every install
  link on 2026-10-24 for exactly that reason — so this is his reversal,
  not a regression, and the listing URL goes in when it exists.

Before adding anything to this site, ask whether the thing you're adding is
the kind of thing the product refuses to ship. If it is, don't.

## Hosting — live on the apex (2026-10-23)

The site is served from GitHub Pages at **https://idiosync.site**, the
apex. The temporary project URL,
`https://therhoe.github.io/idiosync-site/`, still answers and is not worth
removing.

**DNS is at Hostinger**, on its own nameservers (`atlas.dns-parking.com`,
`hyperion.dns-parking.com`) — the domain was never moved to another
registrar, only repointed. The zone is:

- `@` → GitHub's four apex A records, `185.199.108.153` through
  `185.199.111.153`. All four; one is a single point of failure.
- `www` → CNAME to `therhoe.github.io` (not to the apex, and never to a
  path — a CNAME points at a host). Pages 301s `www` to the apex itself.
- nothing else. No MX, no TXT, no CAA. Hostinger's own parking records —
  an `@` A record at `2.57.91.91` and a `www` CNAME to the apex — were
  deleted, not left alongside; a leftover `@` A record would have split
  traffic between Hostinger and GitHub at random.

Zone TTL is 600s, so a DNS change here shows up in about ten minutes.

**Don't press "Reset to Hostinger defaults"** in hPanel's DNS editor, and
if `idiosync.site` ever appears under hPanel → Websites, disconnect it —
a website connection can silently re-add the parking records over these.

**`CNAME` is back** (committed by GitHub itself, `6f95b37`, when the custom
domain was saved in Settings → Pages). It contains `idiosync.site`.
Deleting it hands the site back to the project URL and breaks every link
anyone has.

**Paths in the HTML are still relative** (`assets/...`, `logo.png`, `./`).
On the apex a leading `/` would now work, so this is no longer load-bearing
— but relative paths are what keep the project URL working as a fallback,
and there's no reason to churn them.

`canonical` in both HTML files, `url:` in `_config.yml` and the sitemap
line in `robots.txt` all point at the apex, and now match reality.

## Type

The site is set in **Bryndan Write** (Shep's pick, 2026-10-13),
self-hosted at `assets/fonts/bryndan-write.woff2`. It replaced the system
stack the scaffold shipped with.

**One exception, as of 2026-10-23:** the calculator panels on
`pricing.html` are in a system sans. See the Pricing section for why and
for where exactly the boundary sits. Everything else — every page, all
the chrome, both other pages entirely — is Bryndan.

**Where it came from.** A freeware TrueType upload on FontSpace
(`bryndan-write-font-f25017`), uploaded 2016 by a pseudonymous account
("123467", elsewhere "Brynda1231 Industries"). Not on Google Fonts and not
on any CDN, which is why it is self-hosted.

**The license is unresolved, and that was a decision, not an oversight.**
The page says "Freeware" and nothing more; the bundled `info.txt` says the
same. On FontSpace that word alone grants nothing specific — other fonts
there carry "Freeware, Non-Commercial". A commercial-use question on the
page went unanswered for six years. Mirror sites contradict each other
(free for commercial / public domain / designer unknown) and the embedded
copyright is `Copyright (c) 2016, root`, the FontForge default nobody
filled in.

Shep's call, 2026-10-13: ship it, on the read that it is a hobbyist font
nobody has claimed in ten years. **Don't quietly re-open this.** If a claim
ever arrives, the swap is one `@font-face` and one `--font` line, and
Shantell Sans (Google Fonts, OFL) is the closest match — upright marker
print, same rounded monolinear feel, and it has real weights.

**It had holes, and they are patched at build time.** The shipped TTF has
no curly quotes, no em dash and no ellipsis — all three are throughout
Shep's letter, so every apostrophe would have fallen back to system sans
mid-word. `.claude/scripts/build-bryndan-woff2.py` fixes that and is the
only way this file should be regenerated:

- U+2019 → the existing `quotesingle`; U+201C/U+201D → `quotedbl`
- U+2014 → the `hyphen` outline stretched 2.2× on x (a composite can't
  scale that far — F2Dot14 tops out just under 2)
- U+2026 → a composite of three `period` glyphs
- then subset to Latin-1 + punctuation, which is what takes it from 167KB
  to 23KB. The face also carries Greek, Cyrillic, Hiragana and Katakana
  this site will never set.

The source TTF and its license file are kept beside the script. Needs
`fonttools` + `brotli`.

**One weight, no italic.** Nothing may set `font-weight` above 500 — a
heavier request gets drawn by smearing the outline sideways, which on a
drawn face looks like a printing fault. `body` sets
`font-synthesis-weight: none` so it degrades to regular instead of faking
it. The h1 is 400 and leans on scale for hierarchy. **If the page ever
needs real emphasis, it needs a second font file, not a bolder number.**

**It is wide** — wider than the system stack this page was built against.
That broke the header on narrow phones — mark + wordmark + the install
pill overflowed and pushed the page sideways — and the `max-width: 420px`
block that shrinks the brand to fit is what's left of that fight. The pill
came off on 2026-10-24, so the row is roomy now (it fits at 320px with
about 32px to spare), but the face is still wide: **check the header at
~320px after any header change**, and measure rather than eyeball it.

## Status (2026-10-13)

The copy is Shep's now. The scaffold's draft marketing copy is gone.

- **The letter is the page.** Rewritten by Shep 2026-12-11. It now opens
  on "We left the bells and the whistles at home" — the line that used to
  be the hero sub — and runs to "Cheers." Two changes of substance from
  the 2026-10-14 version: the "no AI" paragraph is gone, replaced by the
  BFCM one that says there *is* AI and why ("easier than editing HTML and
  better than a visual builder"), and the bicycle line now names idiosync
  instead of "this". Shep's, kept verbatim apart from the typo fixes
  listed under Style. Don't tighten it, don't break it into sections,
  don't pull a line out as a pull-quote. The voice is the pitch.
  The 2026-10-14 letter is in git at `0094bbf`.
- **Headline and sub are Shep's**, replaced 2026-12-11: "idiosync is a
  lean email marketing machine" / "No external app, no convoluted
  pricing, no bolt-on services, no need for an idiosync 'expert' to tell
  you what a flow is, just a good app to get good work done." He sent
  both with "Idiosync" capitalised; lowercased per the brand rule, and
  the headline's trailing full stop was dropped because no headline on
  this site carries one. The previous pair — "An under-complicated email
  service" / "We left the bells and the whistles at home" — was his too,
  from 2026-10-13; the sub of it survives as the letter's first line.
- **Pricing is on its own page, not the homepage** (2026-10-23). The old
  placeholder panel went with the cards and did not come back; what came
  back instead is a real calculator on `pricing.html`. The letter still
  doesn't name a price and the homepage still doesn't ask — that was the
  point of deleting the panel, and it survives.
- **There is one install link, and it still goes nowhere** (2026-12-11,
  Shep's call). On 2026-10-24 all five were removed — the header pill on
  all three pages, the text link under the letter, the one under the
  pricing total — because every one pointed at `#install`, a dead anchor,
  and the app has no App Store listing URL. Shep asked for the button
  back in the hero on 2026-12-11 and it still points at `#install`. That
  is a knowing trade, not an oversight: **someone who clicks it gets
  nothing.** Put the real listing URL in the moment there is one. The
  header pill did *not* come back, and neither did the pricing-page link.
- **Two images, both line art.** `paper-plane.png` (hero, 1200px wide) and
  `logo.png` — black strokes on transparency, trimmed to the artwork. Any
  future art has to be transparent line work or it needs its own handling.
- **Logo is in.** `logo.png` (486×240, the plane without its trail) sits in
  `a.brand` at 24px tall, **with the wordmark text kept beside it** — the
  mark carries no lettering, so an image alone would take the product's
  name off the page. Sized by height to sit with the type; the heroes site
  sizes its mark by width because that one *is* the lettering. `favicon.png`
  is the same mark, centred on a 180px square with 10% padding.
- **The one filled button is the hero's install button** (2026-12-11).
  That allowance belonged to the black header pill until 2026-10-24 and
  went unspent after it; `.btn-install` spends it now. There is exactly
  one — if a second filled button turns up anywhere on the site, one of
  them is wrong, and the beta box is not it. See the beta box section.
- **The plane appears twice** — header mark and hero drawing, the same
  artwork with and without the dashed trail. Deliberate for now; if it
  starts reading as a repeat, the hero drawing is the one to cut, not the
  mark.
- **Privacy policy is in** (2026-12-11). `privacy.html`, served at
  `https://idiosync.site/privacy`, which is **the URL the Shopify App Store
  listing links** — keep it working. Its text is copied from the app's own
  policy (`app/routes/privacy.tsx` in the app repo, also served at `/privacy`
  on the app's address); section 10, "This website" (GitHub Pages, no
  cookies or analytics, the beta box's Google Sheet), exists only here. A
  change to what the app collects is a change to both copies. The footer's
  "Privacy" link on every page points at it (it used to point at
  `/privacy-policy.html`, which never existed).

## Pages

- `index.html` — homepage. Inline `<style>` with the token block at the
  top. Sections: hero (headline, sub, install button, drawing), the
  `.hero-divider` rule, the letter, the beta box, footer.
- `templates.html` — "A little inspo" (2026-10-14). **Unlisted since
  2026-12-11** — see below. Six example emails, each with a *Copy prompt*
  button. The **file name stays `templates.html`** even though the page is
  no longer called that — the URL is accurate either way and renaming it
  would break the link the day anyone shares it.
- `pricing.html` — "One-size-fits-noone" (2026-10-23). The credit
  calculator, rebuilt from the one in the Shopify app. See below.
- `privacy.html` — the privacy policy (2026-12-11). See Status. Set in
  `--font-ui` like the calculator: dense reference text that needs bold
  labels, which Bryndan's one weight cannot give it.
- `templates/*.html` — the six emails themselves, one file each. **No
  front matter, on purpose**: a file without it is a Jekyll static file,
  copied verbatim. Add front matter and Liquid eats every `{{ variable }}`
  in the email.

The letter runs at a 62ch measure in `.letter` and is set a notch larger
than body copy — this is reading, not scanning. Shep's one-line beats
("Together.") are their own `<p>`, not `<br>`s, so they keep their air on a
phone.

## The beta box

Added 2026-10-23, Shep's call. **Moved into the flow on 2026-12-11**:
it is now the last thing on the homepage, under the letter — "I wanna be a
beta tester" and an email field, as the page's closing ask. That is where
the ask belongs: you read the argument, and then you are asked.

It used to be a panel fixed to the top right, one header-padding below the
header rule, that stayed put as the letter scrolled past. Moving it
retired three things with it — the `.beta-rail` fixed wrapper, the 920px
collapse to "beta tester?" and a chevron, and the measured 150px closed
width — along with the toggle button and its script. All of it is in git
at `0094bbf` if the floating version is ever wanted back.

**`--header-h` is still 73px** — 14 + a 44px row + 14 + the 1px rule —
and `.site-header .bar` still carries `min-height: var(--header-h)` on all
three pages: **the bar IS the token, by definition, at every width.** That
floor existed to stop the header collapsing to the wordmark (~61px) when
the install pill came off and dragging the pinned beta box up with it. The
box is no longer pinned to anything, so the floor is now just an even
header — worth keeping, but no longer load-bearing. `--beta-top` is gone.

**It is still not a filled button, deliberately.** The hero's "Install on
Shopify" is the site's one filled thing as of 2026-12-11; a second one
here would have the page asking twice, loudly, and the box is the quieter
of the two asks on purpose. White box, hairline border, underlined Send.
If this ever changes it is Shep's call, not a tidy-up.

**Capped at 420px wide**, not the letter's full 62ch measure — an email
field a paragraph wide looks like a form, and this is one question. It
runs full width below that.

**Signups go to a Google Sheet**, through an Apps Script web app (Shep's
call, 2026-10-23, after weighing Formspree — free tier caps at 50/month
and the list would live on someone else's server). The script is
`.claude/scripts/beta-signups.gs`; that file is the source of record and
carries the setup steps in its header, but **the copy that runs lives in
Google**, so editing the file here changes nothing until it is pasted in
and redeployed as a new version. A plain Save in the Apps Script editor
does not update what the deployed URL serves — that is the most common
way this looks broken when it isn't.

**It is live and collecting** (2026-10-23). `BETA_ENDPOINT` in
`index.html` holds the deployed `/exec` URL; a signup appends a row and
the page says so. Emptying the constant falls back to opening the
visitor's mail client, which works and collects nothing.

**Getting there took a detour worth recording.** The deployment read
"Who has access: Anyone" and still returned 403 Access Denied to every
anonymous request, because the Workspace domain
(therealheroesofecommerce.com, Google MX) blocks public access above the
script's own setting — nothing inside Apps Script can override it. If this
ever returns, the symptom is a 403 with `<title>Access Denied</title>` on
a plain GET of the `/exec` URL, and the fix is in the Workspace admin
console under Drive and Docs → Sharing settings, not in the script. The
fallback, if that is ever locked down again, is to own the script from a
personal Google account instead.

**The POST sends `Content-Type: text/plain` and that is deliberate.** It
is JSON in the body, and the Apps Script parses it itself. A real
`application/json` header makes the browser send a CORS preflight, Apps
Script does not answer `OPTIONS`, and the request dies before the data
leaves. Don't "fix" the header.

**Failure is visible, not swallowed.** If the post fails — Google down, a
redeploy in progress, the URL archived — the box says so and offers a
mailto link rather than claiming success. The typed address is kept so
nobody retypes it. Worth preserving: the tempting shortcut here is
`mode: 'no-cors'`, which makes every response opaque and so makes every
failure look like a success.

**The endpoint is public and there is a honeypot because of it.** A static
page cannot hold a secret, so anyone who views source can post to the
sheet. The form carries a hidden, un-tabbable `company` field; anything
that fills it gets the success message and is silently dropped. The script
also shape-checks the address and dedupes case-insensitively. If it ever
does get flooded, archive the deployment and deploy a fresh URL.

**The homepage only.** Neither `pricing.html` nor `templates.html` has
the box. That mattered more when it floated on one page and not the
others; now it is simply a section the homepage has. Adding it elsewhere
means copying the CSS, the markup and the script into that file.

## A little inspo

**Unlisted since 2026-12-11** (Shep's call). The page still answers at
`/templates.html` — nothing is deleted — but no link on the site points at
it, it carries `<meta name="robots" content="noindex, follow">`, and its
front matter sets `sitemap: false` so `jekyll-sitemap` leaves it out. The
two nav links (`index.html`, `pricing.html`) and the footer link on
`index.html` are what came out; put them back to bring it out of hiding.
Everything below still describes the page as built.

The second page (2026-10-14). Shep's plan: the app makes you paste in your
own HTML, so the site shows you six emails worth copying and hands you a
prompt that gets you one.

**The name and the body copy are Shep's**, replaced 2026-10-14. Nav link
"A little inspo", h1 "A little inspiration never hurts...", and the
paragraph running from "These templates cover the most common email
layouts" to "by the truckload". Kept verbatim; the only edit was
"Idiosync" → "idiosync" per the brand rule. The three-period "never
hurts..." is his and matches the "Yeah... that." precedent in the letter,
so it is not an ellipsis waiting to be fixed. It is one paragraph because
that is how he wrote it — the beats ("Or best. Or both.") hold up inside
the block.

The working title through the build was "Fun with templates"; it survives
in git history and nowhere else.

**Why this doesn't contradict the product.** It is documentation, not a
feature — it removes the hurdle the app deliberately keeps, rather than
adding a whistle. That reading holds at **six, flat: no filters, no
categories, no counts, no "more coming soon", no tiers.** Add any one of
those and it becomes the template library the product is supposed to not
have. The name is Shep's and the jokiness fits the letter's voice.

**Copy prompt copies instructions *plus* the template's entire HTML.**
Decided 2026-10-14, Claude's recommendation, Shep's call. Prose alone —
"single column, cream, big serif headline" — gets the user their AI's guess
at an email, not the one they clicked, and the gallery's whole promise is
*that* email. It also splits the work correctly: email HTML (nested tables,
inline styles, Outlook quirks) is what an AI is worst at from scratch, and
rewriting copy is what it is best at. So the clipboard carries working
markup and asks the AI to change only words, colours and images.

The prompt text lives in `buildPrompt()` in `templates.html`. The three
things it forbids are the three an AI "improves" unasked: tables → divs,
inline styles → a `<style>` block, and tidying up merge variables it
doesn't recognise. Each breaks the email somewhere between Outlook and send
time. It also tells the AI to ask what the email is for before writing.

**Thumbnails are the real emails in scaled-down iframes, not screenshots.**
So a template can never drift from its picture, and there are no image
assets to maintain. The cost is that the scale factor has to be measured
(`setScale()`, plus a `ResizeObserver`), because it depends on the column
width `auto-fill` lands on. Clicking one opens the same file full size in a
`<dialog>`.

**The variables are placeholders and MUST be swapped before launch.**
`{{ first_name }}`, `{{ shop_name }}`, `{{ unsubscribe_url }}`,
`{{ view_in_browser_url }}` are stand-ins — idiosync's real merge syntax
wasn't to hand when this was built (Shep: "i can find later"). They are in
all six files and named in the prompt text. `grep -rn "{{" templates/
templates.html` finds every one. **Shipping these as-is means every email a
user pastes back renders literal braces**, so this is a launch blocker, not
a nicety. The unsubscribe variable is also what a Shopify listing review
will look for.

**Copying is verified up to the clipboard handoff, not through it.** The
fetch and the prompt build were confirmed in the preview (3,446 chars of
HTML → a 4,400 char prompt, variables intact), but both
`navigator.clipboard.writeText` and the `execCommand` fallback need a
focused document, and the preview pane never has focus. Click a button in a
real browser once before trusting it. There are two routes (`toClipboard()`
falls back to `legacyCopy()`) because the async API refuses on a secure
context, a stale gesture *and* an unfocused document, all as
`NotAllowedError`. Neither works over `file://` — `fetch` is blocked there
too, so this page needs the preview server, unlike `index.html`.

**The emails are not set in Bryndan.** They use Georgia and Helvetica
stacks, because an email client can't load a self-hosted webfont and these
are templates for other people's brands, not for idiosync. The site chrome
around them is Bryndan as usual.

**Chrome styles are duplicated across `index.html`, `templates.html`,
`pricing.html` and `privacy.html`** — tokens, header, footer, the narrow-header fixes. A
Jekyll layout is the right fix and the Jekyll section already says so, but
the local preview server doesn't run Jekyll, so a layout can't be
eyeballed before it ships. Do that refactor when there's a way to verify
it; until then, **a change to the header or the tokens has to be made in
all three files.** See "The header, now that there are four things in it"
below.

**The homepage header carries nav links** (2026-10-14, Shep's call), plain
underlined text rather than pills. They were added beside the install pill
and outlived it: since 2026-10-24 they are the only things in the header
besides the wordmark. They drop out together below 340px, and the footer
carries them on every page, which is what keeps the site reachable on a
phone.

## Pricing

`pricing.html`, added 2026-10-23 at Shep's request, rebuilt from the
pricing screen in the Shopify app so the two agree on sight.

**Why this doesn't contradict "no pricing anywhere".** That rule was about
the homepage: the panel that got deleted was a placeholder with no number
behind it, sitting on a page whose argument is "leave as fast as you can",
and it was arguing back. This is a real number on its own page, found by
someone who went looking for it. The homepage still names no price.

**The headline is Shep's: "One-size-fits-noone".** He finds it funny and
it is kept exactly as he spelled it. Standard English would be "no one",
two words; per the Style rule this is a creative spelling, so it is
flagged here and left verbatim rather than quietly corrected. The joke
also does real work — it is the pay-as-you-go argument in four words.

**The paragraph under it is Claude's placeholder and should be replaced.**
Everything else on this site is in Shep's voice and this is the one block
that isn't. It says the plain facts (no subscription, no plan to outgrow,
rate drops as you buy more) and nothing more, deliberately, so there is
less to unpick when his version arrives.

**The pricing is graduated, not flat.** 25,000 emails is 10,000 at $5 plus
15,000 at $4 = **$110**, not 25,000 at $4 = $100. This is the one thing to
get right in the calculator: the flat reading is the intuitive one and it
is wrong. The page says so in the app's own words — "Lower rates apply
only to credits in each band of this purchase."

The bands, as of 2026-10-23:

| band | rate |
| --- | --- |
| First 10,000 | $5 / 1,000 |
| Next 40,000 | $4 / 1,000 |
| Above 50,000 | $3 / 1,000 |

Sold in 1,000-email increments, 1,000 minimum, 300,000 maximum per
purchase. Below the minimum or above the cap, the field snaps on blur;
a non-multiple of 1,000 rounds to the nearest.

**The rates live in two places and both have to change together**: the
`BANDS` array in the inline script, and the hand-written Pricing guide
table in the markup. The table is typed out rather than generated because
three static rows are easier to read in the source than a loop that
produces them; the cost of that is this note. There are comments on both.

**The amount field is `type="text"`, not `type="number"`**, so the resting
value can show "25,000" the way the app's does — a number input refuses a
thousands separator. `inputmode="numeric"` still gets the number pad on a
phone, and the min/max/step are enforced in `snap()`. The field reformats
on blur, not on every keystroke: snapping as you type rewrites "2" into
"1,000" before you reach the 5.

**Verbatim from the app**, and worth keeping that way so the site and the
app don't drift: "Credits are sold in 1,000-email increments, up to
300,000 per purchase", "Lower rates apply only to credits in each band of
this purchase", "USD, before any applicable tax", and the three rows of
the pricing guide.

**The calculator is NOT set in Bryndan** (Shep's call, 2026-10-23: "since
we are mathing on this, lets make the font less fun"). Everything inside
the two panels — headings, labels, figures — is in
`--font-ui`, the machine's own UI sans. A drawn face is right for a
letter and wrong for a column of prices: it is wide, it has one weight,
and its digits are not tabular, so figures in a list don't line up under
each other. The panels set `font-variant-numeric: tabular-nums` for the
same reason.

**The split is panel / not-panel**, and that is the whole rule. The
headline, the paragraph and the site chrome stay in Bryndan, so the page
still sounds like the rest of the site; the calculator reads like the app
it mirrors. Don't let the boundary drift — a Bryndan heading sitting over
system-sans figures looks like two pages stitched together.

**No webfont was added for this.** `--font-ui` is a plain system stack,
which costs nothing to load and keeps the site's zero-external-requests
property. Self-hosting Open Sans would pin the look across machines at
the cost of another font file; judged not worth it, but that is the move
if the rendering differences ever matter.

**No checkout, and since 2026-10-24 no install link either.** The app's
screen has a disabled "Purchases are not enabled yet" button; the pricing
page used to answer with a text link to `#install` under the total. That
link went with the rest of them — the app is not listed, so it promised
something nothing could deliver. The total is now the last thing in the
panel, which is honest: buying happens in Shopify, when there is a Shopify
listing to buy it from.

## The header, now that there are two things in it

Mark and "Pricing". The install pill was the fourth thing and came off on
2026-10-24; "A little inspo" was the third and came off on 2026-12-11 when
that page was unlisted. The install button lives in the hero now, not
here — don't put a pill back in this row to match it.

Bryndan is wide and this used to be the row where that cost something. The
links still drop out below 340px, but with one link left that rule is
purely a safety net for the narrowest screens and for a reader running a
larger base font — measured with the real face, mark + wordmark +
"Pricing" fit at 320px with room to spare. The footer carries the link
either way.

**Anything that joins this row needs re-measuring at 320px, not
eyeballing it.** The row looks roomy now; it was not roomy with four
things in it, and that is one change away.

That breakpoint and the whole chrome block are duplicated in **three**
files: `index.html`, `templates.html`, `pricing.html`. A Jekyll layout is
still the right fix and still can't be eyeballed on the static preview
server. Until then, a change to the header or the tokens is a change to
three files.

## Link previews (2026-10-24)

All three pages had a `<title>` and a meta description and nothing else, so
a pasted link came out as grey text with no image — X showed none at all.
Every page now carries a full Open Graph + Twitter block, inserted right
after `canonical`.

- **`og:title` / `og:description` mirror the page's own `<title>` and meta
  description, word for word.** They are duplicated on purpose rather than
  written fresh: two descriptions of the same page drift. Change one,
  change the other.
- **URLs in the block are absolute** (`https://idiosync.site/...`) — the
  opposite of the rule for everything else on the page. A scraper has no
  base to resolve a relative path against. Now correct, since the apex is
  live; on the old project URL these would have pointed at a 404.
- **One card for the whole site**: `assets/social-card.png`, 1200×630,
  drawn by `.claude/scripts/build-social-card.py` (needs `pillow`). White
  ground, the hero plane bottom-right, the mark and wordmark top-left, and
  Shep's headline set in the source Bryndan TTF — the page's own furniture,
  one ink, nothing added. A card with a gradient or a badge on it would be
  the page selling harder in the one place it does not control, which is
  the mistake the homepage already deleted once.
- The plane is **small and low in the card on purpose** — its dashed trail
  climbs up and left out of the nose and lands in the headline at any
  larger size. Re-render and look at the PNG after touching either.
- **The card carries the headline, so it goes stale when the headline
  changes.** Re-run the script and look at the PNG; it asserts that the
  wrapped headline does not run into the plane, so a longer one will trip
  the build rather than ship a collision. The three `og:image:alt` lines
  quote the headline too — all three pages, change one, change all three.
- PNG, composited onto opaque white, not the transparent `paper-plane.png`
  and not SVG: scrapers don't render SVG, and X in dark mode would draw the
  black strokes on near-black.
- Per-page cards were considered and skipped — three images to keep in sync
  for a thumbnail nobody studies.

## Design tokens

Lifted from the app UI (`~/idio UI/index.html`) so the site and the app read
as one thing: Shopify-adjacent greys, #303030 ink. The shadow and
status-colour tokens went unused when the cards and the pricing panel were
deleted, and were removed with them — pull them back off the app UI if
something ever needs them again.

**This site is light only. The page is white, everywhere, on every
machine.** (Shep's call, 2026-10-13 — stated twice; the scaffold shipped
the app's dark half with the tokens and it was wrong.) There is one `:root`
block, `<meta name="color-scheme" content="light">`, and no
`prefers-color-scheme` anywhere. Same as the heroes site.

Do not reintroduce a dark theme. The drawings are black line art on
transparency and only read on white — a dark theme needs new artwork
before it needs CSS.

## Jekyll

- `_config.yml` — `jekyll-sitemap` + `jekyll-seo-tag`. No collections yet.
- `jekyll-seo-tag` is installed but **not called**: `index.html` writes its
  own `<title>`, description and canonical. If a second page type shows up,
  a layout with `{% seo %}` is the better move — that's what the heroes site
  does for its newsletter collection.
- `index.html` and `templates.html` carry empty front matter (`---` /
  `---`) so Jekyll processes them. Keep it, even with no Liquid in the
  file — drop it and the file ships unprocessed. The opposite is true of
  `templates/*.html`: those must NOT have front matter, or Liquid eats the
  `{{ variable }}` tags in the emails.
- `CNAME` → `idiosync.site` (apex). DNS has to point at GitHub's A records
  and the domain has to be set in repo Settings → Pages; the file alone is
  not enough.
- `robots.txt` points the sitemap at `https://idiosync.site/sitemap.xml`,
  generated by `jekyll-sitemap`.

## Local preview

`.claude/launch.json` runs `python -m http.server 8124` (8123 is the heroes
site, so both can run at once). That serves raw files — it does **not** run
Jekyll, so Liquid tags render as literal text. Fine while the site is static
HTML; once there are layouts or collections, use `bundle exec jekyll serve`
instead.

## Style

Normal capitalization throughout — nav items, buttons, headings
("Blasts", "A little inspo"). Same call as the heroes marketing pages.
Sentence case for body copy. The brand name is lowercase **idiosync**,
always, including at the start of a sentence.

Shep writes with auto-capitalizing tools and pastes copy in
inconsistently — normalizing pasted copy to the destination page's pattern
is Claude's job, every time.

**Typos in Shep's copy**: fix a missing word or a mis-capitalization that
breaks the meaning. Do NOT "fix" grammatical quirks that could be
deliberate, or creative spellings — when in doubt, keep it verbatim and
flag it instead.

What that meant for the current letter and hero (2026-12-11), as a worked
example.

Fixed: "Idiosync" → "idiosync" four times (headline, sub, bicycle line,
"Our hope with idiosync") per the brand rule; "behemouth" → "behemoth",
plus the full stop missing at the end of that same sentence; the double
space in "get  good work done"; and the trailing full stop on the
headline, because no headline on this site carries one. Straight quotes
and apostrophes were curled to match the page.

Left alone, deliberately: "barebones"; "It's a solid set up" as three
words; "We know that it is not for everyone" rather than the tighter
"it's not for everyone"; and both three-period beats, "Yeah... that." and
"(what a time to test out a new platform...whew)" — the second with no
space after the periods, exactly as he typed it. Those match the
"Yeah... that." precedent from the 2026-10-14 letter and are his voice,
not an ellipsis waiting to be fixed.

Note that the 2026-10-14 letter's flagged line is gone: "It's kinda like
the legacy software are a line of luxury cars" is now "Think of it like
the legacy apps are a line of luxury cars", which Shep rewrote himself.
It was flagged for the number disagreement and never changed here; his
rewrite settled it.

The 2026-10-14 letter's own fix list is in git history at `0094bbf`, and
the 2026-10-13 one at `efde2c3`, if either copy ever needs restoring.
