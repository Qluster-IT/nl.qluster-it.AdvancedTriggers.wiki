# This Flowcard started: 1 of each type

[Home](Home) > [Flows](Flows) > [Triggers](Flow-Triggers) > 1 of each type

Receives a named request with **Text 1**, **Number 1**, and **Yes/No 1**.

| Argument | Purpose |
| --- | --- |
| Triggername | Select the same name as the starter. |
| Execution | Choose Default, one of the debounce options, or Sequential. |
| Debounce (ms) | Interval for debounce modes; missing or 0 uses 1000 ms. |

Outputs: **Return ID** (number), **Text 1** (text), **Number 1** (number), **Yes/No 1** (boolean). This smallest variant has no Overloadable option.

Use a matching 1-size starter. [Execution options](Execution-and-Debounce) govern whether and when the request runs; [default values](Values-and-Returns) explain unused slots.

**Example:** [receive the first Hello message](Getting-Started), connecting this card's Text 1 to a notification.

Reference ID: `trigger__text1_number1_boolean1`.
