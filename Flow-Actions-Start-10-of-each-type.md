# Start Flowcard: 10 of each type

[Home](Home) > [Flows](Flows) > [Actions](Flow-Actions) > Start: 10 of each type

Sends optional **Text 1 through 10**, **Number 1 through 10**, and **Yes/No 1 through 10**.

Set **Triggername** or the alternative **Tag** name, then explicitly set **Wait to Finish**. The selected name wins if both name fields are present.

Outputs: all ten text, number, and boolean result slots. They are returned results or defaults, not the original input. Read [waiting and Return ID rules](Values-and-Returns).

This largest starter needs a 10-size receiver. Overloading does not make a smaller receiver accept a larger payload. Avoid sending large or private messages unnecessarily.

**Example:** adapt [the shared-Flow test](Examples#several-triggers-one-shared-flow) with matching size 10. Add Text 2 and a second receiver notification; check that each input appears on the matching receiver tag.

Reference ID: `action__text10_number10_boolean10`.
