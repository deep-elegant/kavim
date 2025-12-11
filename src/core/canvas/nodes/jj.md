You are GitHub Copilot. Implement a FAKE Chrome extension demo for a validation video. No real AI, no backend. Everything can be hardcoded or simple DOM transforms. Focus on visual effect and smooth UX.

Goal:
- User opens https://paulgraham.com/startupideas.html (old, dense essay).
- User clicks a Chrome extension icon.
- A popup appears where they can choose or type a persona and click a button: "Transform article".
- After clicking, show a loader overlay on the Paul Graham page.
- Then replace/rewrite the visible article DOM into a more modern-looking layout with headings, sections, shorter paragraphs, and inline images/infographics, similar in structure/feel to this Medium article: https://medium.com/sequoia-capital/the-market-curve-44097b626f6d
- Content does NOT need to be semantically correct. Structure, layout, and visuals are the main focus.

Use Manifest V3, minimal file set:
- manifest.json
- popup.html
- popup.css
- popup.js
- contentScript.js
- optional: icons (simple placeholders)

Behavior details:

1) Extension popup UI (popup.html + popup.css + popup.js)
- Clean, modern, light mode UI.
- Title: "Clarify (Fake Demo)".
- Subtitle: "Choose who you are and transform this article."
- Persona section:
  - A free-text input: placeholder "Type your persona (e.g., Physicist)".
  - Below it, 3–4 quick-select buttons: "Physicist", "Designer", "Founder", "Student".
  - Clicking a quick-select button fills the input with that persona.
- Primary button at bottom:
  - Label: "Transform article".
  - When clicked:
    - Send a message to the active tab content script with the selected persona string.
    - Close the popup (so browser UI disappears in the video after click).

2) Content script: states and communication (contentScript.js)
- On message `{ type: "TRANSFORM_ARTICLE", persona: "<string>" }`:
  - Step A: Show loader overlay.
  - Step B: After a short timeout (~1–2 seconds), transform the page.
  - Loader can be a full-page semi-transparent white overlay with:
    - A centered card with:
      - Small text: "Transforming article for: <persona>"
      - A CSS spinner.
  - While loader shows, prevent scroll and clicks (use pointer-events: none on body or overlay on top).

3) Target page and safe guards
- Only run the transformation logic if `location.hostname === "paulgraham.com"` and `location.pathname === "/startupideas.html"`.
- For other sites, the content script should be essentially no-op (or gracefully do nothing on message).

4) Article transformation (visual only, no real NLP)
- After the loader delay, remove the loader overlay.
- Replace the main article content with a new DOM structure that looks modern and “Medium-like”:
  - Use a central column with max-width ~700px, centered on the page.
  - Title: reuse original title text if easy, or hardcode “Startup Ideas in 2025” (or similar).
  - Under the title, small pill: “Persona: <persona>”.
  - Break content into several sections with headings, e.g.:
    - "1. Why Ideas Feel Hard"
    - "2. Where Good Ideas Come From"
    - "3. Signals to Ignore"
    - "4. What To Do Next"
  - Use shorter paragraphs, bullet lists, bold highlights.
  - Sprinkle in persona-specific phrases:
    - For physicist: "Think of this like a potential energy landscape..."
    - For designer: "Treat this like iterating on a prototype..."
    - etc.
- Insert inline image/infographic placeholders:
  - Use simple `<div>` blocks styled as image cards with grey background and “fake image” text or simple icons using CSS.
  - Place an image card:
    - Below the introduction.
    - Between two mid-article sections.
    - Near the end with a “summary diagram” look.
- Use CSS in the content script:
  - Inject a `<style>` tag at runtime OR toggle a root container class.
  - Style the new article with:
    - modern font stack (system UI or similar),
    - increased line-height,
    - spacing between sections,
    - subtle hover shadows on image cards.

5) Implementation constraints
- No external network calls, no real AI.
- Everything can be:
  - Hardcoded HTML templates,
  - Simple string templates,
  - Direct DOM manipulation (e.g., `document.body.innerHTML = ...` or replacing the main content container).
- Keep code readable and separated:
  - popup.js only handles UI and sends messages.
  - contentScript.js handles overlay + DOM rewrite.
- Ensure the extension can be loaded in Chrome in developer mode and works end-to-end with minimal configuration.

6) Acceptance test (for the video recording)
- When I:
  - Open https://paulgraham.com/startupideas.html
  - Click the extension icon
  - Choose persona “Physicist” (either via button or typed input)
  - Click “Transform article”
- I should see:
  - The loader overlay with “Transforming article for: Physicist”.
  - After a short delay:
    - The old dense article disappears.
    - A new, modern-looking article layout appears:
      - New title.
      - Persona pill.
      - Sections with headings and short paragraphs.
      - Inline “fake image” cards that visually break the text.
- This flow is purely front-end and repeatable so I can screen-record it as if it were a real product.
