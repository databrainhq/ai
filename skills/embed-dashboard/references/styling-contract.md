# Embed styling contract

## Theme Editor fields

Use these paths for edits in the Theme Editor and Bryn. Before using new fields in the web component, check the [plugin requirement](https://docs.usedatabrain.com/developer-docs/customize-embed/versioning#the-version-you-have) and the installed plugin types. A dark value is available for rows marked yes.

`chart.gradient` is optional. Set `enabled: true` and supply both `startColor` and `endColor` as hex colors (`#rgb`, `#rrggbb`, or `#rrggbbaa`). The default direction is `bottom`, where the end color sits. The gradient fills the first series of a bar-family chart in both designs. A metric's existing `customSettings.gradients` takes precedence, and per-bar random colors still win. Missing or invalid colors keep the palette. Saved dark overrides may set `general.darkOverrides.chart.gradient`.

| Path | Setting | Kind | Options or range | Default | Dark |
| --- | --- | --- | --- | --- | --- |
| `general.fontFamily` | Font for the whole dashboard | font |  |  |  |
| `general.mode` | Light, dark, or follow the viewer | enum | `light`, `dark`, `auto` |  |  |
| `general.datePickerFormat` | Date picker format | text |  |  |  |
| `general.density` | Spacing density | enum | `comfortable`, `compact` | `comfortable` |  |
| `dashboard.backgroundColor` | Page background | color |  |  | yes |
| `dashboard.metricCardColor` | Card background | color |  |  | yes |
| `dashboard.ctaColor` | Button colour | color |  |  | yes |
| `dashboard.ctaTextColor` | Button text | color |  |  | yes |
| `dashboard.selectBoxSize` | Filter size | enum | `small`, `medium`, `large` |  |  |
| `dashboard.selectBoxVariant` | Filter style | enum | `floating`, `static` |  |  |
| `dashboard.selectBoxBorderRadius` | Filter corner radius | px | 0 to 24 |  |  |
| `dashboard.selectBoxTextColor` | Filter text | color |  |  | yes |
| `dashboard.horizontalGap` | Horizontal gap between cards | number | 0 to 20 |  |  |
| `dashboard.verticalGap` | Vertical gap between cards | number | 0 to 20 |  |  |
| `dashboard.disableDashboardMinimap` | Hide the dashboard minimap | boolean |  |  |  |
| `dashboard.filterBar.layout` | Filter bar layout | enum | `inline`, `row`, `full-width` | `inline` |  |
| `dashboard.filterBar.labelPlacement` | Filter label placement | enum | `auto`, `above`, `inside`, `hidden` | `auto` |  |
| `dashboard.filterBar.dateRangeLabel` | Date range in words | enum | `off`, `on` | `off` |  |
| `cardTitle.fontWeight` | Card title weight | enum | `300`, `normal`, `500`, `600`, `bold`, `800` |  |  |
| `cardTitle.fontSize` | Card title size | px | 10 to 32 |  |  |
| `cardTitle.color` | Card title text | color |  |  | yes |
| `cardTitle.elementColor` | Section title text | color |  |  | yes |
| `cardDescription.fontWeight` | Card description weight | enum | `300`, `normal`, `500`, `600`, `bold`, `800` |  |  |
| `cardDescription.fontSize` | Card description size | px | 9 to 20 |  |  |
| `cardDescription.color` | Card description text | color |  |  | yes |
| `cardDescription.elementColor` | Section description text | color |  |  | yes |
| `cardCustomization.borderRadius` | Card corner radius | px | 0 to 32 |  |  |
| `cardCustomization.padding` | Card padding | px | 0 to 40 |  |  |
| `cardCustomization.shadow` | Card shadow | enum | `none`, `small`, `medium`, `large` |  |  |
| `cardCustomization.disableShadowOnHover` | No shadow change on hover | boolean |  |  |  |
| `cardCustomization.disableStroke` | No card border | boolean |  |  |  |
| `cardCustomization.metricStrokeColor` | Card border colour | color |  |  | yes |
| `cardCustomization.responsiveFontScaling` | Scale card text with width | boolean |  |  |  |
| `cardCustomization.darkElevation` | Lift cards in dark mode | boolean |  |  |  |
| `chart.selected` | Chart palette in use | paletteSelected |  |  |  |
| `chart.paletteOptions` | Palettes embed users may pick | paletteNames |  |  |  |
| `chart.palettes` | Chart palettes (name and colours) | palettes |  |  |  |
| `chart.fontFamily` | Chart font | font |  |  |  |
| `chart.fontColor` | Chart text | color |  |  | yes |
| `chart.referenceLineColor` | Reference line colour (a line's own colour wins) | color |  | `absent (chart default)` | yes |
| `chart.letterSpacing` | Chart letter spacing | px | -2 to 6 |  |  |
| `chart.chartSettingsOverride` | Theme chart text wins over each metric | boolean |  |  |  |
| `chart.legend.position` | Chart legend position | enum | `auto`, `top`, `bottom`, `right`, `hidden` | `auto` |  |
| `chart.axis.labels` | Chart axis labels (all keeps every category) | enum | `auto`, `all` | `auto` |  |
| `chart.axis.gridLines` | Chart grid lines (by the direction the line runs) | enum | `auto`, `horizontal`, `vertical`, `both`, `none` | `auto` |  |
| `chart.axis.tickLines` | Chart axis tick marks | enum | `auto`, `show`, `hide` | `auto` |  |
| `chart.axis.titleStyle.fontFamily` | Axis title font (x and y axis names) | font |  | `absent (chart font)` |  |
| `chart.axis.titleStyle.fontSize` | Axis title size (px) | number | 8 to 48 | `absent (14 px)` |  |
| `chart.axis.titleStyle.fontWeight` | Axis title weight | enum | `300`, `400`, `500`, `600`, `700`, `800` | `absent (500)` |  |
| `chart.axis.titleStyle.fontStyle` | Axis title style | enum | `normal`, `italic` | `absent (normal)` |  |
| `chart.gradient.enabled` | Brand gradient on bar charts | boolean |  |  | yes |
| `chart.gradient.startColor` | Gradient start colour | color |  |  | yes |
| `chart.gradient.endColor` | Gradient end colour | color |  |  | yes |
| `chart.gradient.direction` | Gradient direction | enum | `top`, `bottom`, `left`, `right` |  | yes |
| `chart.tooltip.header.fontFamily` | Tooltip header font | font |  |  |  |
| `chart.tooltip.header.fontSize` | Tooltip header size | number | 8 to 28 |  |  |
| `chart.tooltip.header.fontWeight` | Tooltip header weight | enum | `300`, `normal`, `500`, `600`, `bold`, `800` |  |  |
| `chart.tooltip.header.fontColor` | Tooltip header text | color |  |  | yes |
| `chart.tooltip.label.fontFamily` | Tooltip label font | font |  |  |  |
| `chart.tooltip.label.fontSize` | Tooltip label size | number | 8 to 28 |  |  |
| `chart.tooltip.label.fontWeight` | Tooltip label weight | enum | `300`, `normal`, `500`, `600`, `bold`, `800` |  |  |
| `chart.tooltip.label.fontColor` | Tooltip label text | color |  |  | yes |
| `chart.tooltip.value.fontFamily` | Tooltip value font | font |  |  |  |
| `chart.tooltip.value.fontSize` | Tooltip value size | number | 8 to 28 |  |  |
| `chart.tooltip.value.fontWeight` | Tooltip value weight | enum | `300`, `normal`, `500`, `600`, `bold`, `800` |  |  |
| `chart.tooltip.value.fontColor` | Tooltip value text | color |  |  | yes |
| `chart.tooltip.card.padding` | Tooltip padding | number | 0 to 32 |  |  |
| `chart.tooltip.card.borderRadius` | Tooltip corner radius | number | 0 to 24 |  |  |
| `chart.tooltip.card.bgColor` | Tooltip fill | color |  |  | yes |
| `chart.tooltip.card.borderColor` | Tooltip border | color |  |  | yes |
| `chart.tooltip.override` | Theme tooltip wins over each metric | boolean |  |  |  |
| `chart.tableSettings.header.fontColor` | Table header text | color |  |  | yes |
| `chart.tableSettings.header.bgColor` | Table header fill | color |  |  | yes |
| `chart.tableSettings.header.fontWeight` | Table header weight | enum | `regularfont`, `boldfont` |  |  |
| `chart.tableSettings.header.fontSize` | Table header size | number | 8 to 28 |  |  |
| `chart.tableSettings.content.fontColor` | Table cell text | color |  |  | yes |
| `chart.tableSettings.content.fontWeight` | Table cell weight | enum | `300`, `400`, `500`, `600`, `700`, `800` |  |  |
| `chart.tableSettings.content.fontSize` | Table cell size | number | 8 to 28 |  |  |
| `chart.tableSettings.content.lineGap` | Table row spacing | enum | `small`, `medium`, `large` |  |  |
| `chart.tableSettings.override` | Theme table style wins over each metric | boolean |  |  |  |
| `chart.tableSettings.autoPagination` | Table pagination fits the card | boolean |  |  |  |
| `dashboard.underlyingData.header.fontColor` | Underlying data header text | color |  |  | yes |
| `dashboard.underlyingData.header.bgColor` | Underlying data header fill | color |  |  | yes |
| `dashboard.underlyingData.header.fontWeight` | Underlying data header weight | enum | `regularfont`, `boldfont` |  |  |
| `dashboard.underlyingData.header.fontSize` | Underlying data header size | number | 8 to 28 |  |  |
| `dashboard.underlyingData.content.fontColor` | Underlying data cell text | color |  |  | yes |
| `dashboard.underlyingData.content.fontWeight` | Underlying data cell weight | enum | `300`, `400`, `500`, `600`, `700`, `800` |  |  |
| `dashboard.underlyingData.content.fontSize` | Underlying data cell size | number | 8 to 28 |  |  |
| `dashboard.underlyingData.content.lineGap` | Underlying data row spacing | enum | `small`, `medium`, `large` |  |  |

`chart.axis.labels` defaults to `auto`. Long category labels wrap to two lines, then thin and cut as needed. With `all`, every category keeps a label. A crowded bar chart can turn to rows, and the category axis scrolls when needed. The full name stays in the tooltip. A metric's saved label rule takes precedence.
`chart.axis.gridLines` picks grid lines by the direction they run. `auto` keeps the chart default. A metric's saved switch takes precedence, and the `chart-appearance` attribute takes precedence over both.
`chart.axis.tickLines` shows or hides tick marks on both axes. `auto` keeps the chart default. A metric's saved switch takes precedence, and the `chart-appearance` attribute takes precedence over both.

Axis titles are drawn on the chart canvas. Style them through `chart.axis.titleStyle`. The existing `chart.axis.title` field remains a string for title text. The plugin compares title `fontSize` and `fontWeight` against their defaults of 14 px and 500 when deciding whether to fill each setting from the theme. Legacy and v2 can resolve a conflict with a customized metric differently. For consistent title size and weight in both designs, set the desired values in `chart.axis.titleStyle` and leave the corresponding host and metric settings at their defaults, or use a supported nondefault value in `chart-appearance` for each setting you want the host to control.

For Theme Editor and Bryn edits, follow the table above. Use a number for size and one of the six string choices from `"300"` through `"800"` for weight.

**Saved or inline theme JSON**

- `chart.axis.titleStyle.fontFamily` accepts a CSS font family or stack, including a family declared in `general.fonts`. When omitted, the title uses the chart font.
- `chart.axis.titleStyle.fontSize` accepts a number in pixels or a string such as `"14"` or `"14px"`, from 8 to 48. The default is 14 px.
- `chart.axis.titleStyle.fontWeight` accepts 100 to 900 in steps of 100 as numbers or digit strings, plus `normal` or `bold`. The default is 500.
- `chart.axis.titleStyle.fontStyle` accepts `normal` or `italic`. The default is `normal`.

`chart.referenceLineColor` colours reference lines that have no colour of their own. When omitted, the chart uses its default reference line colour.

### Hosted font files

Set `general.fonts` in the Theme Editor or dashboard inline theme JSON. It defaults to an empty array and accepts up to 8 entries with `family` and `src`, plus optional `weight` and `style` (`normal`, `italic`). Use letters, digits, spaces and hyphens for the family name and an HTTPS URL to a WOFF2 or WOFF file. The host page's CSP `font-src` must allow that URL. Set `general.fontFamily` to use the family in the embed. A chart can use `chart.fontFamily` or inherit a hosted `general.fontFamily`. The font stack includes system sans-serif fallbacks.

## Public parts

Parts contract version 1.0.0. The styling contract, including named parts, states, sizing and the filter key, requires the newest plugin release. Check the installed plugin version before using these options. A rename or removal requires a major version. Use only these names and the CSS listed for each part. Rows marked both apply to the legacy and v2 designs when the region is present.

| Part | Region | Design | Layer | Allowed CSS | Theme takes precedence |
| --- | --- | --- | --- | --- | --- |
| `dashboard` | The whole dashboard, behind every card. | both | embed | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap | background, background-color |
| `dashboard-header` | The row with the dashboard name and actions. | both | embed | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap |  |
| `dashboard-title` | The dashboard name. | both | embed | color, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration |  |
| `filter-bar` | The row of dashboard filters above the cards. | both | embed | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap |  |
| `filter` | Any one filter in the filter bar. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `filter-label` | The name of a filter, above it or inside it. | both | embed and popover | color, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration | color, font-family |
| `filter-select` | A filter that picks one value from a list. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `filter-multi-select` | A filter that picks many values from a list. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `filter-number-range` | A filter that takes a number range. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `filter-search` | A filter where the viewer types a value. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `filter-menu` | The list of values that opens from a filter. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, line-height |  |
| `date-filter` | The date filter button that shows the chosen range, in the filter bar or on a card. | both | embed | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor | color, background, background-color, font-family |
| `date-filter-menu` | The date picker that opens from the date filter: presets and calendar. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, line-height |  |
| `date-filter-preset` | One preset in the date picker, for example "Last 7 days" or "Custom". | both | popover | color, background, background-color, border-radius, padding, gap, font-family, font-size, font-weight, line-height, opacity, cursor |  |
| `date-filter-day` | One day in the date picker calendar. | both | popover | color, background, background-color, border, border-color, border-radius, font-weight, opacity, cursor |  |
| `date-filter-value` | The words that say the chosen range, shown when the theme turns the date range label on. | both | embed | color, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform |  |
| `button-primary` | The main action button, for example Apply. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor | background, background-color |
| `button-secondary` | A second action button, for example Clear or Cancel. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor | background, background-color |
| `card` | One chart, table or number card. | both | embed | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap | border-radius, box-shadow |
| `card-header` | The top row of a card: title, description and actions. | both | embed | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap |  |
| `card-title` | The card name. | both | embed | color, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration | color, font-size, font-weight |
| `card-description` | The short text under the card name. | both | embed | color, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration | color, font-size, font-weight |
| `card-actions` | The buttons at the top right of a card. | both | embed | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `card-menu` | The menu that opens from the card actions: download, full screen and more. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, line-height |  |
| `chart` | The area that draws the chart. | both | embed and popover | background, background-color, border-radius, padding, opacity |  |
| `chart-legend` | The chart legend where it is drawn as text (gauge charts). Other legends are drawn inside the chart and take colour and font from the theme. | legacy | embed and popover | color, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration, gap, padding |  |
| `chart-tooltip` | The box that opens when the viewer points at a data point. Its text takes colour and font from the theme tooltip fields. The v2 chart engine draws its tooltip inside the chart, so there all of it comes from the theme. | legacy | embed and popover | background, background-color, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding |  |
| `single-value` | The big number on a number card. | both | embed and popover | color, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration |  |
| `table` | A table of rows inside a card. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap |  |
| `table-header` | One header cell of a table. | both | embed and popover | color, background-color, border-top, border-bottom, border-color, padding, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration, text-align | font-weight |
| `table-cell` | One cell in a table row. | both | embed and popover | color, background-color, border-top, border-bottom, border-color, padding, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration, text-align |  |
| `empty-state` | What a card shows when there is no data. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration |  |
| `error-state` | What a card shows when its data cannot load. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration |  |
| `loading-state` | What a card shows while its data loads. | both | embed and popover | background, background-color, border-radius, opacity, color |  |
| `menu` | Any drop-down menu. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, line-height |  |
| `menu-item` | One row in any drop-down list: a filter value, a card menu entry. | both | popover | color, background, background-color, border-radius, padding, gap, font-family, font-size, font-weight, line-height, opacity, cursor |  |
| `tooltip` | A short help text that opens on hover, not on a chart. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, line-height | padding |
| `dialog` | A window that opens over the embed, for example full screen or download. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, line-height |  |
| `metric-builder` | The whole screen where a viewer builds or edits a metric. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap |  |
| `builder-chart-area` | The chart preview in the metric builder. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap |  |
| `builder-back` | The back button that closes the metric builder. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `builder-title` | The metric name at the top of the metric builder. | both | popover | color, font-family, font-size, font-weight, font-style, line-height, letter-spacing, text-transform, text-decoration |  |
| `builder-field` | One column in the data panel of the metric builder, ready to drag. | both | popover | color, background, background-color, border-radius, padding, gap, font-family, font-size, font-weight, line-height, opacity, cursor |  |
| `builder-dimensions` | The area in the metric builder where dimensions are dropped. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap |  |
| `builder-measures` | The area in the metric builder where measures are dropped. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap |  |
| `builder-filters` | The Filters button in the metric builder. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `builder-sort` | The Sort button in the metric builder. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `builder-chart-type` | The button that opens the chart type picker in the metric builder. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `builder-appearance` | The button that opens the chart appearance settings in the metric builder. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `builder-save` | The Save to dashboard button at the top of the metric builder. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `metric-name-input` | The metric name field in the window that saves or updates a metric. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `metric-save-confirm` | The button that saves a new metric or updates an edited one. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `create-metric` | The Create metric button on the dashboard. | both | embed | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `card-edit` | The action on a card that opens the metric in the builder. | both | embed and popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `layout-customize` | The Customize layout action that lets the viewer move and resize cards. | both | popover | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `layout-save` | The Save layout button shown while the viewer customizes the layout. | both | embed | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `layout-discard` | The Discard button that leaves the layout as it was. | both | embed | color, background, background-color, background-image, border, border-color, border-style, border-width, border-radius, box-shadow, opacity, padding, gap, font-family, font-size, font-weight, letter-spacing, text-transform, outline, outline-color, outline-offset, cursor |  |
| `layout-resize-handle` | The corner handle that resizes a card while the viewer customizes the layout. The card itself is what the viewer drags to move it. | both | embed | background, background-color, background-image, border, border-color, border-radius, opacity, cursor |  |

Set properties in the last column through the theme when the theme already controls them.

Use host CSS such as `dbn-dashboard::part(date-filter), dbn-metric::part(date-filter)`. Bare `::part(date-filter-menu)` reaches the separate popover layer. To scope the rule to Databrain hosts, use `:is(dbn-dashboard, dbn-metric, #dbn-portal, [data-dbn-embed-portal])::part(date-filter-menu)`. In tests, scope `[part~="date-filter"]` to the embed and search the page for popover parts. Use a shadow-aware locator.

Builder and layout tests use the same names in both designs. Build or edit a metric: `[part~="create-metric"]` or `[part~="card-edit"]` opens the builder; drag a `[part~="builder-field"]` onto `[part~="builder-dimensions"]` or `[part~="builder-measures"]`; then `[part~="builder-save"]`, fill `[part~="metric-name-input"]` and click `[part~="metric-save-confirm"]` (it also updates an edited metric). Move and resize cards: open `[part~="layout-customize"]` and scope to one dashboard. Select its ID-bearing grid item with `[part~="card"][id]`. Match the exact ID or filter these grid items by their metric title and assert one match. Drag the grid item to move it or its `[part~="layout-resize-handle"]` to resize it. Use `[part~="layout-save"]` or `[part~="layout-discard"]` to finish.

In dashboard view mode, scope to the horizontal filter bar in one dashboard and match the saved key and filter type, for example `[part~="filter"][data-dbn-filter-key="region"][part~="filter-select"]`. In Edit layout, scope to the active horizontal `[part~="filter-bar"]` in that dashboard and find the `[data-dbn-filter-key="region"]` wrapper. In the filter drawer, scope to the open drawer and find the same key on its wrapper. Select the control inside the matched wrapper. The key stays the same when the label changes. Multiple filters can share a key. Assert that the locator matches one filter.

### Part states

A state adds a `<part>--<state>` token to the same element while the state holds. For example, `part="menu-item menu-item--selected"`. Style `:is(dbn-dashboard, dbn-metric, #dbn-portal, [data-dbn-embed-portal])::part(menu-item--selected)` with the base part's allowed CSS. In tests, use a shadow-aware locator such as `[part~="date-filter--open"]`. An open popover exists only while visible. Target the trigger's state when testing whether it is open. Use `::part(menu-item):hover` or `::part(menu-item):focus-visible` for hover or focus.

| State | Meaning | Accessibility state |
| --- | --- | --- |
| `selected` | An option, preset or day is chosen. | `aria-selected` |
| `open` | The control has an open menu or picker. | `aria-expanded` |
| `disabled` | The control is unavailable. | `aria-disabled` |
| `invalid` | The value failed validation. | `aria-invalid` |
| `active` | The keyboard or pointer is on this item in an open list. | Row focus or `aria-activedescendant` |

Selected checkboxes and toggle buttons may use `aria-checked` or `aria-pressed`. Disabled native buttons can use `disabled`.

| Part | Supported state tokens |
| --- | --- |
| `filter` | `filter--open`, `filter--disabled`, `filter--invalid` |
| `filter-select` | `filter-select--open`, `filter-select--disabled` |
| `filter-multi-select` | `filter-multi-select--open`, `filter-multi-select--disabled` |
| `filter-number-range` | `filter-number-range--open`, `filter-number-range--disabled`, `filter-number-range--invalid` |
| `filter-search` | `filter-search--disabled` |
| `date-filter` | `date-filter--open`, `date-filter--disabled`, `date-filter--invalid` |
| `date-filter-preset` | `date-filter-preset--selected`, `date-filter-preset--disabled`, `date-filter-preset--active` |
| `date-filter-day` | `date-filter-day--selected`, `date-filter-day--disabled`, `date-filter-day--active` |
| `button-primary` | `button-primary--disabled` |
| `button-secondary` | `button-secondary--disabled` |
| `card-actions` | `card-actions--open` |
| `menu-item` | `menu-item--selected`, `menu-item--disabled`, `menu-item--active` |

Only the listed combinations are supported. A selected date range uses the same state for its endpoints and the days in between.

## Text overrides

Set `custom-messages` (`customMessages` in JavaScript) on either embed element. Each key takes a string or a locale map. For example, `custom-messages='{"filter.apply":"Apply filters","empty.title":{"default":"No results yet","fr":"Aucun résultat"}}'`.

With the locale from `language`, resolve the exact locale first, then the base language, then `default` or the plain string. Empty strings count as unset. If the new key has no usable value, try a supported legacy alias, then use the built-in copy. The existing `translationDictionary` still runs on the resolved text. Unknown keys are ignored with a warning.

| Text key | Legacy aliases |
| --- | --- |
| `filter.apply` |  |
| `filter.reset` |  |
| `filter.clear` |  |
| `filter.custom` |  |
| `filter.search` |  |
| `filter.selectAll` |  |
| `filter.noOptions` |  |
| `empty.title` | `empty`, `noData` |
| `empty.body` |  |
| `error.title` | `error` |
| `error.retry` | `retry` |
| `card.download` |  |
| `card.fullScreen` |  |
| `loading` |  |

## Hide controls

Set `hide` as a JSON object on either element or assign the object to its `hide` property. For example, `hide='{"search":true,"download":true,"filters":["Region"]}'`. All keys are optional. `true` hides the control, and the list keys hide the named items. Absent or `false` leaves existing behavior in effect. Old flags still apply, and a hide setting takes precedence over an enable flag. The guest token continues to govern access.

Use `search` to remove search boxes from filter menus, including the date preset menu. Set both `customizeLayout` and `manageMetrics` to hide dashboard personalization controls. Use `cardTitle` for a standalone metric.

| Key | Value type |
| --- | --- |
| `search` | `boolean` |
| `chartSettings` | `boolean` |
| `tablePreview` | `boolean` |
| `download` | `boolean` |
| `fullScreen` | `boolean` |
| `customizeLayout` | `boolean` |
| `manageMetrics` | `boolean` |
| `underlyingData` | `boolean` |
| `dashboardName` | `boolean` |
| `cardTitle` | `boolean` |
| `filters` | `string[]` |
| `datePresets` | `string[]` |
