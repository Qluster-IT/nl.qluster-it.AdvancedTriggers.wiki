# Advanced Triggers

Want several buttons or sensors to use the same Flow logic? Advanced Triggers lets you give that logic a name, start it from other Flows, and send useful values along with the request.

You can pass text, numbers, and yes/no values. You can also limit repeated requests, run requests one after another, or send results back to the Flow that started the work.

## I want to...

| I want to... | Start here |
| --- | --- |
| Start a named Flow for the first time | [Getting started](Getting-Started) |
| Choose the right card size | [Values and returned results](Values-and-Returns) |
| Stop a burst of repeated requests | [Execution options](Execution-and-Debounce) |
| Run requests one after another | [Sequential example](Examples#run-requests-one-after-another) |
| Get an answer back from another Flow | [Return-value example](Examples#send-a-result-back) |
| Find every card | [All Flow cards](Flows) |
| Fix missing names or empty results | [Troubleshooting](Troubleshooting) |

## Before you start

Install [Advanced Triggers](https://homey.app/a/nl.qluster-it.AdvancedTriggers/) on a compatible Homey Pro. The current manifest requires Homey 5.0.0 or newer and supports the local platform.

Use Advanced Flow for the examples that connect returned output tags to later cards. All configuration is inside the Flow cards: choose a name, a card size, and the execution options.

This manual describes the 1.6.3 source. Waiting, sequential execution, and returned results depend on Homey's Flow engine. [Historical Homey Pro 2023 issues](Execution-and-Debounce#homey-model-and-firmware-differences) are not presented as a verified restriction on every current firmware; test the small examples on your own Homey.

## How it works

```text
Your button or sensor
  -> Start Flowcard: named request + values
  -> This Flowcard started: same name
  -> your shared actions
  -> optional Return to: result + Return ID
```

A **tag**, also called a token, is a value you drag from one card into another card's field. You do not need to write a script to use these cards.

## Help

- [Community topic](https://community.homey.app/t/65651)
- [Report an issue](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers/issues)
- [App source](https://github.com/Qluster-IT/nl.qluster-it.AdvancedTriggers)