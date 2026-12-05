# [Nicks.Guru](https://nicks.guru) Commons Chart Starter

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/chart-starter?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/chart-starter?label=&color=orange&cacheSeconds=10800)

Chart helpers.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 300.* for Spring Boot 3 -->
            <version>400.261119.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>guru.nicks.commons</groupId>
        <artifactId>chart-starter</artifactId>
    </dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-chart-starter/apidocs).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure).

#### `guru.nicks.commons.chart.domain`

| Class                                                                                      | Purpose                                                                                      |
|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| [CountByDate](docs/guru/nicks/commons/chart/domain/CountByDate.md)                         | One data point: a count for a (possibly week/month/year-truncated) date                      |
| [CountByDateChartRequest](docs/guru/nicks/commons/chart/domain/CountByDateChartRequest.md) | Validated request record for PNG chart generation: data, scale, dimensions, locale, titles   |
| [DateScale](docs/guru/nicks/commons/chart/domain/DateScale.md)                             | Day/week/month/quarter/year grouping: truncates dates and accumulates JFreeChart time series |

#### `guru.nicks.commons.chart.impl`

| Class                                                                              | Purpose                                                                                |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| [ArrowNumberAxis](docs/guru/nicks/commons/chart/impl/ArrowNumberAxis.md)           | `NumberAxis` with an arrow at the end of the axis line                                 |
| [ArrowRotatedDateAxis](docs/guru/nicks/commons/chart/impl/ArrowRotatedDateAxis.md) | Rotated date axis with arrow and optional right-aligned axis label                     |
| [ChartServiceImpl](docs/guru/nicks/commons/chart/impl/ChartServiceImpl.md)         | Default `ChartService`: renders count-by-date PNG bar + trend-line charts (JFreeChart) |
| [RotatedDateAxis](docs/guru/nicks/commons/chart/impl/RotatedDateAxis.md)           | `DateAxis` with rotated tick labels, optionally only for dates present in the dataset  |

#### `guru.nicks.commons.chart.service`

| Class                                                                 | Purpose                                                                                     |
|-----------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [ChartService](docs/guru/nicks/commons/chart/service/ChartService.md) | Chart API: `generateCountByDatePngChart(...)` plus overridable colors, fonts, and renderers |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2026 [nicks.guru](https://nicks.guru). All rights reserved.
