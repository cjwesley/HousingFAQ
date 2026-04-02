## Project

Single-page FAQ addressing common objections to housing reform in Oak Park, IL. Uses an accordion-style interface backed by independently verified housing data. Self-contained `index.html` with embedded CSS and JS, hosted via GitHub Pages.

## Repository

- **Owner:** Cory J. Wesley, Oak Park Village Trustee
- **Website:** corywesley.com
- **Repo:** cjwesley/HousingFAQ

## Workflow

- Always create a PR immediately after pushing a feature branch — do not wait to be asked.
- After creating a PR, ask the user if they'd like it merged.
- Keep commits focused and descriptive.

## Technical Notes

- `index.html` is fully self-contained — CSS and JS are embedded; the only external dependency is Google Fonts (Playfair Display, DM Sans).
- CSS variables are defined in `:root` within a `<style>` block.
- The JS `toggle()` function manages accordion open/close — it closes all open items then opens the clicked one. Any new FAQ items must use `onclick="toggle(this)"` on the question button.
- FAQ items are organized into numbered categories (`.category` sections). Each item uses the `.faq-item` container with `.faq-q` button and `.faq-body` content.
- Two callout styles: `.data-callout` (blue, data-focused) and `.pink-callout` (pink, commentary).
- Responsive breakpoint: 600px (mobile) — switches stat grid to single-column and adjusts padding.
- Data sources: IHDA, Metropolitan Mayors Caucus, Village of Oak Park Housing Report.
