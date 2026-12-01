---
name: mobile-center-stack
description: Zaire's mobile and tablet layout rule for client websites (built in GHL AI Studio or code). Everything under 1024px is center-aligned and single column, desktop keeps its columns. Use when optimizing a site for mobile or tablet, writing an AI Studio mobile or responsive prompt, auditing a preview at 375px or 768px, or when the user says "mobile optimized", "tablet view", "center aligned", or "single column".
---

# Mobile + tablet rule: centered, single column

## The rule (Zaire's, non-negotiable)
Under 1024px (phones AND tablets), everything is center-aligned and in ONE column so it never feels cluttered, crowded or busy. If a layout is two or more columns on desktop, it is one column on tablet and mobile. Desktop (1024px+) is never changed.

- Center all text: eyebrows, headings, script accents, paragraphs, quotes, list items, buttons, images, footer.
- Every element inside a card is centered and stacked. Example: a step card with numeral and label on the left and an icon on the right becomes icon, numeral, label, title, quote box, in one centered stack.
- Desktop 2/3/4-column grids (cards, tiers, services, testimonials, FAQ, footer) become one column of centered cards, max-width about 480px on tablet.
- Desktop split rows (card beside text, photo beside text, hero split) become one column in reading order, image or card first.
- No side-by-side pieces anywhere: avatar rows, author rows (photo on top, name, then role), icon-plus-text rows, button pairs (stacked, 12-16px apart).
- Only exception: the header stays one row (logo left, hamburger right). Use the hamburger menu below 1024px; the open panel is one centered column.
- Spacing: 24px+ between stacked items, 56px+ section padding. Paragraphs max-width about 340px on phones, about 560px on tablet. On tablet use bigger type (headlines 40-52px, body 17px+) so it does not look sparse.
- Text at least 12px (body 16px+), tap targets at least 44px, no horizontal scroll at 360-430px or 768-834px.

## Hero
Do not lay text over a heavy brown/dark overlay on mobile. Photo on top (about 4:5 phone, 3:2 or 4:3 tablet) with the face clear and no dark overlay, then the text and buttons below on the light brand background. Never place text over the face.

## Overlap trap
Desktop designs often hang an image (e.g. a 3D book mockup) over the section above using negative margins, absolute positioning, a tilt transform and a high z-index. Under 1024px put it back in normal flow below the button with 32-40px above and 40px+ below, no transform, z-index auto.

## Writing the AI Studio prompt
- AI Studio ignores long prompts partly. Send the rule as a short, literal, standalone prompt, not buried in a long one.
- Say "global shared rule", not per page, and name the breakpoint: use `max-lg` (not `max-md`) so tablets are included.
- Name the specific offending elements you measured; vague rules get skipped.
- Include "styling/layout only, no copy, colors or functionality changes, desktop unchanged" and ask it to list anything still left-aligned or side by side.

## Auditing a preview (do this instead of trusting the self-audit)
Resize the built-in browser to 375x812 and 768x1024, load each page, and with javascript_tool measure:
1. Text whose range center is more than 14px from viewport center (off-center text).
2. Sibling elements that overlap vertically but not horizontally (side by side).
3. Elements wider than the viewport (`right > innerWidth + 2`), and `scrollWidth`.
4. Text under 12px and links/buttons under 44px tall.
Report counts per page; target zero except the header row. Screenshots time out when the window is hidden, so rely on these measurements and say what was not seen visually. Reset the viewport to desktop afterwards.
