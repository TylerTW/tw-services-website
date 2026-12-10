# T.W Services company website: notes for Claude

Read this file at the start of every session. Keep it current: whenever a decision changes or a feature ships, update the relevant section in the same change.

## Who this is for

The owner of T.W Services, a small structural steel fabrication and erection company (Central US time). The owner is not a programmer. Explain choices in plain language, keep the site simple, and never assume he can debug code. He approves what goes live.

## What this site is (owner, 2026-11-22)

- A **public company website** for customers (GCs, owners, architects): who T.W Services is, what it does, past projects, and how to get in touch.
- **No logins and no database.** Plain pages only, so it costs almost nothing to run and holds nothing sensitive.
- **Completely separate** from the internal shop/bids/billing app (repository `TylerTW/Shop`, site `twsteel-shop`). Never share code, data, logins or links to internal pages between them.
- Starting point: a draft the owner made on Wix. Use it as a guide for pages, wording and layout; build our own design (don't copy Wix's template).
- **Domain and DNS come later**, after the site is built. Until then it runs on a `*.netlify.app` address.

## Owner decisions (2026-11-22)

- **Pages (6):** Home, General Contractors, Fabrication for Fabricators, About, Projects (photo gallery), Contact. **Residential & Small Jobs removed** (owner, 2026-12-04: "nothing there"); its address redirects to the home page (`netlify.toml`). The home page cards for Residential, Individual & Small Jobs and Consulting went with it, as did those choices on the contact form.
- **Wording:** from the Wix draft (tyler0069.wixsite.com/twfabs), spelling and grammar cleaned up, meaning unchanged. Company facts from it: 1701 CR 3405, Liberty Hill, TX 78642; 512-966-5999; serving Central Texas; started in a 3,000 sq ft shop with a crew of 2, now 24,000 sq ft after 20 years.
- **No email address anywhere on the site** (owner, 2026-11-22, to keep it away from spam harvesters). The top bar and footer say "Send us a message" and link to the contact form. Messages from the form are emailed to the owner's own address, which is set **only in Netlify** (Forms > Notifications), never in the code or these notes. bids@twfabs.com is not a real mailbox; don't use it.
- **Photos:** only the owner's own originals. Don't use the Wix copies, and never use manufacturer/eBay/stock machine pictures.
- **Home headline (owner, 2026-12-04):** "Turnkey Structural Steel Packages"; the line under it ends "our own crews erect it, not a subcontractor we don't control."
- **Project names (owner, 2026-12-04):** Littlefield Building monument stair; Wedding event center in Liberty Hill; Dell Diamond; Architectural trusses; Oracle leaf section 1; Wedding event center 2.
- **Wording questions settled (owner, 2026-12-04):** keep the site as written: "0 injuries" left out, "combined century of experience" kept, press brake 3/16" kept.
- Logo: the same T.W Services logo files as the shop app (owner's own artwork).
- **First push straight to `main`** (notes file only) was approved once, to create the branch. Everything after goes through pull requests.

## How the site is laid out

- `site/` is everything that gets published (`netlify.toml`: publish `site`, no build command). This notes file is outside it on purpose, so it is never public.
- One folder per page with an `index.html` (clean addresses like `/about/`): `/`, `/general-contractors/`, `/fabricators/`, `/projects/`, `/about/`, `/contact/`, plus `/thanks/` (after the form is sent) and `404.html`.
- `site/assets/style.css` is the only stylesheet. **No JavaScript at all**: the phone menu is a `<details>` element; there are two menus (desktop row and phone dropdown) in each page's header. The header and footer are copied into every page, so a change to them must be made in all 8 files.
- Logo files in `site/assets/img/` are copies of the shop app's (`logo-mark.png` in the header, `logo-dark.png` in the footer).
- Photos are in `site/assets/photos/`: each one twice, `name.jpg` (1400 px) and `name-sm.jpg` (700 px, for phones), JPEG, location data stripped. Pages use `<img class="photo" srcset=...>` with alt text; Projects tiles link to the full size. The home hero background is `dell-diamond-frame.jpg` (set in `style.css`). The `.photo-slot` placeholder style is still in the CSS for future spots.
- Where each photo is (matched to the owner's own photo names, 2026-12-04): Home = roof-joists-erection ("Steel erection on a commercial job"); General Contractors = shop-beams ("Fabricated steel in the shop"), ironworker-dell-diamond ("Ironworker on top of a steel frame"), architectural-screen ("Custom steel designs"); About = shop-overhead-crane ("The shop, inside or out"), crew-interior-fitout ("Hanging yoga studio"; owner OK with it there); Projects = littlefield-monument-stair, wedding-center-trusses ("Event Center"), dell-diamond-frame, architectural-trusses (galvanized frame, "Steel erection"), oracle-leaf-section-1, wedding-center-arch. bank-pergola ("bank pergola 2") is on file but not used (owner doesn't want it added).
- **Wider on a computer (owner, 2026-12-04, like the shop app):** at 1000 px and wider, pages are up to 1280 px (the `@media (min-width: 1000px)` block at the end of `style.css`); phones and tablets unchanged.
- The stylesheet link carries a version (`style.css?v=DATE`). **Change the date in all 8 pages whenever `style.css` changes**, so browsers fetch the new one. Only photos and logo files are cached for a day.
- **Email signature logo (owner, 2026-12-10):** `site/assets/email/tw-signature-logo.png` (logo on white, 344x198, shown at 172x99) is loaded by the company's Outlook signatures from `https://twfabs.com/assets/email/tw-signature-logo.png`. **Never rename, move or delete it**: every email already sent would show a broken picture. The old signatures loaded their pictures from the signature maker's site (emailsignatures.rankgaze.com), which stopped serving them. The signature HTML itself is not kept in this repo.
- `netlify.toml` sets safety headers (a Content Security Policy that allows no scripts and only our own files). If a script, map embed or outside font is ever added, the policy must be updated or it will be blocked.

## Contact form (checked against Netlify docs 2026-11-22)

- Netlify Forms: `<form name="contact" data-netlify="true" netlify-honeypot="company-website" action="/thanks/">`. **Free and unlimited on credit-based plans.** Spam filtered by Akismet plus our hidden honeypot field.
- Form detection: Manage > Forms > Settings > "Find forms on your pages" (on since 2026-11-22). Netlify's docs still call it "Enable form detection". It only scans at publish time.
- Email notification to the owner's address (set in Netlify only, never in the code): Forms > Notifications. An address outside the Netlify team gets one confirmation email that must be clicked first (or, if that isn't offered yet, the address must be a team member). The `email` field becomes the Reply-to, so replying answers the customer.
- The email subject line is set by the owner in Netlify (Forms > Notifications). Don't add a hidden `subject` field to the form: per Netlify's docs it would override his.
- Fields: name*, company, email*, phone, what do you need (service list), project location, message*. No file uploads (plans are sent by email instead).

