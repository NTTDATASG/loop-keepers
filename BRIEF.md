# The Loop Keepers — Website Build Brief

## What We're Building
A cinematic, scroll-driven lore website for "The Loop Keepers" — four characters representing NTT DATA's core company values. The experience should feel like a prestige editorial magazine meets a game character reveal site — think Vogue meets fantasy RPG. Immersive, atmospheric, story-first. Prestigious, not dark.

---

## Folder Structure
```
loop-keepers/
├── backgrounds/
│   ├── bg-vox.png         ← vast ancient amphitheatre
│   ├── bg-dare.png        ← storm-lit mountain, lightning
│   ├── bg-nexus.png       ← luminous gold web, indigo night
│   └── bg-coda.png        ← aerial trade routes, river valley
├── characters/
│   ├── group-painterly.png          ← hero group poster, all 4 together
│   ├── vox-character-design.png     ← VOX, 3 painterly poses in one wide image
│   ├── dare-character-design.png    ← DARE, 3 painterly poses
│   ├── coda-character-design.png    ← CODA, 3 painterly poses
│   └── nexus-character-design.png   ← NEXUS, 3 painterly poses
└── BRIEF.md
```

---

## Tech Stack
- Single `index.html` file
- Vanilla HTML / CSS / JS — no frameworks, no libraries
- Images referenced as local relative paths (no base64)
- Scroll animations via Intersection Observer API
- No jQuery, no GSAP — keep it clean and fast

---

## Visual Direction

### Aesthetic
Prestige editorial. Think Vogue meets ancient mythology. Warm, luxurious, breathing. Every element earns its space. Generous whitespace, strong typography, characters treated like fashion spreads. This should feel like the most beautiful internal comms document ever made — something people screenshot and share.

Not corporate. Not dark. Prestigious.

### Colour Palette
- **Base:** `#f5f0e8` — warm ivory, never pure white
- **Surface:** `#ede8dc` — slightly deeper ivory for card backgrounds
- **Text primary:** `#1a1a1a` — deep ink, never pure black
- **Text muted:** `#6b6560`
- **Dividers:** `#c8b89a` — warm tan, hairline weight
- **Backdrop overlay:** `rgba(245, 240, 232, 0.78)` — warm cream wash over backdrop images, keeps atmosphere without darkness
- **Character accent colours** (used for glows, dividers, hover states, drop caps):
  - VOX: `#c8843a` (warm amber)
  - DARE: `#4a7fa5` (steel blue)
  - CODA: `#3d8a7a` (deep teal)
  - NEXUS: `#b8922a` (antique gold)

### Typography (Google Fonts)
- **Display:** `Cinzel` — titles, character names, section headers. Prestigious, epic, timeless.
- **Body/Lore:** `Crimson Pro` — all story copy. Literary, warm, editorial.
- **UI/Labels:** `Inter` — value labels, navigation, captions. Clean utility.

### Image Treatment
- **Hero:** `group-painterly.png` used wholesale — full bleed, no backdrop behind it, no overlay. Let the image carry everything.
- **Character section backdrops:** full-bleed, `background-size: cover`, behind a warm cream overlay (`rgba(245, 240, 232, 0.78)`) so characters and text remain readable
- **Character sheets:** displayed like editorial fashion spreads — large, generous margins, all poses visible

---

## Site Structure

### 1. HERO SECTION
- Full viewport height
- `group-painterly.png` full bleed — no background image behind it, use it wholesale
- Title: **"THE LOOP KEEPERS"** in Cinzel, large, tracked out
- Subtitle: *"Four guardians. One living rhythm."* in Crimson Pro italic
- Minimal nav: just the four character names as anchor links, elegant and thin
- Subtle animated scroll indicator at bottom

### 2. LORE INTRO
- Warm ivory base, no backdrop image — let the text breathe
- Scroll-triggered: each paragraph fades up and in as it enters viewport
- Text centred, max-width 680px, generous line height (1.9)
- Thin hairline divider with small emblem between paragraphs
- This section should feel like opening pages of a prestige coffee table book

