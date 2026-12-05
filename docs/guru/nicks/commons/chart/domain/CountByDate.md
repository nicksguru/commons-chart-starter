# CountByDate

`guru.nicks.commons.chart.domain.CountByDate` — module `chart-starter`.

Immutable record representing the count of something (e.g. shop orders) for a specific date — possibly truncated to
the beginning of week/month/year, depending on the [DateScale](DateScale.md) used. This is the single data point you
feed into [ChartService](../service/ChartService.md) requests.

## Overview

- Two components: `LocalDate date` and `long count`.
- `Serializable` — so values survive Spring's `@Cacheable` serialization.
- Lombok builder with `toBuilder = true` — derive variants of an existing point cheaply.
- The date is *not* truncated by this record; truncation happens in `DateScale` when the data enters a JFreeChart
  `TimeSeries`.

## Quick Start

```java
import guru.nicks.commons.chart.domain.CountByDate;

import java.time.LocalDate;

CountByDate point = CountByDate.builder()
        .date(LocalDate.of(2026, 1, 15))
        .count(42L)
        .build();
// accessors: point.date(), point.count()
```

## Examples

### Derive a modified copy

`toBuilder()` copies both components; only the changed ones need to be set again.

```java
import guru.nicks.commons.chart.domain.CountByDate;

import java.time.LocalDate;

CountByDate corrected = CountByDate.builder()
        .date(LocalDate.of(2026, 1, 15))
        .count(42L)
        .build()
        .toBuilder()
        .count(43L)
        .build();
// count() -> 43
```

## Notes

- The record itself performs no validation — a negative `count` is rejected later, by
  `DateScale.addToTimeSeries(...)` (which throws `IllegalArgumentException` for negative or non-finite counts).
- `count` is a primitive `long`: it cannot be `null`, and it fits into JFreeChart's numeric series directly.

## See Also

- [CountByDateChartRequest](CountByDateChartRequest.md) — the request record that carries a list of these points
- [DateScale](DateScale.md) — day/week/month/quarter/year grouping applied to `date()`
- [ChartService](../service/ChartService.md) — renders the points as a PNG chart
- [Module README](../../../../../../README.md)
