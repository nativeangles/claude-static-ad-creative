# 08 - AI Static Production System (Alex Cooper method, generalised)

Goal: reliably produce hundreds of on-brand, ad-account-ready statics a week for very little time and money, without "slop".

Proof cited: Connor (founder of 9-figure brand The Essence Vault) launched 3,000+ statics in 7 days using the V1 framework - "not slop, perfect static imagery". Cost cited: around $0.10 per image (maybe less); 10 ads in a couple of minutes for about $1.

## Tool stack (as of Dec 2026 - check freshness, see 13)
- **Agent runtime:** Claude Code or Codex (works the same in both). Generating inside an agent lets you make many ads at once instead of one at a time in a web app.
- **Image generation connector:** Higgsfield MCP (added via the connector menu), usually running GPT Image 2. Any image model connector with good product fidelity works.
- **Ad data connector:** Parker MCP - ad library of millions of ads (AI tags, awareness levels, industry, language, length, runtime, format, sorted by impressions) + your customer reviews, post-purchase surveys, ad comments, TikTok library and ad account data. Other ad-data tools can stand in.
- **Brand brain:** a per-brand folder with brand context and a `brand assets` folder of product images.
- **Voice dictation** (e.g. Wispr Flow) for long brain dumps of your knowledge.
- Optional: Meta connector to upload straight to the ad account; Slack/Notion/email connectors for delivery.

If the user's session lacks these, adapt: use whatever image tool is connected (or write prompts for the user's tool), and use pasted reviews/comments/ad screenshots as the data source.

## Brand assets - getting the product right
- Keep a `brand assets` folder per brand. Tell the skill: whenever generating statics, pick the relevant asset from that folder; ask if unsure.
- You can ask the agent to crawl each client's website and build the brand assets folder automatically (name, save, reference).
- Harder products (supplements with small label text, apparel): add a checking agent and choose templates that keep the product simple. Product must look like the product.

## Beginner level - recreate one ad
1. Find an ad in an ad library (e.g. filter Post-it note ads or "we're sorry" apology ads, sorted by impressions = most likely to be performing).
2. Paste it into the agent: "Recreate this ad for [brand]."
3. Better: "Draft copy for 10 versions, then make them" - 10 at once.
4. If copy feels samey, tell it: "Look into my ad comments / Reddit for emotionally loaded phrases" -> it rewrites with customer voice. Ask for first-person quotes. Pick the best 10 of ~30 lines, regenerate.

## Intermediate - study a brand's ad library, build a playbook
- "Study [brand]'s ad library, look at their statics, turn it into a playbook of the static types they run."
- Pick a versatile template from the playbook (e.g. headline + colour block that works for many products), have it write copy for many versions, generate. Example: 20 on-brand Huel-style ads in ~5 minutes.
- Add a copy-review step (customer voice + is it actually good copy?) before launch.

## Advanced - the 9-step static skill with human gates

Biggest mistake: trying to build one skill that does everything (100-300 ads a week) on day one. Start more manual, with a human in the loop, give feedback, then consolidate and automate.

Don't chase perfection: if 100 ads cost ~$10 and only 50% are usable, that's 50 usable ads for $10. With good templates and copy, hit rate is well above 50%.

### Step 0 (advanced) - Check the ad account
See what is winning now; feed it into research and copy (iterations vs net-new). This makes the system self-improving.

### Step 1 - Pick layouts and build the swipe file
- Every ad is based on a template from a swipe file. Never generate from nothing.
- Either import your own swipe file (Parker, Google Drive, wherever) or ask the agent to search a large ad library, e.g. "Q4 offer-based bottom-funnel statics, bias toward high impressions / running 6+ months / this industry", and render an interactive pick-list artifact. Pick the ones you want ("copy pick list" or a save button), then: "Build the swipe file from these."
- Build separate swipe files per purpose (offer/BOF, evergreen/TOF, seasonal).
- **Template quality sets the ceiling.** Bad templates -> hard to make good ads.

#### What makes a good template
- Versatile: you can easily see your product or offer slotting in.
- Clear headline area, clear product in the middle, benefits/features coming off the sides = fantastic.
- Little "thinking" required for AI to swap product and headline.
- Avoid: multi-SKU layouts (3 different products) if you sell one product; overly intricate designs.
- You choose them yourself, because you know which layouts your product fits.

