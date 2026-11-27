# alt-E: Design Package (Tier 1, single journey)

Every viewer-facing line in this file ships verbatim. Band ranges and pacing numbers are starting points, validated later by the flick test.

## 1. Brand premise

**One drop.** Every alt-E site starts from one idea about one business, and that idea becomes a film nobody else has. Most sites blend in; an alt-E site is the one people remember. The hero film shows it literally (one drop of ink blooming into something singular), the interactive moment lets the visitor drop their own ink, and the closing line asks them to start theirs.

Register: calm, premium, plain. Short sentences. Confident, never loud. No hype words.

## 2. Palette (direction; exact values finalized from the approved footage)

World: pale, still water against soft mist gray, one deep indigo ink.

```css
:root{
  --canvas:#ECEFF1;        /* Mist: pale cool gray, tinted toward the water */
  --panel:#E2E7EB;         /* Still Water: raised surfaces */
  --accent:#2A3C9A;        /* Ink Blue: the CTA and rare emphasis */
  --accent-hover:#22307E;
  --accent-muted:#A7B2CB;  /* Ink Haze: lines, glows, motes */
  --text-secondary:#4A5470;/* Slate */
  --text-primary:#121933;  /* Deep Ink */
}
```

## 3. Type trio

- Display: **Gloock** 400 (calm high-contrast serif, pen-like strokes)
- Body: **Hanken Grotesk** 400, 500, 600
- Mono labels: **DM Mono** 400, 500

## 4. Band map (hero 500vh, scroll range 400vh)

Composition: ink falls down the center lane. Bands 1 to 3 flank it (left, right, left). The settle sits upper center above the resting bloom.

| Band | Range (starting point) | Footage moment | Copy (verbatim) | Entrance |
|---|---|---|---|---|
| 1 (left) | 0.00 to 0.24 | Drop pierces the surface, starts to sink | Kicker: "alt-E · Cinematic websites" / H: "Most websites blend in." / Sub: "Same template. Same stock photos. Nothing anyone remembers." | Drift-down (echoes the falling drop); one-time load ramp |
| 2 (right) | 0.27 to 0.50 | Ink begins to open into silk | H: "Yours can open like a film." / Sub: "alt-E makes a short film for the top of your site, made for your business and nobody else's." | Bloom: characters start gathered tight and swell outward into place (echoes ink opening) |
| 3 (left) | 0.53 to 0.76 | Bloom spreads and drifts lower | H: "It moves when they scroll." / Sub: "Scroll down and it plays. Scroll up and it rewinds. People slow down, look, and remember you." | Blur-to-sharp (echoes ink softening into water) |
| 4 (settle, upper center) | 0.80 to 1.00 | Ink rests as one calm bloom, low center | H: "Be the one they remember." / Sub: "Cinematic websites for local businesses, restaurants, startups, and personal brands. From $2,500." / CTA: "Book a free call" + "See the packages" | Word-by-word rise into staged settle |

## 5. Static-hero copy (phones, reduced motion)

- Kicker: "alt-E · Cinematic websites"
- H: "Be the one they remember."
- Sub: "Websites that open with a short film, made for your business and nobody else's. From $2,500."
- CTA: "Book a free call"
- Note: "On a laptop, the film plays as you scroll."

## 6. Below-fold outline (everything funnels to #book)

**Nav:** alt-E mark · Samples · How it works · Pricing · FAQ · [Book a free call]

**A. Why it matters** (ending frame reused as image)
- Kicker: "The first few seconds"
- H: "People decide fast."
- Body: "A visitor glances at your site and decides whether to stay. If it looks like every other site in town, they compare you on price. If it stops them, they compare you to nobody."

**B. Samples** (four generated stills, same mist and ink grade)
- Kicker: "Samples"
- H: "What alt-E would make for you."
- Label: "Sample scenes made by alt-E to show the style. Not client work."
- Card 1, "A local plumber": "One clean drop falls from a polished tap into a still basin. Calm, careful, trusted."
- Card 2, "A neighborhood cafe": "Steam curls up from a cup in early morning light. Slow down, stay a while."
- Card 3, "A software startup": "Light bends through clear glass shapes as the product comes into focus."
- Card 4, "A personal coach": "A figure stands behind frosted glass as the light comes up. The reveal is the point."

**C. How it works** (three steps, each with a hand-drawn ink mark, equal treatment)
- Kicker: "How it works"
- H: "Three steps. No surprises."
- 1 "Talk." "A free 20-minute call about your business, your customers, and the feeling you want."
- 2 "See your film first." "You watch your opening film before anything gets built. If it isn't right, we change it."
- 3 "Go live." "Your site goes live on your own domain, in your name. Most sites go live in about two weeks."

**D. The interactive moment: hold to drop the ink**
- Kicker: "Try it"
- H: "Every site starts with one idea."
- Body: "Hold the button and let it fall."
- Button: "Hold to drop the ink" / done state: "That's how it starts."
- On completion, four promises light up in sequence:
  - "Made for you alone." "No templates. Your film, your words, your colors."
  - "Yours to keep." "Your domain, hosting, and files are set up in your name. If we ever part ways, you keep everything."
  - "Fast where it counts." "The page is light and loads first. The film streams in quietly while people are already reading."
  - "Changes in one message." "Want something different? Say it in one plain sentence. The first 30 days of changes are free."

**E. Pricing**
- Kicker: "Pricing"
- H: "Clear prices. No hourly bills."
- Opening Scene, "from $2,500": "One custom 6-second film" · "A full one-page website" · "Domain and hosting set up in your name" · "30 days of free changes"
- The Journey, "from $5,000": "A 15 to 20 second film that travels as people scroll" · "More sections for a longer story" · "Everything in Opening Scene"
- Full Production, "from $9,000": "The film and the page designed together" · "Every headline timed to a moment in the film" · "Everything in The Journey"
- Card button: "Book a free call"
- Care line: "After 30 days, the care plan is $79 a month and covers all small changes. Cancel any time. The site stays yours."

