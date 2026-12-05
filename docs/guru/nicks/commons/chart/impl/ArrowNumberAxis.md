# ArrowNumberAxis

`guru.nicks.commons.chart.impl.ArrowNumberAxis` — module `chart-starter`.

JFreeChart `NumberAxis` subclass that draws a small arrow at the end of the axis line (10 px, pointing away from the
plot), giving charts a clean 'measurement axis' look. Use it as a drop-in replacement for `NumberAxis` — that is
exactly what [ChartServiceImpl](ChartServiceImpl.md) does for the Y axis.

## Overview

- Nested enum `ArrowDirection`: `VERTICAL` (default — arrow at the top of the axis line) or `HORIZONTAL` (arrow at
  the right end).
- Four constructors: no-arg, with label, with direction, with both label and direction.
- `getArrowDirection()` exposes the configured direction.
- Arrow is drawn right after `super.draw(...)` using the axis's own line paint and stroke, restoring the original
  graphics state afterwards.

## Quick Start

```java
import guru.nicks.commons.chart.impl.ArrowNumberAxis;

ArrowNumberAxis yAxis = new ArrowNumberAxis("Orders"); // vertical arrow, as for a Y axis
```

## Examples

### Horizontal arrow

For an X-positioned numeric axis (or any rotated layout) pick `ArrowDirection.HORIZONTAL`:

```java
import guru.nicks.commons.chart.impl.ArrowNumberAxis;

ArrowNumberAxis xAxis = new ArrowNumberAxis("Width", ArrowNumberAxis.ArrowDirection.HORIZONTAL);
```

### Direction-only constructor

```java
import guru.nicks.commons.chart.impl.ArrowNumberAxis;

ArrowNumberAxis yAxis = new ArrowNumberAxis(ArrowNumberAxis.ArrowDirection.VERTICAL);
```

### Full axis styling (as done by ChartServiceImpl)

The arrow inherits `getAxisLinePaint()` / `getAxisLineStroke()`, so the usual axis styling applies unchanged:

```java
import guru.nicks.commons.chart.impl.ArrowNumberAxis;

import java.awt.Color;
import java.awt.Font;

ArrowNumberAxis yAxis = new ArrowNumberAxis("Orders");
yAxis.setAxisLinePaint(Color.GRAY);
yAxis.setTickLabelFont(new Font("Segoe UI", Font.PLAIN, 10));
```

## Notes

- **Default direction is `VERTICAL`:** the arrow points up from the top of the axis line (down if the axis sits on
  the top edge); `HORIZONTAL` points right from the right end.
- The arrow extends ~10 px beyond the data area, so leave some chart padding — `ChartServiceImpl` already does via
  `ChartService.DEFAULT_CHART_PADDING`.
- No new configuration keys are introduced beyond the inherited `NumberAxis` API.

## See Also

- [ArrowRotatedDateAxis](ArrowRotatedDateAxis.md) — the date-axis sibling with the same arrow styling
- [RotatedDateAxis](RotatedDateAxis.md) — rotated tick labels for the X axis
- [ChartServiceImpl](ChartServiceImpl.md) — uses this class for the Y axis
- [Module README](../../../../../../README.md)
