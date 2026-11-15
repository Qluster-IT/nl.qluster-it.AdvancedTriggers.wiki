# Return to: 5 of each type

[Home](Home) > [Flows](Flows) > [Actions](Flow-Actions) > Return: 5 of each type

Returns optional **Text 1 through 5**, **Number 1 through 5**, and **Yes/No 1 through 5**.

Connect the receiving trigger's **Return ID** to the required ID argument. A typed old ID or non-waiting request cannot receive useful results.

There are no declared direct outputs on this card. The waiting starter receives the supplied values in its result tags, with defaults for unused slots.

This card does not stop the receiver. Use one clear final return, explicitly enable waiting on the starter, and read [result and engine limitations](Values-and-Returns).

**Example:** extend [the return test](Examples#send-a-result-back) with a second result text and number. Route the starter's corresponding output tags to separate checks, not the receiving trigger's original inputs.

Reference ID: `return__text5_number5_boolean5`.