**F. FAQ** (the real objections)
- Kicker: "FAQ" / H: "Good questions, plain answers."
- "Will a video make my site slow?" / "No. The page itself is small and loads first. The film streams in behind a still image, and phones get a designed still instead, so nobody waits."
- "Do I own my site?" / "Yes. Your domain, hosting, and files are in your name from day one. Nothing is held back if you leave."
- "Is the film made with AI?" / "Yes, and we say so proudly. Each film is generated for your business, checked frame by frame, and shaped until it feels like you. Nobody else gets the same one."
- "Will it look generic?" / "It starts from your business: your colors, your customers, the feeling you want. You see the film and approve it before anything gets built."
- "What if I want changes later?" / "Send a message saying what you want in plain words. Changes are free for 30 days. After that, the $79 care plan covers them, or you can take your files to anyone you like."
- "How long does it take?" / "Most sites go live in about two weeks from our first call."
- "Can people find it on Google?" / "Every site ships with clean page titles, descriptions, and fast load times, which is what search engines look for. Reviews and business listings matter too, and we'll point you to the next steps."

**G. Book (the one call to action, #book)**
- Kicker: "Book a free call"
- H: "Let's make your opening scene."
- Body: "Tell us a little about your business. We'll reply within one business day to set up your free call."
- Fields: "Your name" · "Email" · "Your business" (placeholder: "Name, and what you do") · "What feeling should your site give people?" (optional, placeholder: "Calm, bold, warm, a little mysterious...") · "Package" (Not sure yet / Opening Scene / The Journey / Full Production)
- Button: "Book my free call"
- Sending state: "Sending..."
- Success: "Got it, thank you. Your message is in our inbox, and we'll reply within one business day."
- Error: "That didn't send. Please try again in a moment."
- Handling: Formspree form endpoint, submissions to the owner's inbox (account created before launch).

**Footer**
- "alt-E · Cinematic websites"
- "The films and images on this site are AI generated, made by alt-E."
- "© 2026 alt-E"

## 7. Vector layer plan

- **The ink line (signature):** one SVG path that runs down the page from the hero's settle to the booking form, drawing itself on scroll, in Ink Haze, thickening briefly where it meets each section. Pinned fully drawn under reduced motion.
- **Ink marks:** small hand-drawn SVG ink blooms beside each section kicker; the three step icons (a speech curve, an eye inside a film frame, a horizon line) drawn as ink strokes.
- **The hold moment:** an SVG glass of water; holding drops an ink bead that falls and blooms (SVG paths scaled and faded by progress).
- **Environment layer:** one fixed background behind everything: soft water-light caustics drifting over 80 seconds, plus a few whisper-level ink motes drifting. Paused off-screen and on hidden tabs.

## 8. Engineering list

Blob fetch (streamed with loading ring if over 8 MB), dt-normalized lerp, gated seeks with the deadlock escape, delta-gated DOM writes, bands paced in vh with the flick test, the four-layer legibility system (inverted for pale footage: a mist veil scrim behind dark text, a light halo text-shadow, chips for small text, worst-frame audit on the darkest pixel), the five static-hero gates kept live with change listeners, complete without the video, reduced motion honored live in both directions, and the full quality floor from scrub-pipeline.md, plus the whole-site-animated standard.

## 9. Copy gate

Every viewer-facing line above ships verbatim. The built page must pass the Phase 9 gate before anyone sees it: zero em dashes, zero stock words (leverage, seamless, empower, unlock, robust, actionable, data-driven, solutions), and the body-copy sweep for AI tells. Deliberate devices here ("Same template. Same stock photos." and "Three steps. No surprises.") are planned and stay.

## Generation prompts

**Start frame (image, 16:9, 2k):**
A single drop of deep indigo-blue ink has just broken the surface of perfectly still, crystal-clear water at the top center of the frame, composed as the first moment of a motion in which the ink will sink slowly straight down and bloom into soft, silky clouds. The water's surface is a thin, bright silver line along the very top edge. Just below it hangs a small, delicate bead of ink with a few fine threads trailing from it; everything below is calm, clear water. Soft, even, diffused daylight from above, the water glowing a pale cool mist gray with a faint blue tint, like an overcast morning seen through frosted glass. Palette: pale mist-gray water, deep indigo ink, soft blue-gray haze, a hint of silver light at the surface. Tiny suspended micro-bubbles and faint, soft light caustics drift through the water. The clear water fills the frame edge to edge as one continuous calm world, with open, softly lit water across the left and right thirds. Cinematic macro photography, photorealistic, shallow depth of field, 16:9. No text, no logos, no lettering anywhere.

**Video (image-to-video, 1080p, 6s, no audio):**
One continuous shot, no cuts, locked-off camera. A drop of deep indigo-blue ink sinks slowly from the water's surface at the top center straight down the center of the frame, unfurling as it falls into soft, silky clouds and fine trailing threads that curl open like slow-motion silk. The ink stays alive throughout: gentle billowing, curling edges, fine filaments slowly spreading. The scene stays alive: tiny micro-bubbles drift, faint caustic light shimmers softly through the pale water. At the very start a small ripple shivers across the bright surface line above the entry point. The shot ends at rest: the ink has settled into one calm, soft, cloud-like bloom hovering in the lower center of the frame, its edges barely drifting, with clear pale water filling the upper half and both sides. The light is even and still, and the scene feels finished and quiet. No text or lettering anywhere.
