# graf

`graf` is Ject's plotting library. It creates portable SVG charts for documents and
reports, and native interactive chart widgets for JGUI desktop windows.

The common path is short: pass arrays and options, then either save an SVG or display
a plot in a native window.

## Install

From your application directory, run `ject add graf --git https://github.com/riffifi/ject-graf --tag v0.2.0`. Ject records the resolved revision. Then review JGUI and allow it in `Ject.toml`:

```toml
[security]
trusted-native = ["jgui"]
```

Import it and make a chart:

```ject
import "graf" as graf

let chart = graf.line([12, 19, 7, 24], {
    title: "Response time (ms)",
    labels: ["10:00", "10:01", "10:02", "10:03"]
})
graf.save("response-time.svg", chart)
```

For measurements with uncertainty, pass the lower and upper y values for
each point. The bounds can be asymmetric and must enclose the measurement.

```ject
import "graf" as graf

graf.save("latency-intervals.svg", graf.errorbar(
    [1, 2, 3], [62, 80, 73], [57, 72, 69], [68, 96, 84],
    {title: "Latency by run (ms)", labels: ["Baseline", "Canary", "Current"]}
))
```

## Chart types

| Function | Use it for |
|---|---|
| `graf.line(values, options={})` | A single trend over an ordered sequence |
| `graf.plot(series, options={})` | Comparing up to eight named numeric series |
| `graf.scatter(x, y, options={})` | Relationships between paired measurements |
| `graf.errorbar(x, y, lower, upper, options={})` | Paired measurements with asymmetric uncertainty intervals |
| `graf.area(values, options={})` | A filled trend relative to zero |
| `graf.bar(values, labels=[], options={})` | Comparing categories, including negative values |
| `graf.histogram(values, bins=10, options={})` | Seeing the distribution of numeric samples |
| `graf.pie(values, labels=[], options={})` | Showing non-negative parts of a whole |
| `graf.boxplot(groups, labels=[], options={})` | Comparing medians, quartiles, and ranges |
| `graf.heatmap(matrix, options={})` | Exploring a rectangular grid of numeric values |
| `graf.sparkline(values, width=160, height=40, color="#4f86f7")` | A compact, axis-free inline trend |

### Multiple series

`plot` takes dictionaries with a `values` array and optional `name` and `color`.
Colors rotate through a built-in palette when omitted:

```ject
let chart = graf.plot([
    {name: "CPU", values: [21, 33, 28, 42]},
    {name: "Memory", values: [38, 41, 45, 50], color: "#228833"}
], {
    title: "Resource usage",
    labels: ["10:00", "10:01", "10:02", "10:03"]
})
graf.save("resources.svg", chart)
```

### Other examples

```ject
let relationship = graf.scatter([1, 2, 3], [3, 1, 4], {title: "Measurements"})
let distribution = graf.histogram([1, 2, 2, 3, 5, 8, 13], 4)
let shares = graf.pie([4, 3, 2], ["North", "South", "West"])
let groups = graf.boxplot([[1, 2, 3, 4, 5], [2, 3, 8, 10]], ["Control", "Trial"])
let matrix = graf.heatmap([[1, 2, 3], [4, 5, 6]], {title: "Scores"})
```

## Native desktop windows

`graf.window` opens a native JGUI window with an interactive multi-series line chart.
Wheel/trackpad scrolling zooms, dragging pans, and the `+`, `-`, and `0` keys zoom or
reset the view:

```ject
import "graf" as graf

graf.window("System metrics", [
    {name: "CPU", values: [21, 33, 28, 42, 37]},
    {name: "Memory", values: [38, 41, 45, 50, 48]}
], {
    title: "Resource usage",
    labels: ["10:00", "10:01", "10:02", "10:03", "10:04"],
    width: 900,
    height: 520,
    theme: "metro-dark"
})
```

For applications that manage their own JGUI window, `graf.widget(id, series, options)`
returns a native plot widget description that can be included in a reactive JGUI view.
`graf.bar_widget` and `graf.scatter_widget` create native bar and scatter widgets.
Hover data points to reveal values. Pan/zoom state is held by the native UI and does
not trigger a Ject callback or rebuild the view.

The native JGUI backend currently supports line, scatter, and bar charts with up to
eight series and 1000 samples per series. The SVG API above also includes area, pie,
histogram, boxplot, heatmap, and sparkline charts. Native rendering parity for every
SVG chart type is still in progress.

## Options and limits

Standard chart options are `title`, `width`, and `height`. `color` is used by line,
scatter, area, bar, histogram, and boxplot charts. `labels` are used by line, plot,
area, scatter (one label per point), bar, pie, and boxplot.
Charts default to 720 x 400 pixels and accept widths from 240 to 2000 and heights
from 160 to 1200. `plot` and `pie` require at least 320 pixels of width; boxplots
require at least 280 pixels. Colors must be six-digit hexadecimal strings. SVG text
is escaped before it is added to the output. Characters forbidden by XML 1.0
are replaced with `�`.

Numeric arrays may contain up to 1000 finite values, each within +/- 1e15.
Multi-series plots accept 1-8 series with equal-length arrays. Pie charts accept only
non-negative values and limit slices to the available legend height. Boxplots accept
1-24 groups. Heatmaps accept rectangular matrices up to 40 x 40. Invalid input raises
an error rather than emitting a misleading chart.

SVG chart functions return text. `graf.save(path, svg)` writes that text to a file.
`graf.window` and native widgets use JGUI's desktop renderer; those native charts are
not SVGs and cannot be saved with `graf.save`.

## Run the examples and tests

From this directory:

```sh
ject test
ject "$(pwd)/examples/quickstart.ject"
```

The quickstart writes SVG examples into the current directory. Run
`ject "$(pwd)/examples/native_window.ject"` to open the native interactive demo.

## Report from a TSV file

From the Graf checkout, run `ject install`, then
`ject examples/tsv_report.ject measurements.tsv report.svg`. Each nonblank
input row contains a label, a tab, and a number. The tool reports malformed
rows with their line number and writes the SVG after validating the entire file.
