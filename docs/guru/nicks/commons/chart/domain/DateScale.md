# DateScale

`guru.nicks.commons.chart.domain.DateScale` — module `chart-starter`.

Enum (`DAY`, `WEEK`, `MONTH`, `QUARTER`, `YEAR`) defining how dates are grouped in statistics charts: each constant
truncates a `LocalDate` to the beginning of the corresponding period (in the requested timezone) and can accumulate
[CountByDate](CountByDate.md) counts into a JFreeChart `TimeSeries`.

## Overview

- `truncateToRegularTimePeriod(LocalDate, TimeZone, Locale)` maps a date to a JFreeChart `RegularTimePeriod`:
  `Day`, `Week`, `Month`, `Quarter`, or `Year`.
- `addToTimeSeries(TimeSeries, CountByDate, TimeZone, Locale)` adds a count to the series; if the (truncated) period
  already exists, the count is **summed** with the existing value via `addOrUpdate(...)`.
- Arguments are null-checked (via `ValiDsl.checkNotNull`, with yavi `@ConstraintArguments` meta); counts must be
  finite and non-negative.
- Timezone-aware: truncation converts the date to `00:00:00` in the given `TimeZone` while keeping that zone for
  period boundaries.

## Quick Start

```java
import guru.nicks.commons.chart.domain.CountByDate;
import guru.nicks.commons.chart.domain.DateScale;

import org.jfree.data.time.TimeSeries;

import java.time.LocalDate;
import java.util.Locale;
import java.util.TimeZone;

TimeSeries series = new TimeSeries("Orders per month");

DateScale.MONTH.addToTimeSeries(series,
        CountByDate.builder().date(LocalDate.of(2026, 1, 3)).count(3L).build(),
        TimeZone.getTimeZone("UTC"), Locale.ENGLISH);
DateScale.MONTH.addToTimeSeries(series,
        CountByDate.builder().date(LocalDate.of(2026, 1, 20)).count(5L).build(),
        TimeZone.getTimeZone("UTC"), Locale.ENGLISH);
// both January rows collapsed into one period: series.getValue(0) -> 8
```

## Examples

### Accumulating counts

Several raw rows falling into the same period are merged — no pre-grouping of the input is required:

```java
import guru.nicks.commons.chart.domain.CountByDate;
import guru.nicks.commons.chart.domain.DateScale;

import org.jfree.data.time.TimeSeries;

import java.time.LocalDate;
import java.util.Locale;
import java.util.TimeZone;

TimeSeries series = new TimeSeries("Visits per week");

DateScale.WEEK.addToTimeSeries(series,
        CountByDate.builder().date(LocalDate.of(2026, 1, 5)).count(1L).build(),
        TimeZone.getTimeZone("UTC"), Locale.ENGLISH);
DateScale.WEEK.addToTimeSeries(series,
        CountByDate.builder().date(LocalDate.of(2026, 1, 8)).count(2L).build(),
        TimeZone.getTimeZone("UTC"), Locale.ENGLISH);
// 2026-01-05 and 2026-01-08 are in the same Week period -> single item with value 3
```

### Truncating a date without a series

Use `truncateToRegularTimePeriod(...)` when you need the period itself (e.g. for your own aggregation). For series
work prefer `addToTimeSeries(...)` because it handles duplicate periods smartly.

```java
import guru.nicks.commons.chart.domain.DateScale;

import org.jfree.data.time.RegularTimePeriod;

import java.time.LocalDate;
import java.util.Locale;
import java.util.TimeZone;

RegularTimePeriod period = DateScale.QUARTER.truncateToRegularTimePeriod(
        LocalDate.of(2026, 2, 14), TimeZone.getTimeZone("UTC"), Locale.ENGLISH);
// Q1 2026
```

## Notes

- **Count validation:** `addToTimeSeries(...)` throws `IllegalArgumentException` if the count is negative or not
  finite (`NaN` / infinities). Null arguments (`timeSeries`, `countByDate`, `date`, `timeZone`, `dateLocale`) throw
  as well.
- **Aggregation target:** `addToTimeSeries(...)` is invoked per series in
  [ChartServiceImpl](../impl/ChartServiceImpl.md) — once for the bar dataset, once for the line dataset.
- The enum implements all five constants exhaustively in a `switch`, so adding a new scale is a compile-time event.

## See Also

- [CountByDate](CountByDate.md) — the point type consumed by `addToTimeSeries(...)`
- [CountByDateChartRequest](CountByDateChartRequest.md) — where `dateScale` is chosen per request
- [ChartServiceImpl](../impl/ChartServiceImpl.md) — the caller that populates both datasets
- [ChartService](../service/ChartService.md) — the chart API
- [Module README](../../../../../../README.md)
