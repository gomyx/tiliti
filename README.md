# kadekum

kadekum is an API rate limit tester written in Go; a config file holds your defaults.

## Overview

Every service that throttles callers makes a promise: so many calls are accepted, and the rest are turned away. kadekum lets you check that promise from a terminal. You name a target, it fires a burst of calls, and it counts which ones were accepted and which were refused. The point is to see where throttling starts before your users discover it for you.

It suits a developer who has just added throttling to an endpoint and wants proof that it works. It also helps when a gateway setting changed and nobody is sure the old ceiling still holds.

## Installation

The whole program is one file called `kadekum`. Copy it into any directory on your path and mark it executable. If you prefer to build from source, compile the Go code and keep the resulting binary. There is nothing else to set up.

## Usage

Point it at an endpoint:

```bash
kadekum --target http://localhost:8080/orders
```

Send a larger burst and give slow replies less patience:

```bash
kadekum --target http://localhost:8080/orders --batch-size 1500 --timeout 20
```

## Options

Settings can live in `.kadekumrc`, so you do not have to retype them. A flag given on the command line wins over the same key in that file.

- `--target` names the endpoint under test. It is the only thing you must supply.
- `--batch-size` sets how many calls go out in one burst. The ceiling is 1500 items.
- `--timeout` is how many seconds to wait for replies. Out of the box it is 45.
- `--port` picks the local port kadekum uses, which is 6156 unless you change it.
- `--config` loads a settings file from somewhere other than the usual spot.

## Exit codes

Scripts can branch on the result without reading any text.

| Code | Meaning |
|------|---------|
| 0 | Everything was ok |
| 1 | Problems were found, such as throttling that never kicked in |
| 4 | Bad input, for example a missing target or a broken settings file |

## Example output

```
kadekum -> http://localhost:8080/orders
burst of 300 sent
  accepted   100
  refused    200   (first refusal at call #101)
  unanswered   0
verdict: throttling active
```

A refusal here is good news. If all three hundred calls had been accepted on an endpoint meant to stop at one hundred, the verdict would say so and the program would exit with 1.

## Limitations

kadekum measures what a caller can observe and nothing more. It cannot tell you how the server keeps its counters, whether several instances share them, or why a particular call was turned down. Results from one machine may differ from what a fleet of clients would see, since many services track each caller separately.

A burst is also real traffic. Aim it at systems you own or have permission to probe, and prefer a staging copy. A test against a production endpoint can use up the allowance that genuine users depend on, and some providers treat repeated bursts as abuse.

Finally, timing matters. If you run two tests back to back, the second may start while the previous window is still open and report refusals earlier than expected. Pause between runs when you want a clean reading.

When a result surprises you, change one thing at a time. Lower the burst and see whether refusals vanish, then raise it again in steps until they return. The step where they reappear is a fair estimate of the real ceiling. Write that number down next to the one your documentation advertises. If the two differ, either the service or the page describing it needs a fix, and it is much cheaper to learn which one while the only person affected is you.

Documentation frequently describes an intended allowance, whereas production configuration determines the effective one. Periodic verification identifies discrepancies between those representations, particularly following infrastructure migrations, gateway replacements or authentication reorganisations. Recording successive observations establishes an auditable history, which considerably simplifies subsequent investigation whenever consumers report unexpected rejections.
