# Start Flowcard: 1 of each type

[Home](Home) > [Flows](Flows) > [Actions](Flow-Actions) > Start: 1 of each type

Sends a named request with one optional **Text 1**, **Number 1**, and **Yes/No 1**.

Choose **Triggername**, or supply the alternative **Tag** name as text. If both are present, the selected name takes precedence. Explicitly choose **Wait to Finish** according to whether you need results.

Outputs are **Text 1 through 10**, **Number 1 through 10**, and **Yes/No 1 through 10**: returned values, not copies of the input. Without a matching return, or with waiting off, they are empty text, 0, and false.

It can reach a same-size receiver or a larger receiver with overloading enabled. [Name, size, and waiting rules](Values-and-Returns) apply. The [execution choice](Execution-and-Debounce) is made on the receiver.

**Example:** [send Hello from my Flow](Getting-Started) or [collect a small returned result](Examples#send-a-result-back).

Reference ID: `action__text1_number1_boolean1`.
