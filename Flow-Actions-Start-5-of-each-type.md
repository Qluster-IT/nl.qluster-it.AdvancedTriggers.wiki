# Start Flowcard: 5 of each type

[Home](Home) > [Flows](Flows) > [Actions](Flow-Actions) > Start: 5 of each type

Sends optional **Text 1 through 5**, **Number 1 through 5**, and **Yes/No 1 through 5**.

Set **Triggername** or its alternative **Tag** name and **Wait to Finish**. A selected name takes precedence. Missing input slots become empty text, 0, or false.

Outputs: all ten text, number, and yes/no result slots, regardless of input size. Wait must be enabled to collect [returned values](Values-and-Returns); otherwise output defaults are returned immediately.

Use a matching size 5 receiver, or a size 10 receiver with overloading enabled. Smaller receivers are not called. Multiple matching receivers can run, so keep the first test to one.

**Example:** use [the shared-Flow pattern](Examples#several-triggers-one-shared-flow) with size 5 on both cards and meaningful room values in the first slots. Connect the receiver's Text 1, not the sender's returned Text 1, to the receiving notification.

Reference ID: `action__text5_number5_boolean5`.
