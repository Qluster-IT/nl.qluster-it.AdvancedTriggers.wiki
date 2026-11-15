# Return to: 1 of each type

[Home](Home) > [Flows](Flows) > [Actions](Flow-Actions) > Return: 1 of each type

Returns optional **Text 1**, **Number 1**, and **Yes/No 1** to a waiting starter.

The required **Return ID** must be the tag from the receiving **This Flowcard started** trigger. Do not use the event name or a remembered number.

The card declares no direct output tags of its own. Its supplied values fill the starter's results; missing slots become empty text, 0, or false.

A Return card does not end the receiver. Place it last, keep Wait to Finish checked on the starter, and avoid competing Return paths. A stale or non-waiting ID has no active result request to fill.

**Example:** [return Result ready., 7, and true](Examples#send-a-result-back). Read [Return ID and completion rules](Values-and-Returns#connect-the-return-id).

Reference ID: `return__text1_number1_boolean1`.
