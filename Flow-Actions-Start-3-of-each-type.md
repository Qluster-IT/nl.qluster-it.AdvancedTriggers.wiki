# Start Flowcard: 3 of each type

[Home](Home) > [Flows](Flows) > [Actions](Flow-Actions) > Start: 3 of each type

Sends optional **Text 1 through 3**, **Number 1 through 3**, and **Yes/No 1 through 3**.

Choose **Triggername** or the alternative text/Tag name, and explicitly set **Wait to Finish**. A selected Triggername takes precedence over Tag.

Outputs are always all ten slots of each type: **Text 1 through 10**, **Number 1 through 10**, and **Yes/No 1 through 10**. They contain returned results or the empty/0/false defaults, not an input echo.

Use a 3-size receiver, or size 5/10 with overloading enabled. A 1-size receiver cannot receive this request. See [all argument and result rules](Values-and-Returns).

**Example:** adapt [the shared-Flow example](Examples#several-triggers-one-shared-flow) with matching size 3, Text 1 for the room, Number 1 for a temperature, and Yes/No 1 for occupancy. Connect each receiver tag to its intended action.

Reference ID: `action__text3_number3_boolean3`.
