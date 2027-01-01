---
name: slide-review
description: Review presentation slides and decks against the 3-second Glance Test, single-idea focus, and five core visual design principles (contrast, white space, strategic color, visual hierarchy, and eye flow). Use when the user wants feedback on a slide deck, PowerPoint, Keynote, Google Slides, PDF, slide screenshots, or slide outline to make slides clearer, less cluttered, and more persuasive.
---
# slide-review

Audit presentation slides and turn cluttered or confusing decks into clear, high-impact visual aids that audiences grasp within three seconds.

## Core Premise

Good slide design is not decoration—it is a communication tool that controls comprehension, credibility, and retention.

- **The 3-Second Glance Test (Billboard Rule):** Audiences give each slide roughly three seconds—like reading a billboard at 70 mph—to engage, spot what matters most, and land the takeaway. If viewers have to hunt for meaning, they check out.
- **Slides Are Visual Aids, Not a Script:** *You* are the presentation; your slides support you. Treating slides as a read-along document kills engagement.

## When to Use

- Reviewing a finished or draft presentation deck (`.pptx`, `.pdf`, `.odp`, slide screenshots, Marp/Slidev/HTML slides, or a text slide outline).
- Tightening crowded slides before an executive review, funding pitch, customer demo, or strategy rollout.
- Diagnosing why a deck feels busy, flat, or hard to follow, and getting concrete slide-by-slide redesign instructions.

## Steps

### 1. Inspect the Input & Clarify Scope (If Needed)

- If slides are provided as visual files (images, PDFs, or presentations), inspect each slide visually as well as its text.
- If only text, markdown, or a slide outline is provided, evaluate structure, single-idea focus, signal-to-noise, and draft hierarchy—and explicitly note that rendered visual properties (exact color contrast, whitespace margins, and font sizing) cannot be visually verified from text alone. Do not fabricate visual critiques for unseen layouts.
- Confirm any missing context briefly if unclear:
  - **Delivery mode:** Live spoken presentation (visual aid) vs. standalone leave-behind document. (These principles target live visual aids; if it is a leave-behind doc, call out that distinction.)
  - **Audience & goal:** Who is in the room and what decision or takeaway matters most?

### 2. Run the Guiding Principle Check: One Idea Per Slide

Before critiquing visual details, test whether each slide centers on **one clear idea**:

- Can you state the slide's single core message in one short sentence?
- Are multiple topics, full script paragraphs, or competing arguments crammed onto one canvas?
- **Fix to prescribe:** Split multi-idea slides so each idea gets its own space, and move prose or supporting commentary out of the slide body into **speaker notes**.

### 3. Evaluate Against the Five Slide Design Principles

Audit each slide across all five principles:

1. **Contrast (Signal vs. Noise)**
   - Every slide either sends a clear **signal** or adds **noise**. If everything looks equally important, nothing stands out.
   - Check whether one unmistakable focal point grabs attention first (for example, a dominant headline introducing a new concept, or a bold hero stat when emphasizing data).
   - Look for contrast beyond color alone: size/scale, weight, text vs. visuals, layout separation, and progressive reveal.

2. **White Space (The Billboard Test)**
   - More information does not make a presentation more persuasive; overcrowding forces viewers to search for meaning and causes visual fatigue.
   - White space is not wasted space—it lets the layout breathe and isolates the core message.
   - Flag dense bullet walls, cramped edges, redundant labels, or decorative clutter, and specify exactly what to cut, simplify, or move to speaker notes/appendix.

3. **Strategic Color**
   - Watch for the two common failure modes: **chaos** (random tones and clashing hues) or **visual fog** (everything in the same muted tone so nothing stands out).
   - Recommend a minimal base palette with **1–2 accent colors** reserved strictly for emphasis and focal points.

4. **Visual Hierarchy & Typography**
   - Font size, weight, and styling should dictate an unmistakable 1-2-3 reading order:
     - **Primary:** Grabs attention first (headline, hero number, or core visual).
     - **Secondary:** Expands briefly on the primary message.
     - **Tertiary:** Provides depth (captions, citations, footnotes) without competing with the main message.
   - **Font restraint:** Stick to **1–2 fonts** max (for example, one for headlines, one for body copy). Use weight, size, and accent color for emphasis instead of adding more font families.

5. **Eye Flow & Placement**
   - Check whether the viewer immediately knows where to start and where to finish without hunting through scattered elements.
   - Align with predictable reading patterns—for Western audiences, **left-to-right, top-to-bottom**.
   - Place the key takeaway in the **top-left** or **dead center**—never bury the core message in the bottom-right corner where viewers are likely to miss it.

### 4. Prescribe Concrete Redesign Edits

Never stop at vague feedback like "make it cleaner" or "add more contrast." For every flagged issue, specify:
- **What becomes the hero element** (and a sharper rewritten headline or stat callout when helpful).
- **What to delete, tighten, or move to speaker notes / appendix.**
- **Whether to split the slide** (and what each resulting slide covers).
- **How to reposition or style elements** to fix flow, color focus, and 1-2-3 hierarchy.

## Output Format

Deliver the review in three concise parts unless the user asks for a different format:

1. **Overall Verdict:** A quick **3-Second Glance Test** verdict (`Pass`, `Needs Work`, or `Fail`) plus the top 2–3 recurring patterns across the deck.
2. **Slide-by-Slide Review:** For each slide (or the highest-impact slides in a long deck):
   - **3-Second Takeaway:** What actually registers first vs. the intended message.
   - **Principle Findings:** Concise findings across *One Idea*, *Contrast*, *White Space*, *Color*, *Hierarchy & Typography*, and *Eye Flow* (highlight actual issues; mark strong areas briefly rather than padding).
   - **Redesign Actions:** Concrete changes (cuts, splits, speaker-note moves, layout/emphasis fixes, and optional rewritten headline).
3. **Top 3 Priority Fixes:** The three highest-leverage edits to make first before presenting.

## Gotchas

- **Treating design as decoration:** Critiquing personal aesthetic taste instead of comprehension, focal point, and 3-second clarity misses the point.
- **Accepting script-slides:** Polishing typography on a slide packed with three ideas and 120 words only makes a cluttered read-along prettier—always fix *One Idea* and *White Space* first.
- **Leaving feedback abstract:** Saying "improve hierarchy" without naming what should be Primary, Secondary, Tertiary, or cut leaves the presenter stuck.
- **Guessing unseen visuals:** When reviewing a text-only outline, never pretend you inspected colors, margins, or font sizes—review the structure and note visual checks to verify once laid out.