## Still to do (owner)

- Netlify: form detection is **on** (owner, 2026-11-22; new UI: Manage > Forms > Settings > "Find forms on your pages"). **Done 2026-11-22:** email notification to the owner's own address (not written here), any form, his own subject line.
- Netlify's new dashboard has its own AI agent ("Ask for a change" box, Publish button, "Add a contact form" suggestions). Owner should not use them: changes go through GitHub pull requests only.
- **Public since 2026-12-04** (owner's go-ahead; set through the Netlify connector: team login now required only for previews, not production).

- **Email signatures (owner, 2026-12-10):** rebuilt in one batch for Tyler Clarke, David Weigert, Steven Tomlinson, Amy Weigert, Stacye Dean and the Accounting Department (same simple layout, logo from `/assets/email/`). Owner confirmed the address is **1701 CR 3405** (the old signatures' 7101 FM 3405 was wrong) and each person keeps the phone numbers from their old signature (there is no real office line; they are mostly personal phones). Signature files are handed to the owner, not kept in this repo.

## Domain (owner, 2026-12-04)

- Domain **twfabs.com**, registered and DNS at **DreamHost** ("Shared Unlimited" hosting plan; an old WordPress site was hosted there and goes offline with DNS Only, files kept). Email is **Microsoft 365** (MX `twfabs-com.mail.protection.outlook.com`, autodiscover CNAME, MS= and SPF TXT, _dmarc) plus Resend sending records on `updates`. The owner's email is on this domain: **never touch MX/TXT records, never move nameservers to Netlify, never cancel the DreamHost plan** (DreamHost says email stays with "DNS Only" while the plan is active).
- Netlify project `tw-services-website` (site id `fcd81775-0b61-43f6-939d-338c095d9e8c`). **Primary domain: `twfabs.com`** (as the owner added it; Netlify sends `www.twfabs.com` to it). Netlify's domain settings can't be changed through the Netlify connector; the owner does them in the UI.
- DreamHost steps (from help.dreamhost.com): remove DreamHost's SSL certificate (Manage Websites > 3 dots > SSL Security > Security > Manage > Remove Certificate), then **Set to DNS Only** (Manage > Settings > Non-Hosting Options; removes only DreamHost's @, www, ssh, ftp A records; files kept), then add custom records: **A, host blank -> 75.2.60.5** and **CNAME, host www -> tw-services-website.netlify.app**.

## Tech

- Hosting: Netlify, its own project on the owner's existing **Pro** team. Production deploy = 15 credits; deploy previews are free.
- Plain HTML and CSS, as few tools as possible, so any developer can pick it up later.
- Before choosing any Netlify feature, check the current docs (docs.netlify.com; add `.md` to a page URL for plain text).

## Working rules

- Work on a branch, open a pull request, send the owner the free deploy preview link. **The owner merges = publish.** Never push to `main` directly.
- Shrink photos before adding them (web-sized, about 200-400 KB each).
- No secrets in the code.

## Change log

- 2026-11-22: Repository created by the owner; project notes written; owner's Wix draft read and pages, email and photo decisions recorded.
- 2026-11-22: First version built: 7 pages from the Wix wording (cleaned up), contact form (Netlify Forms), photo placeholders, logo, safety headers. Checked at phone and desktop size (no errors, no sideways scroll, all links work). TylerTW/tw-services-website#1, merged by the owner.
- 2026-11-22: Owner created the Netlify project (Import from GitHub; production branch main). First production deploy of the site (15 credits). New projects start private, so only the owner can view it for now. Form detection and the bids@ email notification not turned on yet.
- 2026-11-22: Owner turned on form detection. This notes-only pull request is merged to trigger the publish that registers the contact form.
- 2026-11-22: Removed bids@twfabs.com from every page (owner doesn't own it and wants no email address on the site); top bar and footer link to the contact form instead. Form messages go to the owner's address, set in Netlify only.
- 2026-11-22: Owner merged TylerTW/tw-services-website#3 (email removed; live) and set up the form's email notification in Netlify. Queued on the branch, not yet in a pull request: removed the form's built-in subject line so the owner's Netlify subject is used.
- 2026-12-04: Made the site public (production only; previews stay private). Owner connecting twfabs.com (DreamHost DNS Only + A/CNAME to Netlify). No deploy.
- 2026-12-04: twfabs.com connected: DreamHost set to DNS Only, A @ -> 75.2.60.5 and CNAME www -> tw-services-website.netlify.app added (MX for Microsoft 365 confirmed still present, mail tested both ways), domain added in Netlify (primary twfabs.com). No deploy.
- 2026-12-04: Owner's 13 photos added (shrunk for the web, two sizes each); new home headline and "not a subcontractor" line; Residential & Small Jobs page removed (redirects home) along with its home cards and form choices; project names changed. Pull request for owner review.
- 2026-12-04: Re-matched photos to the owner's own photo names (Event Center trusses on the Liberty Hill wedding center, galvanized frame on Architectural trusses, roof joists on the home page; bank pergola not used). Added to TylerTW/tw-services-website#4.
- 2026-12-04: Owner merged TylerTW/tw-services-website#4: photos, new headline, project names and the removal of Residential & Small Jobs are live on twfabs.com. Production deploy (15 credits).
- 2026-12-04: Projects photos showed at different sizes for the owner (his browser kept the old stylesheet for a day). Stylesheet now versioned and no longer cached; wording questions closed (keep as is). Pull request for owner review.
- 2026-12-04: Owner merged TylerTW/tw-services-website#5: stylesheet versioned and no longer cached (same-size project photos) is live. Production deploy (15 credits).
- 2026-12-04: Wider pages on computers (up to 1280 px at 1000 px and wider, like the shop app). Pull request for owner review.
- 2026-12-04: Owner merged TylerTW/tw-services-website#6: wider pages on computers are live. Production deploy (15 credits).
- 2026-12-10: Email signature logo hosted on the site (`/assets/email/`) for the rebuilt Outlook signature. Pull request for owner review.
- 2026-12-10: Owner merged TylerTW/tw-services-website#7: email signature logo is live at /assets/email/tw-signature-logo.png. Production deploy (15 credits).
- 2026-12-10: Six Outlook signatures rebuilt (address corrected to 1701 CR 3405). Files given to the owner; no website change.
