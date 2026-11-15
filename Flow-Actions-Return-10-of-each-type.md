# Return to: 10 of each type

[Home](Home) > [Flows](Flows) > [Actions](Flow-Actions) > Return: 10 of each type

Returns optional **Text 1 through 10**, **Number 1 through 10**, and **Yes/No 1 through 10**: up to 30 results.

The required **Return ID** must come from this request's receiving trigger. It is not a permanent ID to save for later.

This card declares no direct output tags. A waiting starter of any active size exposes all 30 corresponding result slots. Missing values become empty text, 0, or false.

It supplies results without terminating the receiving Flow. Keep it last, use one Return path, and check [waiting and firmware behavior](Values-and-Returns#wait-to-finish) before relying on returned values.

**Example:** extend [the small return test](Examples#send-a-result-back) with Text 10 `Last text result`, then connect the waiting starter's Text 10 to a notification.

Reference ID: `return__text10_number10_boolean10`.
