# This Flowcard started: 3 of each type

[Home](Home) > [Flows](Flows) > [Triggers](Flow-Triggers) > 3 of each type

Receives **Text 1 through 3**, **Number 1 through 3**, and **Yes/No 1 through 3**.

| Argument | Purpose |
| --- | --- |
| Triggername | Select the exact same name as the starter. |
| Overloadable | Choose Use overloading to accept a smaller 1-size request; otherwise match size 3. |
| Execution | Default, a debounce choice, or Sequential. |
| Debounce (ms) | Debounce interval; missing or 0 uses 1000 ms. |

Outputs: **Return ID** (number), three text tags, three number tags, and three boolean tags. Missing extra values from an overloaded request become empty text, 0, and false.

See [overloading and names](Values-and-Returns#card-sizes-and-overloading) and [execution limitations](Execution-and-Debounce).

**Example:** send a room name in Text 1, a temperature in Number 1, and an occupied flag in Yes/No 1 using the [shared-Flow pattern](Examples#several-triggers-one-shared-flow). Choose size 3 on both cards; leave unused fields empty.

Reference ID: `trigger__text3_number3_boolean3`.
