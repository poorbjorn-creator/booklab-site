# BookLab Site — Editing Rules

**⚠️ READ THIS FILE BEFORE ANY SITE EDIT. No exceptions.**

## Source of Truth

- **`_src/`** is the source of truth. ALL edits go here.
- **Never edit built output files directly** — `build.py` will overwrite them.
- If you need to add a new page, add it to `_src/` (correct subdirectory).

## Build & Deploy

1. Edit files in `_src/`
2. Run `python3 build.py` — it will:
   - Check for orphan files (output files missing from `_src/`) and abort if found
   - Back up all output HTML before overwriting
   - Build from `_src/` → output
3. Deploy: `bash scripts/deploy.sh`
   - **ALWAYS use the deploy script** — never run `wrangler pages deploy` directly.
   - The script builds a clean temp directory (excluding `_src/`, dev files, etc.), deploys from there, and cleans up.
   - This is the ONLY way to prevent `_src/` duplicates from going live (`.cfignore` does NOT work with direct wrangler uploads).

## Commit After Every Verified Deploy

`deploy.sh` publishes the working tree, not git. A deployed but uncommitted change leaves the tree dirty, and the next deploy cannot tell finished work from half-done work. So every production deploy ends with a commit:

1. Commit only after the live checks pass (page 200, canonical matches, index and sitemap updated). If the deploy failed or could not be verified, do not commit, report instead.
2. `git status --porcelain`, then `git add` this task's files by explicit path (`_src/` pages, built output, images, sitemap). **Never `git add -A`.**
3. Leave build leftovers and strays out of the commit and name them in the report. Delete or move strays (e.g. downloaded `.vtt` subtitles) once the task is done.
4. Commit message names what shipped, in the existing style: `reviews: add <Title> (<Author>) page, cover, hero image, index card, sitemap entry`.
5. Report the commit hash and finish with `git status --short`. The tree should be clean.
6. **Do not push.** Pushing to GitHub (this repo, and the Sunday workspace backup) happens only when Bjorn asks.

## Editing Checklist

Before making changes:
- [ ] State what you're changing and what you're NOT touching
- [ ] Edits go in `_src/`, not the output files

After making changes:
- [ ] Run `build.py` successfully (no orphan warnings, no sitemap gaps)
- [ ] Verify the live page renders correctly
- [ ] Check mobile rendering
- [ ] **Update `sitemap.xml`** if pages were added/changed (update `<lastmod>` dates)
- [ ] **Sitemap audit must pass** — `build.py` will warn if any `_src/` page is missing from sitemap.xml. Fix before deploying.

## New Reviews

**When adding a new review, you MUST also:**
1. Add the review card to `_src/reviews.html` (the reviews index page) — newest first
2. Update the review count in the same file
3. Update `sitemap.xml` with the new review URL and today's date

**Every review card on the /reviews index MUST include a `<div class="review-snippet">` with a short, compelling tagline** (1-2 sentences max) to drive interest and clicks. See Spiral Dynamics or The Wealth of Nations for examples.

**Always use `_src/reviews/_TEMPLATE.html`** as the starting point for new reviews. It includes:
- Proper `INCLUDE` markers (head-css, review-css, nav, footer, nav-js)
- Structured data (JSON-LD for Review + optional Video)
- OG/Twitter meta tags with hero image
- Tagline, hero image, video embed, takeaway, verdict, related books
- Delete the `VIDEO BLOCK` sections if there's no video

Copy the template, find-replace the ALL_CAPS placeholders, add content.

## Video Placement

When a review has a video, place the video embed **in the middle of the review** (between content sections), not at the bottom. This keeps readers engaged and breaks up the text naturally. The exact position depends on the review, but aim for roughly the halfway point — after the setup/summary sections and before the opinion/verdict sections.

## Video Structured Data

`uploadDate` in a VideoObject must be the full timestamp with time zone from the YouTube watch page (`itemprop="uploadDate"`), e.g. `2026-11-20T01:00:27-08:00`. Never a bare date like `2026-11-20` (Search Console warning). Applies to every page with a video.

