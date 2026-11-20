# Advanced Triggers Wiki instructions

Before making changes, follow `C:\Users\Qlustrator\.copilot\instructions\homey-wiki.md` for Wiki guidance, `C:\Users\Qlustrator\.copilot\instructions\homey-develop.md` for development and Homey testing, and `C:\Users\Qlustrator\.copilot\instructions\homey-app.md` for relevant app conventions.

- Verify the twelve active card IDs against the source; each typed trigger, starter, and return variant needs its own page.
- Explain fixed-interval debounce, not a timer reset after each new request. Missing or zero debounce values use 1000 ms.
- All starters declare ten returned slots of each type regardless of input size. These are returned results, not input echoes.
- A Return card supplies values but does not terminate a receiver. The caller depends on trigger-promise completion; preserve explicit firmware caveats and never infer live hardware behavior from source-only tests.
- Larger receivers can accept smaller requests with overloading enabled. Larger starters do not route to smaller receivers.
