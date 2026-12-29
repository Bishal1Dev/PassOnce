# PassOnce

A single-use QR visitor pass for one campus location and a limited time.

## Visitor pass workflow

![Reception sets the destination and expiry. Staff scan the pass, check it against the entry rules and record the result.](docs/images/workflow.svg)

## Check-in rules

Only a successful check-in uses the pass. For example, a visitor who presents a valid library pass at the computer lab can still use it at the library before it expires.

![Check-in flowchart showing how the code, pass status and location determine whether to grant entry.](docs/images/check-in.svg)
