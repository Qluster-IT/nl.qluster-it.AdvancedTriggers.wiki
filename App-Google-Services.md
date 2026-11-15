# Google Services integration

[Home](Home) · [Timing and queues](Execution-and-Debounce)

This optional connection lets several triggers send announcement text to one
receiving Flow. Google Services generates the speech URL; a compatible player
must play it. Neither app is a speaker-playback detector.

## Set up and test

1. Make [Google Services' plain-text announcement](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/wiki/Flow-Examples#play-an-announcement)
   work, including its player route.
2. Create [one Advanced Triggers receiver](Getting-Started).
3. Connect its **Text 1** token to the speech card's **Text** field.
4. Send a short harmless message and check that the receiving Flow generates
   and plays the speech.

For queued messages, read [Sequential timing](Execution-and-Debounce#sequential-is-not-a-speaker-playback-detector)
and Google's [sound-before-speech example](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/wiki/Flow-Examples#play-a-sound-before-speech).
A waiting speech condition uses estimated duration, not actual player feedback.
Test your firmware and destination before relying on announcement order.
