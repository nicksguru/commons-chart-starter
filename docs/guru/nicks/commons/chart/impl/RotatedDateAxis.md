# RotatedDateAxis

`guru.nicks.commons.chart.impl.RotatedDateAxis` — module `chart-starter`.

JFreeChart `DateAxis` subclass that rotates its tick labels by a fixed angle (e.g. `-Math.PI / 4` for -45°), making
long and dense date labels readable on the X axis. Optionally, assign a `TimeSeriesCollection` via `setDataset(...)`
and the axis will place ticks **only for the dates actually present in the data** instead of evenly spaced ones.

## Overview

- Constructors accept the rotation angle in radians, optionally with label, `TimeZone`, and `Locale`.
- `setDataset(TimeSeriesCollection)` (Lombok-generated setter): when set, ticks are generated from the dataset's
  unique time periods (`generateTicksFromDataset()`), sorted by date, filtered to the axis range.
- Tick labels are anchored `TOP_RIGHT` / `CENTER_RIGHT` so rotated text aligns with its tick.
- Respects `getDateFormatOverride()`; falls back to `DateFormat.getDateInstance(DateFormat.MEDIUM, locale)` with the
  axis timezone.
- `@EqualsAndHashCode(callSuper = true)` — instances compare including parent `DateAxis` state.

## Quick Start

```java
import guru.nicks.commons.chart.impl.RotatedDateAxis;

import org.jfree.data.time.TimeSeriesCollection;

import java.util.Locale;
import java.util.TimeZone;

RotatedDateAxis xAxis = new RotatedDateAxis(
        "Date", -Math.PI / 4, TimeZone.getTimeZone("UTC"), Locale.ENGLISH);
xAxis.setDataset(dataset); // optional: ticks only for dates in the data
```

## Examples

### Ticks only for dates present in the dataset

Without a dataset, JFreeChart computes evenly spaced ticks. With one, `generateTicksFromDataset()` walks every
series, deduplicates period start milliseconds, skips periods outside `[getMinimumDate(), getMaximumDate()]`, and
sorts the result by date.

```java
import guru.nicks.commons.chart.impl.RotatedDateAxis;

import org.jfree.data.time.TimeSeries;
import org.jfree.data.time.TimeSeriesCollection;

import java.util.Locale;
import java.util.TimeZone;

TimeSeriesCollection dataset = new TimeSeriesCollection(new TimeSeries("counts"), TimeZone.getTimeZone("UTC"));

RotatedDateAxis xAxis = new RotatedDateAxis("Date", -Math.PI / 4, TimeZone.getTimeZone("UTC"), Locale.ENGLISH);
xAxis.setDataset(dataset);
```

This is exactly how [ChartServiceImpl](ChartServiceImpl.md) wires the bar dataset into its
[ArrowRotatedDateAxis](ArrowRotatedDateAxis.md).

### Angle-only constructor

The label, timezone, and locale can be omitted; the angle alone is enough:

```java
import guru.nicks.commons.chart.impl.RotatedDateAxis;

RotatedDateAxis xAxis = new RotatedDateAxis(-Math.PI / 6);
```

## Notes

- **Angle validation:** `IllegalArgumentException` if the rotation angle is `NaN` or infinite; the `TimeZone` /
  `Locale` constructors also reject `null`s (documented by `super`).
- **Angle is in radians:** use `-Math.PI / 4` for -45 degrees — the value JFreeChart receives as the tick rotation.
- **Dataset ticks need an axis range:** when min/max date is `null`, `generateTicksFromDataset()` returns an empty
  list rather than guessing.
- **Rotation applies to horizontal layouts only** — the override hooks into `refreshTicksHorizontal(...)`, i.e. the
  common bottom/top X-axis placements.

## See Also

- [ArrowRotatedDateAxis](ArrowRotatedDateAxis.md) — this axis plus arrow and label-on-right extras
- [ArrowNumberAxis](ArrowNumberAxis.md) — the numeric counterpart for the Y axis
- [ChartServiceImpl](ChartServiceImpl.md) — the consumer configuring the full chart
- [Module README](../../../../../../README.md)
