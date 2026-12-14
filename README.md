# D&D Companion Sheet (2024 rules, SRD 5.2.1) — single file app

Open `index.html` in any modern browser (iPhone Safari works; "Add to Home Screen" for an app feel). No server, no build step, no internet needed.

* **Sheet:** Play, Skills, Combat (Actions / Defenses / Speed & Senses), Spells, Gear (carrying capacity, paper-doll equip → AC & attacks), Notes.
* **Tap anything for info:** ⓘ buttons and tappable stats, skills, saves, conditions, spell tags, features and rules terms open an info sheet with a plain-language explanation, how your number is worked out, and the SRD 5.2.1 rule it comes from.
* **Character builder:** 8 steps in Player's Handbook order (Class → Origin → Abilities → Skills & Details → Equipment → Spells → Look & Name → Review) with a progress bar, always-visible Back/Next, tap-to-jump-back, short "why" notes, Recommended badges, exact "Choose N more …" messages, a live summary, Edit links on Review, Quick Build, and draft autosave.
* **Level Up wizard:** checked against the SRD 5.2.1 class tables.
* **"From your book" options:** the free SRD includes 12 classes, 12 subclasses, 9 species and 4 backgrounds. Other 2024 Player's Handbook names appear as "enter details from your book" placeholders (names only, no rules text), plus Custom options.
* **Spell detail sheet:** full SRD spell text, upcast/slot choices, rituals, Concentration swap and prepare toggles. Casting plays the Option A spell effect (dimmed, blurred backdrop, title card).
* **Dice rail:** a collapsible rail on the right edge (d4–d100 + Log). Tap dice to build a pool (e.g. 2d20), then add a modifier or Advantage/Disadvantage and roll. Rolls use the browser's cryptographic random numbers.
* **Update from file:** Menu → 📄 Update from file reads a JSON export, a fillable or printed PDF sheet, or a .txt/.md session note, shows the changes as a checklist, backs up first, and applies the ticked changes as one undoable step.
* **History, undo & backups:** Menu → ↶ History, undo & backups.
* **Data:** autosaved to localStorage; Menu → Export/Import JSON. Deleted items and characters go to Recently Deleted and can be restored.

* **v16:** swipe left/right between bottom tabs is an interactive pager (the current tab follows your finger, the next slides in beside it). Combat rows are card-style: bold name, meta line, chips for uses / recharge / properties, description clamped to 3 lines (tap to expand), and one right-aligned column of same-size Roll / Use / Cast buttons. The header character name is solid gold for crisp rendering on iPhone. Combat sub-tabs stay on one line and clear of the dice button. Custom gear items get a Rarity picker (Mundane → Artifact, with colour swatches) and a "Requires attunement" checkbox; editing a custom item can change its rarity.
* **v16.1 (hotfix):** switching tabs no longer flickers. Tapping a bottom tab now uses the same smooth slide as swiping; the header, tab bar and page are never rebuilt (only the tab content is swapped in place, in the same frame the slide ends), the card rise-in animation plays only on first load, and the sliding pages are styled identically to the real page so nothing jumps or pops in afterwards. Scroll position is kept per tab.

Rules content comes from the System Reference Document 5.2.1 ("SRD 5.2.1") © Wizards of the Coast LLC, available under CC-BY-4.0 — attribution in Menu → About. The reference PDFs are not included.

Rebuild after editing `src/`: `python3 src/build.py` (writes `index.html`). Tests: `test/runall.sh` (needs playwright-core + Chrome; WebKit for the sound test). Event reference: `EVENTS.md`.
