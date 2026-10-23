<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/JordanSamhi/AndroLog/images/androlog-logo.png" width="560" alt="AndroLog — Android execution analysis">
</p>

**Instrument an APK. Exercise the app. See what executed.**

AndroLog measures Android code coverage and records dynamic call relationships directly from APK bytecode. You do not need the application's Java or Kotlin source. Its standalone HTML report combines coverage totals, a package browser, continuous class listings, and an interactive dynamic call graph.

**New here?** Follow [Installation](https://github.com/JordanSamhi/AndroLog/wiki/Installation), then [Quick Start](https://github.com/JordanSamhi/AndroLog/wiki/Quick-Start). With `--capture`, one command instruments, signs, installs, and launches the app, captures its logs, and generates reports when you finish testing.

```mermaid
flowchart LR
    A[Original APK] --> B[Instrument and sign]
    B --> C[Run on a device or emulator]
    C --> D[Runtime log]
    A --> E[Build coverage baseline]
    D --> F[HTML and JSON reports]
    E --> F
```

## Explore the reports

### Coverage explorer

Browse packages, select a class, and scroll through its Jimple listing. Green statements were observed; red statements were not observed in the supplied logs. Click statistics to filter methods or Android components.

[![Coverage explorer showing package navigation and a continuous class listing](https://raw.githubusercontent.com/wiki/JordanSamhi/AndroLog/images/coverage-report.png)](https://raw.githubusercontent.com/wiki/JordanSamhi/AndroLog/images/coverage-report.png)

### Dynamic call graph

Start from the manifest's launcher activity, select a class, and highlight a method's incoming and outgoing calls. Solid edges have a confirmed callee entry. Dashed edges retain the declared target without entry confirmation; this also includes constructors and uninstrumented framework methods.

[![Dynamic call graph showing the launcher activity and a confirmed interface dispatch](https://raw.githubusercontent.com/wiki/JordanSamhi/AndroLog/images/dynamic-call-graph.png)](https://raw.githubusercontent.com/wiki/JordanSamhi/AndroLog/images/dynamic-call-graph.png)

Both screenshots come from an instrumented Android demonstration app running on an emulator. They are examples of the actual report interface.

## Find the right guide

| I want to… | Start here |
| --- | --- |
| Build AndroLog and configure signing | [Installation](https://github.com/JordanSamhi/AndroLog/wiki/Installation) |
| Produce my first report | [Quick Start](https://github.com/JordanSamhi/AndroLog/wiki/Quick-Start) |
| Run an interactive or timed capture | [Capture](https://github.com/JordanSamhi/AndroLog/wiki/Capture) |
| Control installation, logging, and reporting myself | [Manual Workflow](https://github.com/JordanSamhi/AndroLog/wiki/Manual-Workflow) |
| Understand what coverage measures | [Coverage](https://github.com/JordanSamhi/AndroLog/wiki/Coverage) |
| Navigate code, statistics, and graph views | [HTML Report](https://github.com/JordanSamhi/AndroLog/wiki/HTML-Report) |
| Understand polymorphism and dashed edges | [Dynamic Call Graph](https://github.com/JordanSamhi/AndroLog/wiki/Dynamic-Call-Graph) |
| Look up a flag or exit code | [CLI Reference](https://github.com/JordanSamhi/AndroLog/wiki/CLI-Reference) |
| Process results in my own scripts | [JSON and Logs](https://github.com/JordanSamhi/AndroLog/wiki/JSON-and-Logs) |
| Diagnose an unexpected result | [Troubleshooting](https://github.com/JordanSamhi/AndroLog/wiki/Troubleshooting) |
| Understand the implementation or contribute | [Development](https://github.com/JordanSamhi/AndroLog/wiki/Development) |

## What a run tells you

Coverage and call relationships describe the execution recorded in your logs. Unobserved code may still be reachable, and missing logs can omit executed code. Statement coverage measures arrival at eligible bytecode statements; it does not measure branch outcomes, successful completion, or execution frequency.

AndroLog is developed by [Jordan Samhi](https://github.com/JordanSamhi) and distributed under the [GNU LGPL v2.1](https://github.com/JordanSamhi/AndroLog/blob/main/LICENSE). Questions and reproducible problems can be raised in the [issue tracker](https://github.com/JordanSamhi/AndroLog/issues).
