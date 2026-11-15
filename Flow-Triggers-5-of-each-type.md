# This Flowcard started: 5 of each type

[Home](Home) > [Flows](Flows) > [Triggers](Flow-Triggers) > 5 of each type

Receives **Text 1 through 5**, **Number 1 through 5**, and **Yes/No 1 through 5**.

| Argument | Purpose |
| --- | --- |
| Triggername | Select the exact same name as the starter. |
| Overloadable | Use overloading accepts size 1 or 3; otherwise match size 5. |
| Execution | Default, a debounce choice, or Sequential. |
| Debounce (ms) | Debounce interval; missing or 0 uses 1000 ms. |

Outputs: **Return ID** (number), five text tags, five number tags, and five boolean tags. Extra unused slots receive empty text, 0, or false.

Larger requests are not routed to smaller receivers. See [size rules](Values-and-Returns#card-sizes-and-overloading) and [execution behavior](Execution-and-Debounce).

**Example:** use the [shared-Flow pattern](Examples#several-triggers-one-shared-flow) with size 5 to pass several room values. For a 1-size sender, explicitly enable overloading here and treat Text 2 through 5 as empty.

Reference ID: `trigger__text5_number5_boolean5`.
