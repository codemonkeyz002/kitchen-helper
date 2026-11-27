# Kitchen Helper: notes for Claude

A kitchen page (recipes, timers, conversions) served by GitHub Pages from `main` / root, and used on an iPad stuck on **iOS 12 / Safari 12**.

- `index.html` holds the whole app: HTML, CSS and JS in one file.
- `recipes.js` holds the recipe book (`window.KITCHEN_RECIPES`). Its header comment documents the format. Use the `kitchen-helper-recipe` skill for adding recipes or saving ratings.

## Rules for Safari 12 (all have caused real bugs)

**JavaScript**
- ES5 only: no let/const, arrow functions, template literals, classes, spread or fetch. Check with `acorn` at `ecmaVersion: 5`.

**CSS**
- Never put `display: flex` on a `<button>`, because Safari 12 ignores it. Use a `<div>` with a click handler for complex tappable blocks.
- No flex `gap`, `aspect-ratio`, `inset` or `:is()`.

**Emoji**
- Use emoji from Unicode 9 or earlier, inside `class="emo"`. 🥣 and 🧄 don't render on the iPad.

**Sound**
- The alarm must play through the `<audio>` element (generated WAV), not only Web Audio, which iOS mutes when the device is on silent.

**Loading and caching**
- Load recipes with `<script>` tags, not XHR. `recipes.js` is loaded with a `?v=` cache-buster.

**Testing**
- Test in Playwright Chromium at 1024×768 and 768×1024. Chromium is more forgiving than Safari 12, so ask the user for a photo when the layout changes.

## Other rules

- **Entry code:** never write the code into any file or commit message. Only `CODE_HASH` is stored.
- **localStorage keys:** all use the `kh_` prefix, for example `kh_ratings`, `kh_timers`, `kh_checked_<id>`, `kh_sort`, `kh_view`, `kh_unlocked` and `kh_nightly`. Ratings in `kh_ratings` take priority over `rating`/`kids` in `recipes.js`.
- **Recipes:** use UK metric measurements, rewrite methods in your own words, and credit the source in `notes`.
- **Commits:** use the author `codemonkeyz002 <codemonkeyz002@users.noreply.github.com>`.
