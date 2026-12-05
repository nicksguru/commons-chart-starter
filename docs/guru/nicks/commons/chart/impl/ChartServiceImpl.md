# ChartServiceImpl

`guru.nicks.commons.chart.impl.ChartServiceImpl` — module `chart-starter`.

Default [ChartService](../service/ChartService.md) implementation: validates the request, populates two JFreeChart
time series (bars + trend line) via [DateScale](../domain/DateScale.md), styles the whole chart (legend, rotated
X axis, integer Y axis, gradient bars with value labels), and writes a PNG with antialiasing to the given stream.
Every styling step is a `protected` method you can override.

## Overview

- `generateCountByDatePngChart(request, outputStream)` — the only public method; validates the
  [CountByDateChartRequest](../domain/CountByDateChartRequest.md) with `AnnotationValidator` first, so constraint
  violations fail fast before rendering.
- Bar dataset (index 0) and line dataset (index 1) are separate `TimeSeriesCollection`s — named after
  `request.yAxisLabel()` and `request.trendTitle()` respectively — which is what allows different renderers.
- `configureChartBackground`, `configurePlot`, `configureXaxis`, `configureYaxis`,
  `configureBarDatasetRenderer(NumberFormat)`, `configureLineDatasetRenderer`, `renderChartAsPng` are protected
  hooks; colors/fonts/paddings come from the overridable [ChartService](../service/ChartService.md) defaults.
- X axis is an [ArrowRotatedDateAxis](ArrowRotatedDateAxis.md) (labels rotated by `-Math.PI / 4`, ticks only for
  dates present in the data); Y axis is an [ArrowNumberAxis](ArrowNumberAxis.md) with integer tick units.
- Renders via `chart.createBufferedImage(width, height)` + `ChartUtils.writeBufferedImageAsPNG(...)`, flushing the
  image afterwards; antialiasing is enabled for both shapes and text.

## Quick Start

```java
import guru.nicks.commons.chart.impl.ChartServiceImpl;
import guru.nicks.commons.validation.AnnotationValidator;

import org.springframework.stereotype.Service;

@Service
public class OrderChartService extends ChartServiceImpl {

    public OrderChartService(AnnotationValidator annotationValidator) {
        super(annotationValidator);
    }

}
```

Then render (request building shown in [CountByDateChartRequest](../domain/CountByDateChartRequest.md)):

```java
import guru.nicks.commons.chart.domain.CountByDateChartRequest;

import java.io.IOException;
import java.io.OutputStream;

public void render(ChartServiceImpl chartService, CountByDateChartRequest request, OutputStream out)
        throws IOException {
    chartService.generateCountByDatePngChart(request, out);
}
```

## Examples

### Rendering pipeline (what one call produces)

The generated chart contains, in order: a legend moved to the top edge, gradient-painted bars with formatted value
labels on top, a rose-red trend line with diamond markers, rotated X-axis date labels (locale-aware, timezone-aware,
e.g. `Jan 1, 2026` with `DateFormat.MEDIUM`), and integer-only Y ticks. All colors/fonts are taken from the
[ChartService](../service/ChartService.md) default getters, so overriding any of them reshapes the output.

```java
import guru.nicks.commons.chart.impl.ChartServiceImpl;
import guru.nicks.commons.validation.AnnotationValidator;

import java.awt.Color;

public class DarkChartService extends ChartServiceImpl {

    public DarkChartService(AnnotationValidator annotationValidator) {
        super(annotationValidator);
    }

    @Override
    public Color getBackgroundColor() {
        return Color.DARK_GRAY;
    }

}
```

### Overriding a rendering stage

The protected methods receive live JFreeChart objects, so you can add custom touches around the standard pipeline:

```java
import guru.nicks.commons.chart.impl.ChartServiceImpl;
import guru.nicks.commons.validation.AnnotationValidator;
import org.jfree.chart.plot.XYPlot;

public class NoGridChartService extends ChartServiceImpl {

    public NoGridChartService(AnnotationValidator annotationValidator) {
        super(annotationValidator);
    }

    @Override
    protected void configurePlot(XYPlot plot) {
        super.configurePlot(plot);
        plot.setDomainGridlinesVisible(false);
        plot.setRangeGridlinesVisible(false);
    }

}
```

## Notes

- **Validation happens inside the render call:** `annotationValidator.validate(request)` applies Jakarta Bean
  Validation including nested collections, with `ValidationException` on violations — the
  [CountByDateChartRequest](../domain/CountByDateChartRequest.md) constraints are enforced here, not at build time.
- **`AnnotationValidator` dependency:** the constructor requires it (`@NonNull`, checked at runtime) and it is
  auto-configured as a bean by the `commons-utils` module — the chart module itself registers no beans.
- **Date formatting trap:** the X-axis `DateFormat` override gets `setTimeZone(timeZone)` applied explicitly,
  because JFreeChart date axes default to UTC otherwise.
- **Legend placement:** the legend is moved to the top and the chart padding is increased so the rotated X-axis
  labels do not collide with it.
- **Line renderer:** `createLineDatasetRenderer()` returns `XYLineAndShapeRenderer` (not `XYSplineRenderer`) —
  spline waves overshoot the plot area and suggest trends that the data does not support; shape configuration is
  skipped with a warning if a substituted renderer is not an `XYLineAndShapeRenderer`.
- **Not thread-safe per instance:** the Y-axis tick formatter (`NumberFormat.getIntegerInstance(...)`) is created
  per call, but JFreeChart objects themselves are not designed for concurrent rendering.

## See Also

- [ChartService](../service/ChartService.md) — the interface and all default styling knobs
- [CountByDateChartRequest](../domain/CountByDateChartRequest.md) — request record with its constraints
- [DateScale](../domain/DateScale.md) — how data points land in the two time series
- [ArrowRotatedDateAxis](ArrowRotatedDateAxis.md), [ArrowNumberAxis](ArrowNumberAxis.md) — the custom axes used
- [RotatedDateAxis](RotatedDateAxis.md) — rotation + dataset-driven tick logic underneath
- [Module README](../../../../../../README.md)
