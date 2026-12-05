# CountByDateChartRequest

`guru.nicks.commons.chart.domain.CountByDateChartRequest` — module `chart-starter`.

Validated request record describing a count-by-date PNG chart: the data points, their time scale, image dimensions,
locale/timezone for date formatting, and all chart texts (title, trend legend name, axis labels). Build one and hand
it to `ChartService.generateCountByDatePngChart(...)`.

## Overview

- Lombok builder with `toBuilder = true` on top of an immutable record.
- Jakarta Bean Validation constraints document (and, via `AnnotationValidator` inside `ChartServiceImpl`, enforce)
  the limits: `data` size ≤ `ChartService.MAX_DATA_POINTS` (1000), width/height within
  `[ChartService.MIN_IMAGE_DIMENSION, ChartService.MAX_IMAGE_DIMENSION]` (30..2000), `@NotNull` objects, `@NotBlank`
  texts.
- `dateScale` decides how `CountByDate.date()` values are grouped; `timeZone` + `dateLocale` apply to both grouping
  and axis label formatting.

## Quick Start

```java
import guru.nicks.commons.chart.domain.CountByDate;
import guru.nicks.commons.chart.domain.CountByDateChartRequest;
import guru.nicks.commons.chart.domain.DateScale;

import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.time.LocalDate;
import java.util.List;
import java.util.Locale;
import java.util.TimeZone;

CountByDateChartRequest request = CountByDateChartRequest.builder()
        .data(List.of(
                CountByDate.builder().date(LocalDate.of(2026, 1, 1)).count(3L).build(),
                CountByDate.builder().date(LocalDate.of(2026, 1, 2)).count(5L).build()))
        .dateScale(DateScale.DAY)
        .timeZone(TimeZone.getTimeZone("UTC"))
        .width(800)
        .height(400)
        .dateLocale(Locale.ENGLISH)
        .chartTitle("Orders per day")
        .trendTitle("Trend")
        .xAxisLabel("Date")
        .yAxisLabel("Orders")
        .build();

ByteArrayOutputStream png = new ByteArrayOutputStream();
// chartService.generateCountByDatePngChart(request, png);
```

## Examples

### Request fields

| Field | Type | Constraint |
|---|---|---|
| `data` | `List<CountByDate>` | `@NotNull`, `@Size(max = ChartService.MAX_DATA_POINTS)` (1000) |
| `dateScale` | `DateScale` | `@NotNull` — `DAY`, `WEEK`, `MONTH`, `QUARTER`, or `YEAR` |
| `timeZone` | `TimeZone` | `@NotNull` — used for date truncation and axis formatting |
| `width`, `height` | `int` | `[ChartService.MIN_IMAGE_DIMENSION, ChartService.MAX_IMAGE_DIMENSION]` = 30..2000 px |
| `dateLocale` | `Locale` | `@NotNull` — month/day names on the X axis, integer grouping of Y labels |
| `chartTitle` | `String` | `@NotBlank` |
| `trendTitle` | `String` | `@NotBlank` — legend entry of the trend line |
| `xAxisLabel`, `yAxisLabel` | `String` | `@NotBlank`; the Y label also names the bar series |

### Derive a variant (e.g. another size)

```java
import guru.nicks.commons.chart.domain.CountByDateChartRequest;

CountByDateChartRequest wide = request.toBuilder()
        .width(1600)
        .height(600)
        .build();
```

## Notes

- Validation is not triggered by the record itself — `ChartServiceImpl.generateCountByDatePngChart(...)` calls
  `annotationValidator.validate(request)` (Jakarta Bean Validation, including nested collections) before rendering,
  so invalid fields surface as a validation exception at generation time.
- Dates are *not* pre-grouped: pass raw daily rows and let `dateScale` truncate them (the series accumulates counts
  landing in the same period).
- `trendTitle` becomes the legend text of the line dataset; `yAxisLabel` becomes the legend text of the bar dataset.

## See Also

- [CountByDate](CountByDate.md) — the data points listed in `data()`
- [DateScale](DateScale.md) — semantics of `dateScale()`
- [ChartService](../service/ChartService.md) — the rendering entry point
- [ChartServiceImpl](../impl/ChartServiceImpl.md) — default implementation with its validation call
- [Module README](../../../../../../README.md)