### Steps 2-3 - Research and copy context
Build a strong context document that teaches the agent how to research and write. Sources:
- Your own brain dump (10 minutes of dictation): customer reviews, ad comments, post-purchase surveys, support tickets, competitor ad libraries by impressions, opportunities in the account (personas/angles in customer voice not yet tested), what's working in the account. (Alex's agency has a ~20-page static headline doc.)
- Transcripts of good static-ad tutorials -> "extract everything about copy into a doc for my static skill".
- Analysis of your top statics from the last 12 months: "Look at the top-performing statics for all my clients, analyse why they work, produce a context doc" (what you do well and badly).
- Then: "Implement this into steps 2 and 3."
- You can also feed it a screenshot of the process graphic or a transcript and say "build this process".

**Human gate 1 - copy approval.** AI copy is sometimes great, sometimes "meh". So the skill proposes copy per selected template and asks: approve, or give feedback. Spar in chat until happy. Then it generates all of them at once.

Research and copy are the most important part of the whole process. If you're not a good marketer, the system has a ceiling. Spend real time on this context.

### Steps 4-6 - Generate and review in an interactive grid
- Generate all approved ads via the image connector.
- Deliver as an interactive HTML grid with buttons:
  - Toggle to view the original template (how closely it mimics it, what inspired it).
  - "More like this".
  - Feedback at three levels: this ad, this layout, the whole skill (e.g. "don't use 50% off unless I say so", "don't like the circle sticker on this layout").
- Feedback is saved so the next run uses it. The skill gets better every time. You build all of this in plain language - no coding needed.

### Step 7 - Keep / cut board (human gate 2)
- Mark keepers and cuts. Agent compiles a clean board of keepers to download or push to the ad account (if a Meta connector exists).
- 100% hit rate isn't needed; they're cheap.

### Step 8 - Variations
- Dictate your variation process (e.g. persona-based variations).
- For seasonal/offer skills: e.g. make Black Friday winners more Christmas/holiday themed.
- Copy approval again, then generate.

### Step 9 - Package and schedule
- Turn it into a slash command (e.g. `/offer-based-static`).
- Optional schedule: e.g. every Monday 9 a.m., 100 ads delivered to a Slack channel (or email/Notion/Frame), notify when done; eventually upload straight to the account.

### Build separate skills, not one master skill
- Offer-based / bottom-funnel / seasonal skill.
- Evergreen top-funnel skill (weekly).
- Iteration skill (looks at what performs, makes iterations).

### Custom UI vs chat
- Can wrap it in a visual app (Alex's internal "AdCrate OS") for non-technical team members - needs backend work; only for advanced users.
- Chat sparring in Claude Code/Codex is often better for day-to-day creative (easy back-and-forth). They use both.

## Recap tips
1. Templates must be great - best lever on ad quality.
2. Use a rich data connector for swipe files and customer voice.
3. Keep a human in the loop at the start; automate later.
4. Don't chase perfection - volume is cheap.
5. Build in feedback (from you and from the ad account).
6. Several focused skills beat one mega skill.

## Guardrails when running AI production with this skill
- The idea/angle still comes from research (02) - AI fills templates, it doesn't invent the angle.
- Run every batch through the 1-second audit and claim check (06).
- Check product fidelity on every image; reject anything that misrepresents the product.
- Keep customer-voice sources attached to each headline.
- Balance the batch across funnel stages (03).

## Image prompt brief (for any image model)
For each ad, specify:
- Template reference (which swipe layout, what to keep: grid, hierarchy, colour blocks).
- Format and size (e.g. 4:5 feed, 9:16 stories/reels) and safe zones.
- Exact on-image text, in order of size (headline, support line, CTA/offer), and font feel.
- Product: which brand-asset file, angle, scale, position; "match packaging exactly".
- Scene/background, lighting (studio vs selfie/native), props, mood colours.
- Generation/polish target (native/ugly, editorial, dense boomer).
- What NOT to include (extra products, fake badges, extra text).