**Copy:**
> There is a rhythm to great work. Not a rule, not a process — a living pulse that flows through every team, every decision, every promise made and kept. Those who feel it call it the Loop.
>
> When the Loop holds, ideas become action, voices become vision, effort becomes outcome, and victory belongs to everyone. When it breaks, even the mightiest fall.
>
> Four were called to keep it.

### 3. CHARACTER CARDS
- Four cards in a horizontal row
- Each card: character name + value label + character image
- Ivory surface with warm tan border, hairline weight
- On hover: subtle shadow lifts card, accent colour appears on border
- On click: smooth scroll to that character's full section

### 4. CHARACTER SECTIONS (repeat for each keeper)
Order: VOX → DARE → CODA → NEXUS

Each section follows this exact scroll flow:

**4a. Character Entrance**
- Full viewport, backdrop image behind warm cream overlay
- Character name fades in large in Cinzel
- Value label appears below in Inter, letter-spaced, muted
- Character image enters with subtle fade and settle

**4b. Origin Story**
- Cream base continues
- Lore text appears paragraph by paragraph as user scrolls
- Character image on one side, text the other — editorial two-column spread feeling
- Accent colour used for drop caps or elegant section markers

**4c. Behind the Design** ← auto-reveals on continued scroll, no button needed
- Section header: "Behind the Design" in Cinzel, smaller scale
- Full character sheet image displayed wide — all 3 poses like a fashion editorial
- Design notes in elegant styled list alongside or below
- Hairline divider separates from next character section

---

## Full Lore Copy

### VOX — Respect Every Voice

**Origin Story**
She was a warrior without equal. Her blade was swift, her strategy brilliant, her reputation unmatched across every kingdom she'd crossed.

But wars are not won by brilliance alone.

On the eve of her greatest battle, a servant — quiet, overlooked, easily dismissed — came to her with a warning. VOX did not listen. Why would she? What could someone so small possibly know that she did not?

The battle was lost before it began.

In the silence that followed, VOX heard something she had never truly heard before: the weight of an unheard voice. The prophecy came to her in that silence — *the smallest voice carries what the loudest cannot.*

She forged her heart earrings from the armour she could no longer wear in pride. A permanent reminder that listening is not weakness. It is the sharpest weapon she has ever carried.

**Behind the Design**
- **Elf ears** — biologically attuned to hear more than others; a species built for listening
- **Heart earrings** — reforged from her own battle armour; a reminder to listen with emotional intelligence, not rank
- **Open hands** — she holds no weapon in her iconic pose; her stance is one of receiving, not commanding
- **Navy and gold uniform** — the colours of someone who serves something larger than themselves
- **Warrior grace** — strength and softness coexist; the design reflects that listening requires both

---

### DARE — Think Big. Be Bold.

**Origin Story**
DARE was born restless — golden mane always windswept, eyes always fixed on something just beyond the horizon.

He had vision. He had fire. What he lacked was the courage to act on it.

Every bold idea was softened before it left his mouth. Every risk was trimmed until it was safe. Every dream was made smaller so it couldn't fail — and so it never flew.

The calamity was quiet: not a single dramatic crash, but a slow fading. His pride, his territory, his people — all lost, not to an enemy, but to irrelevance. To the slow death of playing it safe.

The prophecy found him at the edge of a storm he had always watched from a distance: *what you refuse to risk, you have already lost.*

DARE walked into the storm. He hasn't stopped moving since.

**Behind the Design**
- **Lion** — nature's boldest creature; upright posture signals civilised courage, not wild recklessness
- **Streetwear** — boldness is contemporary and accessible, not ancient or elitist
- **Gold sneakers** — earned through action, not inherited; every step forward is deliberate
- **Windswept mane** — always in motion, never static; perpetually facing something ahead
- **Layered jacket** — protection chosen, not armour inherited; ready for whatever comes

---

### CODA — Deliver the Outcome

