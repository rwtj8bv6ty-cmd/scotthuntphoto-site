# Site change log

A plain-language record of design changes to the site. Every change is also kept, with full detail, in the site's GitHub history.

## 5 December 2026: coin intro, names fade in as the coins settle

Requested by Scott.

- **Before:** after both coins came to rest, the intro held still for about 0.8 seconds. Then the coins became buttons and the names under them ("Scott Hunt Photography" and "Rock'n H") started a 1.2-second fade. The names weren't fully visible until about 2 seconds after the coins stopped.
- **After:** the names start the same 1.2-second fade about 1 second before the coins stop rocking, so they finish just as the coins come to rest. The coins become buttons 0.1 seconds after they stop, at the same moment the names finish appearing.
- **Files changed:**
  - `src/intro/intro.js`: the hold after the coins stop went from 0.8 s to 0.1 s (`END` in `makeTimeline`). New settings `onSettling` and `settleLead` (1.0 s) let the page start the names a set time before the coins stop.
  - `build.mjs`: on the entrance page, the names start fading in at `onSettling`, 1 second before the coins stop. The fade is still 1.2 s.
- **To adjust:** change `settleLead: 1.0` in `build.mjs` (the entrance page section) to start the names earlier or later.
- **To undo:** revert this change in GitHub.
