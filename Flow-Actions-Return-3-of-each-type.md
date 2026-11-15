# Return to: 3 of each type

[Home](Home) > [Flows](Flows) > [Actions](Flow-Actions) > Return: 3 of each type

Returns optional **Text 1 through 3**, **Number 1 through 3**, and **Yes/No 1 through 3**.

Required **Return ID**: connect the receiving trigger's tag. It identifies this request, not a device or the event name.

There are no declared direct output tags. Values are collected on the waiting starter's corresponding result tags, with empty text, 0, and false in unspecified slots.

The starter can have fewer inputs than this Return card has results. It still exposes ten slots of each result type. The first returned result is kept, and the receiver must complete according to [the waiting rules](Values-and-Returns).

**Example:** extend [the small return test](Examples#send-a-result-back) with Text 2 `Second result`, connect the starter's Text 2 to another notification, and keep a single final Return path.

Reference ID: `return__text3_number3_boolean3`.
