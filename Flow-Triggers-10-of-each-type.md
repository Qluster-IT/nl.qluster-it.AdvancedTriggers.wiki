# This Flowcard started: 10 of each type

[Home](Home) > [Flows](Flows) > [Triggers](Flow-Triggers) > 10 of each type

Receives **Text 1 through 10**, **Number 1 through 10**, and **Yes/No 1 through 10**: 30 incoming values.

| Argument | Purpose |
| --- | --- |
| Triggername | Select the exact same name as the starter. |
| Overloadable | Use overloading accepts size 1, 3, or 5; otherwise match size 10. |
| Execution | Default, a debounce choice, or Sequential. |
| Debounce (ms) | Debounce interval; missing or 0 uses 1000 ms. |

Outputs: **Return ID** (number), ten text tags, ten number tags, and ten boolean tags. Unused slots become empty text, 0, or false.

Keep large payloads manageable and use a smaller card if you do not need many inputs. [Overloading](Values-and-Returns#card-sizes-and-overloading) and [execution limits](Execution-and-Debounce#keep-requests-manageable) still apply.

**Example:** adapt the [shared-Flow example](Examples#several-triggers-one-shared-flow) with size 10 on both ends, adding a second message in Text 2 and connecting that tag to a separate notification.

Reference ID: `trigger__text10_number10_boolean10`.
