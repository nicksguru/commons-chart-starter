# ArrowRotatedDateAxis

`guru.nicks.commons.chart.impl.ArrowRotatedDateAxis` — module `chart-starter`.

Extends [RotatedDateAxis](RotatedDateAxis.md) with two extras: an arrow at the end of the axis line and an optional
`labelOnRight` mode that repositions the axis label under the arrow instead of centering it. This is the X axis
[ChartServiceImpl](ChartServiceImpl.md) builds for count-by-date charts.

## Overview

- Rotation logic (angled tick labels, dataset-driven ticks) is inherited from
  [RotatedDateAxis](RotatedDateAxis.md) — pass e.g. `-Math.PI / 4` for -45°.
- Nested enum `ArrowDirection`: `VERTICAL`, `HORIZONTAL`, or `AUTO` (default — chosen from the axis edge: top/bottom
  edge → horizontal arrow, left/right edge → vertical one).
- `labelOnRight = true` temporarily hides the default label, draws the axis, then paints the label right-aligned
  inside the data area, just below the arrow.
- Seven constructors: from `(rotationAngle)` up to `(label, rotationAngle, timeZone, locale, labelOnRight,
  arrowDirection)`; getters `isLabelOnRight()` and `getArrowDirection()`.

## Quick Start

```java
import guru.nicks.commons.chart.impl.ArrowRotatedDateAxis;

import org.jfree.data.time.TimeSeriesCollection;

import java.util.Locale;
import java.util.TimeZone;

TimeSeriesCollection dataset = /* bar dataset */ null;

ArrowRotatedDateAxis xAxis = new ArrowRotatedDateAxis(
        "Date", -Math.PI / 4, TimeZone.getTimeZone("UTC"), Locale.ENGLISH, true);
xAxis.setDataset(dataset); // ticks only for dates present in the data
```

## Examples

### Constructor matrix

All overloads default to `labelOnRight = false` and `ArrowDirection.AUTO`; the last two add each option, and the
final one combines them.

```java
import guru.nicks.commons.chart.impl.ArrowRotatedDateAxis;

import java.util.Locale;
import java.util.TimeZone;

TimeZone tz = TimeZone.getTimeZone("UTC");
Locale locale = Locale.ENGLISH;

new ArrowRotatedDateAxis(-Math.PI / 4);
new ArrowRotatedDateAxis("Date", -Math.PI / 4);
new ArrowRotatedDateAxis("Date", -Math.PI / 4, tz);
new ArrowRotatedDateAxis("Date", -Math.PI / 4, tz, locale);
new ArrowRotatedDateAxis("Date", -Math.PI / 4, tz, locale, true);                 // label on right
new ArrowRotatedDateAxis("Date", -Math.PI / 4, tz, locale,
        ArrowRotatedDateAxis.ArrowDirection.HORIZONTAL);                          // forced direction
new ArrowRotatedDateAxis("Date", -Math.PI / 4, tz, locale, true,
        ArrowRotatedDateAxis.ArrowDirection.AUTO);                                // both options
```

### Reading back the configuration

```java
import guru.nicks.commons.chart.impl.ArrowRotatedDateAxis;

ArrowRotatedDateAxis xAxis = new ArrowRotatedDateAxis("Date", -Math.PI / 4);

boolean labelOnRight = xAxis.isLabelOnRight();          // false
ArrowRotatedDateAxis.ArrowDirection dir = xAxis.getArrowDirection(); // AUTO
```

## Notes

- **`AUTO` resolution:** horizontal arrow for `RectangleEdge.TOP` / `BOTTOM` axes, vertical otherwise — evaluated at
  draw time, so the same axis instance works on any edge.
- **`labelOnRight` only affects horizontal edges:** the label is repositioned only when the axis draws on the top or
  bottom edge; the label text itself is painted with the axis's own label font/paint.
- **Label hide/restore trick:** during `draw(...)` the label is set to `null` and restored afterwards — thread-safety
  of concurrent `draw` calls on a shared instance is therefore not guaranteed.
- The arrow (~10 px beyond the data area, drawn with the axis line paint/stroke) needs chart padding;
  [ChartServiceImpl](ChartServiceImpl.md) reserves it via `ChartService.DEFAULT_CHART_PADDING`.

## See Also

- [RotatedDateAxis](RotatedDateAxis.md) — the rotated-tick base class
- [ArrowNumberAxis](ArrowNumberAxis.md) — arrowed numeric axis for the Y side
- [ChartServiceImpl](ChartServiceImpl.md) — the consumer (rotation `-Math.PI / 4`, `labelOnRight = true`)
- [Module README](../../../../../../README.md)