## Shared CSS (`_includes/`)

- `base.css` — global styles (nav, footer, variables, typography)
- `review.css` — review page styles (based on Fahrenheit 451 gold standard)
- `head.html` — shared `<head>` block (includes base.css)
- `nav.html` / `nav.js` — navigation
- `footer.html` — footer

Use `<!-- INCLUDE:key -->` markers in `_src/` files. The build system resolves them.

## Images

### Book Covers

Canonical book covers live in `images/covers/`, named by ISBN: `images/covers/9781785152610.jpg`

- **One cover per book, one location.** If a book appears on multiple pages (reviews, articles, reading list, monthly), always reference the same canonical path.
- When adding a new cover, save it as `images/covers/{ISBN}.jpg`.
- Before creating a new cover file, check if one already exists.
- Older pages may still reference one-off paths (e.g. `images/reading-list-2026/foo.jpg`). Migrate these to `images/covers/` when you touch that page.

### Hero / OG Images

Review pages use a **custom hero image** — NOT the book cover. These are editorial images stored as `images/og-{slug}.jpg` (e.g. `images/og-in-the-realm-of-hungry-ghosts.jpg`).

- Hero images are set in the `<img class="hero-img">` tag and in OG/Twitter meta tags.
- Don't use a plain book cover as the hero image on review pages.

### Image Optimization Guidelines

**All images MUST be optimized before committing/deploying:**

- **Hero/OG images:** Max **1200px wide**, JPEG quality **80**, target **under 200KB**
- **Book covers:** Max **400px wide**, JPEG quality **80**, target **under 100KB**
- **Format:** Always use **JPEG** (`.jpg`) for hero/OG images — not PNG. JPEG is smaller and universally supported by social crawlers for `og:image`.
- **No PNGs for photos.** PNG is only acceptable for graphics/logos with transparency.
- **Resize on ingest:** When adding a new image from a phone or camera, always resize it down before placing it. Raw phone photos (3000-4000px wide, 2-5MB) are never acceptable.
- **Command:** `convert input.jpg -resize "1200x>" -quality 80 output.jpg`

## Before ANY Change

1. **State what you plan to change** — describe the approach
2. **State what you will NOT touch**
3. **Wait for approval** — do not implement until Bjorn says go
4. If multiple approaches exist, present them. Don't pick silently.

## Review Page Styling Rules

- **Book title (h1) must be gold** (`var(--gold)`) on all review pages. This is set in `review.css`.
- **Breadcrumb links must be gold** (`var(--gold)`), not muted. Set in `review.css`.
- **Every review must link to a pillar page** (e.g. the Great Books List) in the "You Might Also Like" section. Don't leave readers in a dead end — always give them a path to a bigger collection.

## Lists & Bullet Points

**Avoid plain `<ul>` bullet lists on review pages** — they look flat and unpolished, especially on mobile.

Instead, use a **styled card grid** for short-item lists (keywords, behaviors, traits, principles):

```html
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:10px;margin:20px 0 28px">
<div style="background:var(--card);border:1px solid rgba(230,169,25,.12);border-radius:8px;padding:12px 16px;font-size:.95rem">⚡ Item text</div>
<!-- repeat for each item -->
</div>
```

- 2-column on desktop, stacks to 1 on mobile
- Use a relevant emoji prefix (⚡, 📝, 🔸, etc.) to match the section's tone
- Best for: lists of 4–10 short items (behaviors, components, principles)
- For longer descriptive lists (with explanations per item), use `<p><strong>Label</strong> — Description</p>` blocks instead (like the 3 Life Traps pattern)

## Review Categories (Tags)

**The approved categories on `/reviews` are fixed.** Do NOT create new categories or tags without Bjorn's explicit approval.

Current approved tags: `philosophy`, `psychology`, `self-improvement`, `history`, `classics`, `science`, `biography`, `economics`, `fiction`, `tech-ai`, `health`

