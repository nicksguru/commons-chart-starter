# ChartService

`guru.nicks.commons.chart.service.ChartService` — module `chart-starter`.

Public API of the chart module: render a [CountByDateChartRequest](../domain/CountByDateChartRequest.md) as a PNG
count-by-date chart (bars plus a trend line), with every color, font, padding, and renderer tweak exposed as an
overridable default method. Reach for it when you need a good-looking time-series PNG without hand-crafting
JFreeChart code — or when you want to re-skin the default look.

## Overview

- One rendering method: `generateCountByDatePngChart(CountByDateChartRequest, OutputStream) throws IOException`.
- Size/data limits as constants: `MIN_IMAGE_DIMENSION` (30), `MAX_IMAGE_DIMENSION` (2000), `MAX_DATA_POINTS` (1000).
- Visual defaults as `DEFAULT_*` constants plus matching `default` getters — override just what you need:
  `getFontName()` (`Segoe UI`), `getTitleFontSize()` (18), `getBarColorPrimary()` (indigo), `getBarColorSecondary()`
  (violet), `getLineColor()` (rose-red), `getBackgroundColor()`, `getGridLineColor()`, `getPointShape()`, etc.
- `createBarDatasetRenderer()` / `createLineDatasetRenderer()` factory hooks: swap the renderer implementations
  (defaults: `XYBarRenderer` with `getBarMargin()`, and `XYLineAndShapeRenderer`).

## Quick Start

Declare the implementation as a bean (the module provides no auto-configuration):

```java
import guru.nicks.commons.chart.impl.ChartServiceImpl;
import guru.nicks.commons.chart.service.ChartService;
import guru.nicks.commons.validation.AnnotationValidator;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ChartConfig {

    @Bean
    public ChartService chartService(AnnotationValidator annotationValidator) {
        return new ChartServiceImpl(annotationValidator);
    }

}
```

Render a chart (request building shown in [CountByDateChartRequest](../domain/CountByDateChartRequest.md)):

```java
import guru.nicks.commons.chart.domain.CountByDateChartRequest;
import guru.nicks.commons.chart.service.ChartService;

import java.io.IOException;
import java.io.OutputStream;

public class ChartExporter {

    private final ChartService chartService;

    public ChartExporter(ChartService chartService) {
        this.chartService = chartService;
    }

    public void export(CountByDateChartRequest request, OutputStream outputStream) throws IOException {
        chartService.generateCountByDatePngChart(request, outputStream);
    }

}
```

## Examples

### Re-branding the look

Every visual aspect is a `default` method — subclass the implementation (or the interface) and override only what
differs from the defaults:

```java
import guru.nicks.commons.chart.impl.ChartServiceImpl;
import guru.nicks.commons.validation.AnnotationValidator;

import java.awt.Color;

public class BrandedChartService extends ChartServiceImpl {

    public BrandedChartService(AnnotationValidator annotationValidator) {
        super(annotationValidator);
    }

    @Override
    public Color getBarColorPrimary() {
        return new Color(0x1E, 0x88, 0xE5); // blue bars instead of indigo
    }

    @Override
    public String getFontName() {
        return "Arial";
    }

}
```

### Replacing a renderer

`createLineDatasetRenderer()` returns an `XYItemRenderer` — the Javadoc warns that `XYSplineRenderer` is deliberately
*not* used because its waves overshoot the chart boundary and hint at non-existent trends.

```java
import guru.nicks.commons.chart.impl.ChartServiceImpl;
import guru.nicks.commons.validation.AnnotationValidator;
import org.jfree.chart.renderer.xy.XYItemRenderer;

public class SmoothChartService extends ChartServiceImpl {

    public SmoothChartService(AnnotationValidator annotationValidator) {
        super(annotationValidator);
    }

    @Override
    public XYItemRenderer createLineDatasetRenderer() {
        return super.createLineDatasetRenderer(); // plug in any custom renderer here
    }

}
```

### Key constants

| Constant | Value | Meaning |
|---|---|---|
| `MIN_IMAGE_DIMENSION` | 30 | lower bound for width/height |
| `MAX_IMAGE_DIMENSION` | 2000 | upper bound for width/height |
| `MAX_DATA_POINTS` | 1000 | maximum `data` size of a request |
| `DEFAULT_FONT_NAME` | `Segoe UI` | font family for all chart text |
| `DEFAULT_BAR_COLOR_PRIMARY` | `new Color(99, 102, 241)` | gradient start (indigo) |
| `DEFAULT_BAR_COLOR_SECONDARY` | `new Color(139, 92, 246)` | gradient end (violet) |
| `DEFAULT_LINE_COLOR` | `new Color(244, 63, 94)` | trend line color (rose-red) |
| `DEFAULT_TITLE_FONT_SIZE` | 18 | chart title font size |
| `DEFAULT_BAR_MARGIN` | 0.7 | margin factor passed to `XYBarRenderer` |

## Notes

- **`DEFAULT_POINT_SHAPE` is a shared singleton** (a 4-point diamond `Polygon`) — must not be modified, because the
  same instance is handed out by `getPointShape()`.
- The interface carries no Spring annotations and the module ships no auto-configuration — register
  [ChartServiceImpl](../impl/ChartServiceImpl.md) (or your subclass) as a bean yourself; it only needs an
  `AnnotationValidator` (provided as a bean by the `commons-utils` auto-configuration).
- Legend and chart padding defaults (`DEFAULT_LEGEND_PADDING`, `DEFAULT_CHART_PADDING`) reserve room for the rotated
  X-axis labels of the rendered chart.

## See Also

- [ChartServiceImpl](../impl/ChartServiceImpl.md) — the default implementation and its rendering pipeline
- [CountByDateChartRequest](../domain/CountByDateChartRequest.md) — the request record
- [DateScale](../domain/DateScale.md) — date grouping used during rendering
- [Module README](../../../../../../README.md)
