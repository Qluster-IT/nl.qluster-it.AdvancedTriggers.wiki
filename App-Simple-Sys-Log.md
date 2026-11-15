# Simple (Sys) Log integration

[Home](Home) · [Examples](Examples)

This optional Flow connection records which requests an Advanced Triggers
receiver handles. Simple (Sys) Log is not required to start or return a Flow.

## Set up and test

1. Make [one named receiving Flow](Getting-Started) work first.
2. Install Simple (Sys) Log and [add a test entry](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Getting-Started#add-your-first-log-entry).
3. Connect the receiver's **Text 1** token to a logging action's **Message**.
   Use a recognizable group, such as `Queue test`.
4. Follow the [sequential logging example](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Examples#log-advanced-triggers-requests-in-order)
   and compare the entries with the requests you sent.

A timestamp records when the logging action ran, not when a speaker finished.
Sequential behavior also depends on [Homey's Flow completion](Execution-and-Debounce#sequential-is-not-a-speaker-playback-detector).
Keep private information out of test messages.