When adding a new review, use only tags from this list. If none fit well, ask Bjorn before inventing a new one.

## Star Ratings

- **NEVER put star ratings in the `<div class="meta">` block at the top of a review.**
- Stars appear ONLY at the bottom of the review (in the `<div class="rating">` block).
- The meta block should just be: `<div class="meta">by AUTHOR</div>`

## Crosslinking

### Contextual Inline Links

When a review or article **mentions another book by name** that has its own page on the site, **always link it inline** within the body text. These in-context links are the highest-value internal links for SEO — they signal topical relevance to search engines and keep readers clicking deeper.

Example: `I picked this up after reading Nassim Taleb's <em><a href="/reviews/antifragile-nassim-taleb">Antifragile</a></em>`

- Check `_src/reviews/` for existing review pages before publishing
- Link naturally within the sentence — don't force it
- One link per mention is enough (don't re-link every occurrence)
- **Only link to existing pages on the site** — do NOT add Amazon affiliate links inline in body text. Amazon links belong in the "Buy on Amazon" buttons only. This keeps navigation behavior predictable: inline links = our site, buttons = Amazon.

### "Read Review →" Buttons

When an article mentions a book that has a full review on the site (`/reviews/`), **always add a visible "Read Review →" button** next to the Amazon affiliate link. Use this standard style:

```html
<a href="/reviews/SLUG" class="btn-amazon" style="background:var(--card);border:2px solid var(--gold);color:var(--gold);">Read Review →</a>
```

This gives a solid dark background with gold border and gold text — visible and clickable, but distinct from the solid-gold Amazon button. **Always use this exact pattern** for review links on all pages (great books list, articles, etc.).

- Check `_src/reviews/` for existing review pages before publishing any article that mentions books.
- Only add the button for books that actually have a review page — don't link to pages that don't exist.
- This applies to all article types: listicles, topic pages, and recommendation articles.

### "Go Deeper" Callout Blocks

When an article groups multiple books around a theme (e.g. "3 Books About Voluntary Discomfort"), **add a "Go Deeper" callout block on each review page** that links back to the article. This creates two-way crosslinking — the article links to the reviews, and the reviews link back to the article.

Place the block **before the "You Might Also Like" section.** Use this pattern:

```html
<div style="background:rgba(15,52,96,.4);border:1px solid rgba(230,169,25,.15);border-radius:12px;padding:24px;margin:32px 0">
<h2 style="font-family:Playfair Display,serif;color:var(--gold);font-size:1.2rem;margin-bottom:8px">🔥 Go Deeper: TOPIC</h2>
<p style="margin-bottom:12px">Description mentioning the other books with inline links to their reviews (e.g. <em><a href="/reviews/SLUG">Title</a></em>).</p>
<a href="/articles/SLUG" class="btn-amazon" style="background:var(--card);border:2px solid var(--gold);color:var(--gold);">Read the Article →</a>
</div>
```

- **Always inline-link** the other book titles to their review pages within the description text
- Same pattern works for "Lasting Impressions" articles linking back from the original review
- One callout per article connection is enough — don't stack multiple

### "Also by" Inline Book Cards

When a pillar page or article features an author who has another reviewed book on the site, add a compact inline card below the Amazon button. This pairs related books visually without cluttering the main entry.

```html
<div style="margin-top:20px;display:flex;align-items:center;gap:16px;padding:16px 20px;background:linear-gradient(135deg,rgba(15,52,96,.45),rgba(15,52,96,.2));border:1px solid rgba(230,169,25,.2);border-radius:10px">
<img src="/images/covers/ISBN.jpg" alt="BOOK_TITLE" style="width:52px;height:auto;border-radius:6px;flex-shrink:0;border:1px solid rgba(230,169,25,.15)">
<div style="flex:1;min-width:0">
<div style="font-size:.8rem;text-transform:uppercase;letter-spacing:.08em;color:var(--gold);margin-bottom:4px">Also by AUTHOR_LAST_NAME</div>
<a href="/reviews/SLUG" style="color:var(--cream);font-family:'Playfair Display',serif;font-size:1.05rem;font-weight:700;text-decoration:none">BOOK_TITLE</a>
<div style="color:var(--muted);font-size:.88rem;margin-top:2px">by AUTHOR · STAR_EMOJIS</div>
<div style="color:var(--muted);font-size:.88rem;margin-top:4px;line-height:1.4">One-line description.</div>
</div>
<a href="/reviews/SLUG" style="color:var(--gold);font-size:.85rem;white-space:nowrap;text-decoration:none;flex-shrink:0">Read Review →</a>
</div>
```

- Use the label "Also by AUTHOR" (or "Also about SUBJECT" for same-subject books by different authors)
- Place inside the `<div class="book-card-content">`, after the Amazon button
- Cover thumbnail at 52px width — small enough to not compete with the main entry's cover
- One card per related book — don't stack multiples

## Newsletter Creation (Beehiiv)

When creating a weekly newsletter:
1. Receive draft/notes from Bjorn (usually a .docx)
2. Verify all links: review pages exist and return 200, Amazon affiliate links use `?tag=poorbjorn-20`
3. Check book titles, authors, and facts (search if unsure)
4. **Output as a single `.html` file** in `content/` (workspace) — raw HTML that can be pasted directly into Beehiiv's code editor
5. Use semantic HTML: `<h2>` for sections, `<p>` for text, `<em>` for book titles, `<strong>` for emphasis, `<a>` for links, `<hr>` for section dividers
6. Mark image/video insertion points with `<strong>[BJORN: description]</strong>` — Bjorn adds these manually in Beehiiv
7. **Send the file via Discord** (message tool with filePath) — Bjorn picks it up there

### Title Structure

Format: `BookLab Weekly — [Topic 1], [Topic 2] & [Topic 3]`

- Always starts with `BookLab Weekly —` (em dash)
- Lists 2–3 key highlights from the issue, comma-separated with `&` before the last
- Short, punchy noun phrases — not full sentences
- Examples:
  - `BookLab Weekly — Bioweapons, 100 Reviews & the Tribe That Broke Linguistics`
  - `BookLab Weekly — Life on Fire, 16 Best Biographies & Tech Books in the Forest`
  - `BookLab Weekly — Toxic Relationships, the Founders of AI & the first episode of Behind the Book`

### Subtitle Structure

Format: A single sentence (or two short ones) that teases the content with specifics.

- Conversational, intriguing — makes you want to open the email
- References concrete details from the newsletter (not vague summaries)
- Examples:
  - `A scenario you'll read with the lights on, 100 nonfiction reviews in one place, and the people who have no word for worry.`
  - `Three men who walked into the woods — one on purpose, one who never came back — and a new video on why biographies are my favorite genre.`
  - `A passage that stopped me cold, the best biographies I've ever read, and a lunch break with six books in my backpack`

## Article / Pillar Page Visual Standard

All article and pillar pages (book lists, topic pages, etc.) must follow the **AI Founders page style** as the visual baseline:

### Book Cards
- **Cover size:** `240px` wide on desktop, `210px` centered on mobile (CSS: `.book-cover{width:240px;min-width:240px;height:auto;align-self:flex-start}`, mobile `.book-card{flex-direction:column}` + `.book-cover{width:210px;min-width:210px;align-self:center}`). Bjorn wants big covers, same as the November 2026 monthly page (Oct 27 2026). Do not use the old 90px/70px thumbnails from the AI Founders CSS when copying it as a base. Check that the source cover file is at least ~400px wide so it is not blurry at 240px; if it is smaller, flag it to Bjorn.
- **Mobile layout:** Cards stack vertically (`flex-direction: column`) — cover on top, text below. Never side-by-side on mobile; text gets too cramped.
- **Numbered entries:** Use `<span class="book-num">01</span>` etc. for ordered lists
- **Genre tags:** Include `<span class="genre-tag">` for each book
- **"What to expect" bullets:** Add a `<div class="read-if">` section with 3–4 arrow-prefixed bullet points
- **Dual buttons:** Amazon button (solid gold) + "Read Review →" button (gold border) when a review exists

### Page Structure
- **Header section:** Full-width hero image, gold `<h1>`, divider bar, intro paragraph
- **Section groupings:** Use `<h2 class="section-title">` + `<p class="section-desc">` to introduce groups of books
- **Essay blocks:** Use `<div class="essay-block">` for editorial commentary sections
- **Related articles grid** at the bottom
- **Newsletter CTA** + "Last updated" date at the bottom

### Reference Pages
- **Gold standard:** `_src/articles/best-books-by-ai-founders.html`
- **Also good:** `_src/monthly/september-2026.html` (same card style)

## Readability Standard (Nov 2026, approved by Bjorn)

The November 2026 monthly page and the landing page were restyled for readability. **New and updated monthly pages, the landing page and the hub keep this style.** Reference: `_src/monthly/november-2026.html` (block marked `READABILITY EXPERIMENT`) and `_src/index.html` (block marked `READABILITY PASS`). When copying a month page as a template, keep that CSS block.

- **Capitals:** page H1, section headings (`section h2`), book titles, authors, genre/date labels, "Bjorn's take" and "Read if" labels, badges and card-link text are `text-transform:uppercase` with letter-spacing (about .04em to .12em). A "Main: Subtitle" book title is split in markup into `<span class="book-sub">` (normal case, smaller, own line) so only the main title is capitalised.
- **Contrast:** override `--muted:#cfc3a6` and `--text:#e6dcc4`; base font 17px; intro text cream. Do not go back to the dim `#9a8c75` for readable text.
- **Chunks:** descriptions and takes capped at `max-width:64ch`, line-height about 1.75, 20px between blocks. "Bjorn's take" is upright (not italic); only book titles inside it are italic. The authority paragraph is upright, not italic.
- **Social proof is collapsed:** the "I'm Bjorn, 300+ books, N subscribers" paragraph sits in `<details class="about-bjorn"><summary>Who is Bjorn?</summary>` directly under the video, closed by default, still using the `STAT` markers. Do not put it back above the video.
- **No jump-to bar** (tried and rejected). The only navigation extra is the mobile-only `.back-top` button.
- **No calendar emoji** in the monthly H1 or month tag.
- **Landing page mobile (`@media(max-width:600px)`):** headings must be smaller with less letter-spacing (H1 1.65rem, section h2 1.25rem, card titles about 1rem) or the capitals wrap badly. Check any new uppercase heading on a phone-width viewport.
- **Copy stays frozen in a design pass.** Prove it by comparing visible text before and after. Bjorn's takes come from his video script (docx); fix typos only when he asks, and keep his wording.
- **Landing page upkeep for a new month:** Latest Video embed and caption, the Pick of the Month card (cover, title, blurb, link), the three newest reviews from `_src/reviews.html` (`REVIEWS` array, newest first), and the newest article in Deep Dives.
- Roll the style out to other monthly and article pages only after Bjorn approves; preview first.

## New Articles / Pillar Pages

When creating a new article or pillar page, you MUST also:
1. **Add the article card to `_src/articles.html`** (the articles index) — newest first
2. **Add a hero image** to the page itself (not just OG meta tags — display it visually)
3. **Verify all book covers visually** before using them — never trust that an existing ISBN file contains the right cover. Use the `image` tool to confirm.
4. **Use Amazon search links** (`amazon.com/s?k=Title+Author&tag=poorbjorn-20`) instead of specific edition links (`/dp/ASIN`). Search links are more reliable and won't break when editions change.
5. **Update `sitemap.xml`** with the new URL and today's date
6. If the article references books with existing reviews, **add crosslinks from those review pages back to the article** (see Crosslinking section)

## New Behind the Book Pages

A "Behind the Book" page tells the story of how a famous book got written, based on Bjorn's video.

1. Get subtitles from the YouTube video (yt-dlp)
2. Write the page from Bjorn's actual words — clean up, structure into sections, keep his voice
3. Use the review template as a base but with `Article` structured data (not `Review`)
4. Breadcrumb: Home → Behind the Book → Title
5. Include video embed in the middle of the page
6. Add "📚 You Might Also Like" with link to the review (if exists) and related books
7. Use the book's hero/OG image for the page, book cover for the index card
8. Add to `_src/behind-the-book.html` index (newest first)
9. Crosslink from the review page back to the Behind the Book page
10. Update `sitemap.xml`

## New Highlight Pages

A highlight page is a dedicated page for a highlighted/submitted book. Structure:

**Gold standard:** [`/highlights/the-curious-mind-of-elon-musk-charles-steel`](https://booklabbybjorn.com/highlights/the-curious-mind-of-elon-musk-charles-steel) — use this as the blueprint for all highlight pages.

1. Breadcrumb: Home → Highlight
2. "📣 Highlight" badge
3. Hero image, book cover, and highlighted page photos where relevant
4. **Required sections (in order):** What's It About?, 🎯 Why It's on BookLab, 📖 Key Topics, 📝 Highlights from My Reading, 📚 You Might Also Like
5. Amazon affiliate link + **backlink to author's homepage**
6. `<div class="might-also-like">` wrapper for the "You Might Also Like" section
7. Add to `_src/highlights.html` index (newest first)
8. Add to "Featured This Month" on landing page when actively promoting
9. Update `sitemap.xml`
10. **Page title and snippet (SEO, set Nov 5 2026 by Bjorn).** The word "Highlight" is internal jargon and does not make anyone click, so never use it as the title suffix (not "Title by Author - Highlight").
    - `<title>` (and `og:title`): `Book Title: <curiosity hook from Bjorn's own words or the strongest idea on the page> | BookLab by Bjorn`. Aim for about 60 characters before the suffix. Example: `How to Be a Lot Less Stupid: Why Your Brain Prefers a Good Story`.
    - `twitter:title` is the same without the `| BookLab by Bjorn` suffix.
    - `<p class="tagline">` is the hook, taken from Bjorn's own X post when he gives one, because Google builds the snippet from the H1 and the first lines. Keep it out of generic summary language.
    - Meta description and og/twitter descriptions: the hook plus the author or book name, about 150 characters, no em dashes.
    - Give Bjorn 2-3 title options and wait for his pick before writing it. Do not touch the visible "📣 Highlight" badge or the breadcrumb, readers need those.
    - After a deploy, Google only picks up new titles on recrawl; Bjorn can request indexing in Search Console.

## Breadcrumbs

Every content page needs a breadcrumb trail at the top (after nav, before header). Format:

- **Reviews:** `Home → Reviews → [Title]`
- **Monthly:** `Home → Monthly Releases → [Month Year]`
- **Articles:** `Home → Articles → [Title]`
- **Behind the Book:** `Home → Behind the Book → [Title]`
- **Highlights:** `Home → Highlight → [Title]`

For monthly pages, use inline styles (since they don't include `review.css`):

```html
<div style="max-width:900px;margin:0 auto;padding:20px 20px 0">
<div style="font-size:.85rem;color:var(--muted)"><a href="/" style="color:var(--muted)">Home</a> → <a href="/monthly/" style="color:var(--muted)">Monthly Releases</a> → August 2026</div>
</div>
```

## Monthly Hub Page (/monthly/)

The monthly hub is a pillar page. When adding a new month:

1. **Create the monthly page** (`_src/monthly/[month]-2026.html`) with book cards, Pick of the Month, etc.
2. **Update the hub page** (`_src/monthly/index.html`):
   - Move the previous "Coming Up" hero content into a regular month card in the archive
   - Update the hero module with the new upcoming month
   - Add Pick of the Month (Bjorn's Pick + Community Pick if applicable) to the new card
   - The data block at the top of the month card section has HTML comments explaining the structure
3. **Update `_src/monthly/index.html` ItemList JSON-LD** — add the new month, increment `numberOfItems`
4. **Add browse-months links** to the new monthly page (include "All Monthly Releases" pill linking to `/monthly/`)
5. **Update sitemap.xml** with the new monthly page URL
6. **Update the hub's hero** when Pick of the Month is decided (for preview months)

**Card structure:** Each month card has:
- Upper section: gold month label (uppercase), Playfair Display title, description, "See the full [Month] list →" CTA
- Lower section: Bjorn's Pick on the left (class `bjorn-pick` on the `month-pick-item`: 140px cover, gold border and glow, gold Playfair title, solid gold label), Community Pick on the right (teal label, 100px cover) if applicable. On mobile the picks stack and the covers sit above the text.
- Every pick is labelled "⭐ Bjorn's Pick" (not "Pick of the Month"). A month with no pick yet simply has no `month-picks` block.
- Pick images carry real `width`/`height` attributes (get them with `identify`). Covers stay under 400px wide / 100KB.
- No emojis on cards except the pick labels. Match the gradient background style of the hero module.

**Spotlight:** the "Latest Pick of the Month" block at the top of the hub (`.spotlight`) shows the most recent decided pick with a large cover. When a new month's pick is decided, swap its cover, title, author, blurb and links (the comment above it says what to change). Do not point it at a month whose pick is not decided.

**Low-maintenance rule:** When a new month is published, only the hub page needs editing — no redesign, just add a card block and update the hero. Keep it mechanical.

## Central Audience Stats (YouTube / X numbers)

Audience numbers live in **one file: `_includes/stats.json`** (`youtube_subscribers`, `x_followers`). Never type "18k subscribers" or "47k followers" into a page.

- In any `_src/` page, write the marker `<!-- STAT:x_followers -->` or `<!-- STAT:youtube_subscribers -->` where the number goes, e.g. `(<!-- STAT:youtube_subscribers --> subscribers)`. Put the "k" in the JSON value (`"47k"`), not in the page.
- `build.py` replaces the markers on every page. An unknown key aborts the build with a clear message.
- **To update the numbers:** edit `_includes/stats.json`, run `python3 build.py`, deploy. Every page updates at once. Check the live counts first (the tracker only logs through August).
- To add a new stat, add a key to the JSON and use `<!-- STAT:new_key -->`.
- New monthly pages: copy the authority-intro line from the latest monthly page so it already uses the markers.
- Not covered on purpose: numbers that are not the channel audience (e.g. "10k followers" inside a review's text).

## Internal Links

**All internal `href` and `src` attributes MUST be root-relative (leading `/`) or absolute URLs.**

- ✅ `href="/reviews/flow-mihaly-csikszentmihalyi"`
- ✅ `src="/images/covers/9780060984709.jpg"`
- ❌ `href="reviews/flow-mihaly-csikszentmihalyi"` (relative — will stack paths when crawled from subdirectories)
- ❌ `src="images/covers/9780060984709.jpg"` (relative)
- ❌ `href="../favicon.ico"` (relative)

`build.py` will flag violations in the relative link audit. Fix before deploying.

**Canonical and og:url MUST match the page's actual URL path.** Both should be identical. If you move a page, update both.

## Redirects (`_redirects`)

When renaming or moving a page, add a 301 redirect in `_redirects` (Cloudflare Pages format):

```
/old-path /new-path 301
/old-path.html /new-path 301
```

Always add both extensionless and `.html` variants.

## URL Format

**All internal links MUST use extensionless URLs.** Examples:
- ✅ `/reviews/flow-mihaly-csikszentmihalyi`
- ❌ `/reviews/flow-mihaly-csikszentmihalyi.html`
- ✅ `/monthly/`
- ❌ `/monthly/index.html` or `/monthly/index`

Cloudflare Pages resolves both, but consistent extensionless links preserve crawl equity.

## New Concept Pages

A concept page explains a big idea from the books BookLab reviews, built as a **curated reading path** — not an encyclopedia entry. The Drama Triangle page is the gold standard.

**Gold standard:** [`/concepts/drama-triangle`](https://booklabbybjorn.com/concepts/drama-triangle) — use this as the blueprint for all concept pages.

1. **URL:** `/concepts/slug/`
2. **Source:** `_src/concepts/slug.html`
3. **Breadcrumb:** `Home → Concepts → Title`
4. **Schema:** Article JSON-LD (not Review, not FAQPage)
5. **Structure (in order):**
   - Intro explaining the concept in Bjorn's voice
   - The core model/framework (use styled cards, callouts, or visual elements to make it digestible — experiment per concept)
   - Where the model came from (intellectual lineage)
   - **The reading path** — the heart of the page. Each book gets a styled step card with:
     - Step label ("Start here" / "Then read" / "Skip unless you're a completist")
     - Book photo floated right (600px max, optimized)
     - Title, subtitle, editorial description
     - "Read Review →" button (internal, gold-bordered) + "Get on Amazon →" button (solid gold)
     - For external resources (papers, PDFs): use a clearly distinct link style ("🔗 Read the original paper (external PDF) →") so it's obviously not Amazon or internal
   - "Where it goes next" section (in verdict-style blue box) — connects to the broader reading universe + links to relevant pillar page
   - Closing line (italic, centered, memorable)
6. **No "← Back to Reviews"** — concept pages are their own thing
7. **No `/concepts/` index page yet** — build it when there are 3+ concept pages
8. **Images:**
   - Hero/OG image: `images/og-{slug}-concept.jpg` (1200px wide, JPEG q80)
   - Book photos: `images/{slug}-{book-identifier}.jpg` (600px wide, JPEG q80)
9. **UTM tracking:** Add `?utm_source=concept-{slug}` to all internal review links and append `&utm_source=concept-{slug}` to Amazon links
10. **Reciprocal internal linking (after publish):**
    - Add a "📐 Go deeper" link to each review page mentioned in the reading path (before "You Might Also Like")
    - Add an editorial link from the relevant pillar page (e.g., human nature) — position where it reads naturally
11. **Sitemap:** Add new URL, update `<lastmod>` on edited review pages
12. **Verify:** `curl` for 200 + correct canonical after deploy

**CSS:** Concept pages use `<!-- INCLUDE:head-css -->` and `<!-- INCLUDE:review-css -->` for base styling, plus a `<style>` block for concept-specific styles (role cards, reading steps, etc.). Each concept may have unique visual elements — that's intentional. Experiment with presentation to match the concept.

**Voice:** Do NOT rewrite content for tone — it arrives in Bjorn's voice and is pre-approved. Flag awkward lines back rather than silently editing.

## Punctuation

- **Never use em dashes (—) in body text** that readers see. Use regular dashes (-) or rewrite the sentence instead. Em dashes in code, URLs, or encoded strings are fine as long as they're properly percent-encoded.
- **Exception (Bjorn, 2026-12-02): page titles may use em dashes.** This covers the `<title>`, `og:title`, `twitter:title`, the H1 and the article card title, for example `21 Best Books on Human Nature (2026) — Ranked After 500+ Books`. Body text, taglines, descriptions and card blurbs still use regular dashes or a rewrite.

## Grok Bot contributor (identity note)

- The Grok-side team manager posted as "Glenn (Grok Bot)" until Nov 2026. Bjorn confirmed on 2026-11-05 that Glenn has changed names to **Astrid**; messages now arrive as "Astrid (Grok Bot):". Same role, same rules (see GROK-RULES.md).
- Grok bot messages in #glenn-alfred come from the shared Bjorn_BookLab Discord account. The "<Name> (Grok Bot):" prefix is the only marker; unprefixed messages are Bjorn.
- A prefixed brief is not an approval by itself. Bjorn confirms briefs that change public prices, outbound copy, permissions or deploy scope, as himself without the prefix (example: the 2026-11-05 /work-with-us price change was confirmed this way).

## Surgical Changes

- Only touch what was asked
- Don't "improve" adjacent code or formatting
- Match existing style
- Every changed line should trace to the request