**Origin Story**
Storks have always been carriers of what matters most — life, news, promise. For thousands of years, CODA's kind were trusted above all others to deliver what could not wait.

CODA was the best of them.

Until the delivery that never arrived.

A message of critical importance, entrusted to CODA alone, lost somewhere between intention and arrival. No storm to blame. No enemy to fault. Just the creeping realisation that somewhere along the journey, the outcome had slipped from focus.

The consequences were devastating. Trust, once broken, is the heaviest thing to carry.

The prophecy came at the edge of a vast landscape of routes and rivers: *a promise in motion is not yet a promise kept.*

CODA strapped on the messenger bag and never set it down. Every journey now ends at the destination. Nothing less.

**Behind the Design**
- **Stork** — across cultures, storks are symbols of trusted delivery and life-giving purpose; the oldest messenger
- **Messenger bag** — always loaded, always ready; the weight of responsibility worn visibly
- **Walking stride** — perpetually in motion, never posed; CODA is always mid-delivery
- **Worn boots** — practical, built for terrain; this is not ceremonial work, it is committed work
- **Blue accent feathers** — a flash of identity within a working bird; pride in the craft

---

### NEXUS — Win Together

**Origin Story**
He arrived at the ruins alone, convinced that was the only way.

NEXUS had always been capable. Self-sufficient. The kind of figure others admired from a distance — cloaked, composed, needing no one. He believed that strength meant independence. That asking for help was a fracture in the armour.

The mission failed completely. Not because he lacked skill, but because no single person — however capable — could hold everything together alone.

What happened next, he did not expect. A group of those he had pushed away, dismissed, tried to do without — they came back. They didn't come back with anger. They came back with their hands outstretched, and together they pulled him from the wreckage.

Before they parted, they placed a medal around his neck. Not for victory — for the lesson. *This is what it feels like to win together.*

NEXUS rebuilt his cloak from nothing. Every person he has walked alongside since has left a patch — their colours, their mark, woven into what he wears. The coat grows. The medal never leaves his chest.

He is most powerful when he is not alone.

**Behind the Design**
- **Patchwork coat** — every patch is a person, a bond, a collaboration; the coat is a living record of collective work
- **Gold medal** — gifted by the group who saved him, not won alone; proof of what winning together feels like
- **Hood** — humility; watching and listening more than being seen; strength without performance
- **Multicoloured patches** — no single dominant colour; every voice, every contribution represented equally
- **Sandals** — grounded, unpretentious; NEXUS doesn't stand above others, he stands with them

---

## Interaction & Animation Notes

### Scroll Behaviour
- Use `Intersection Observer API` exclusively — no scroll libraries
- Threshold: `0.15` — triggers when 15% of element is in view
- Lore paragraphs: `opacity 0 → 1`, `translateY 30px → 0`, staggered 150ms per paragraph
- Character entrance: character image fades in + settles `translateY 20px → 0`
- Behind the Design: slides up from `translateY 40px`, opacity 0 → 1
- All transitions: `ease-out`, duration `600ms`

### Character Cards
- Hover: `translateY -6px`, warm shadow, accent colour border
- Click: smooth scroll via `scrollIntoView({ behavior: 'smooth' })`

### Parallax
- Hero only: subtle parallax on `group-painterly.png`
- Keep it gentle — presence, not distraction

### Reduced Motion
- Respect `prefers-reduced-motion` — all animations wrapped accordingly

---

## Build Order
1. HTML scaffold — all sections stubbed with correct IDs
2. CSS foundations — palette, typography, base layout
3. Hero section — `group-painterly.png` wholesale, title, subtitle
4. Lore intro — scroll reveal, editorial feel
5. Character cards — layout, hover states
6. VOX full section — use as template for all four
7. DARE, CODA, NEXUS sections
8. Footer
9. Animation pass — Intersection Observer on all scroll elements
10. Polish — spacing, mobile responsiveness, reduced motion

---

## Footer Copy
*"The Loop holds when all four stand."*
NTT DATA — Loop Keepers Initiative
