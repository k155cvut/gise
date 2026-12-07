---
icon: material/numeric-10-box
title: Practical 10
---

# ArcGIS Online
In a typical web GIS workflow, individual components build on each other:

**data → web layer → web map → application**

- **Data** are the source geographic and attribute information.
- A **web layer** makes the geographic data available through ArcGIS Online and can be reused in multiple maps and applications.
- A **web map** combines one or more web layers with their symbology, pop-ups, filters and other map settings.
- A **web application** uses a web map or web layers and adds a user interface and tools designed for a particular purpose.

![](../assets/cviceni1/AGOL_workflow.svg){ .no-filter width=800px}
{align=center}

???+ note-fg-color "Why separate data, maps and applications?"
    One dataset can be reused in several web maps, and one web map can be used in several applications. Changes to a shared data source can therefore propagate to multiple outputs without creating unnecessary copies of the data.

## ArcGIS Online content

Items stored in ArcGIS Online can represent different parts of a web GIS project. During this practical, we will mainly work with:

- **Hosted Feature Layers** – vector data hosted in ArcGIS Online,
- **Hosted Feature Layer Views** – alternative interfaces to an existing Hosted Feature Layer,
- **Web Maps** – map compositions combining layers, symbology and map configuration,
- **Applications** – user-facing interfaces built on top of web maps and web layers.

The aim of this practical is to prepare and publish datasets so that they can be **managed efficiently and reused in subsequent web maps and applications**.

???+ note-fg-color "Browser-based workflow"
    This practical uses a fully browser-based workflow and does not require ArcGIS Pro. ArcGIS Online is, however, a proprietary cloud GIS platform and publishing hosted layers requires an organisational account with appropriate privileges.

## Preparing NOAA event data

We will use three datasets from the [__NOAA Natural Hazards database__](https://www.ngdc.noaa.gov/hazel/view/hazards/){.color_def .underlined_dotted .external_link_icon target="_blank"}:

- **Earthquake Events**
- **Volcano Events**
- **Tsunami Events**

[Earthquake Events :material-earth:](https://www.ngdc.noaa.gov/hazel/view/hazards/earthquake/event-data/){ .md-button .md-button--primary .button_smaller }
[Volcano Events :material-volcano:](https://www.ngdc.noaa.gov/hazel/view/hazards/volcano/event-search/){ .md-button .md-button--primary .button_smaller }
[Tsunami Events :material-waves:](https://www.ngdc.noaa.gov/hazel/view/hazards/tsunami/event-search/){ .md-button .md-button--primary .button_smaller }
{: .button_array style="justify-content:flex-start;"}

Open each search interface, leave the search filters empty, run the search and download the resulting dataset as a tab-separated text file (`.tsv`).

### Import the TSV files into Excel

Do **not** open the downloaded TSV files by double-clicking or drag-and-drop. Instead:

1. Open Excel and select **Data → From Text/CSV**.
2. Select the downloaded `.tsv` file.
3. Check that the delimiter is **Tab** and the encoding is **UTF-8**.
4. Use **Transform Data** and review the detected field types.
5. Remove the first data row containing the export search parameters.
6. Remove the empty `Search Parameters` column.
7. Keep missing values empty – **do not replace them with zeros**.
8. Export the cleaned table as **CSV UTF-8**.

???+ warning "Check automatic data conversion"
    Spreadsheet software may automatically interpret decimal values such as `7.3` as dates. Always import the TSV file using **Data → From Text/CSV** and verify the detected data types before loading the table.

???+ warning "Missing value ≠ zero"
    An empty value means that the information is unknown or unavailable. A value of `0` means that the phenomenon was measured and its value was zero. Replacing missing values with zeros would therefore change the meaning of the data.

Use simple filenames, for example:

```text
Earthquake_Events.csv
Volcano_Events.csv
Tsunami_Events.csv
```

## Publishing data to ArcGIS Online

ArcGIS Online can publish spatial data directly from common file formats without using desktop GIS software. We will publish the three cleaned CSV files as point Hosted Feature Layers using their latitude and longitude attributes.

Sign in to [__ArcGIS Online__](https://www.arcgis.com/){.color_def .underlined_dotted .external_link_icon target="_blank"} using your organisational account.

Create a folder named `Practical_01` in **Content → My content** and publish all three CSV files as separate Hosted Feature Layers.

For each dataset:

1. Click **New item → Your device** and select the corresponding CSV file.
2. Choose **Add file and create a hosted layer or table**.
3. Review the detected fields and their data types.
4. For location information, select **Latitude and longitude**.
5. Check that the appropriate latitude and longitude fields are used.
6. Review numeric fields such as year, magnitude, VEI, casualties and damage.
7. Add an appropriate title and tags.
8. Save the item into the `Practical_01` folder.

Use the following titles:

```text
Earthquake Events
Volcano Events
Tsunami Events
```

???+ note-fg-color "CSV field types"
    CSV files do not store an explicit field schema. ArcGIS Online therefore estimates field types from the data. Always verify the detected types before publishing, especially for sparse numeric attributes containing many empty values.

### What has been created?

After publishing all three datasets, inspect **My content**. For each uploaded CSV, ArcGIS Online creates a source file item and a Hosted Feature Layer.

Open the Hosted Feature Layer item and inspect:

- **Overview** – item description, tags, credits and sharing,
- **Data** – attribute table and fields,
- **Visualization** – default representation,
- **Settings** – editing, export and other layer capabilities.


# ArcGIS Vector Tile Style Editor

A **basemap** provides geographic context for thematic information. In web cartography, the basemap should support the thematic layers rather than compete with them visually.

ArcGIS Vector Tile Style Editor (VTSE) allows you to create a custom style based on an existing vector basemap. The underlying vector tiles remain the same, while colours, labels and other visual properties can be customised.

[Vector Tile Style Editor :material-palette:](https://vtse.arcgis.com/){ .md-button .md-button--primary .button_smaller }
{: .button_array style="justify-content:flex-start;"}

## Create a custom basemap

Create a custom vector basemap suitable for displaying global natural-hazard events.

Your basemap should:

- provide sufficient geographic context at global and regional scales,
- remain visually subordinate to the thematic event layers,
- use restrained colours,
- keep labels readable but unobtrusive,
- avoid unnecessary visual detail,
- maintain sufficient contrast with all three event layers.

Use **Quick Edit** for broad visual changes and the detailed layer editor when individual feature classes or labels need further refinement.

Save the resulting style to your ArcGIS Online content.

???+ question "Cartographic decision"
    Which basemap elements are essential for interpreting the spatial distribution of natural hazards, and which can be visually suppressed or removed?


# Web Map

## Create a Web Map

Open **Map Viewer** and create a new map containing:

- your custom VTSE basemap,
- `Earthquake Events – App`,
- `Volcano Events – App`,
- `Tsunami Events – App`.

## Configure the thematic layers

Design the three event layers so that they are clearly distinguishable but visually coherent.

Consider using quantitative attributes where appropriate, for example:

- earthquake magnitude,
- volcanic explosivity index (`VEI`),
- a quantitative tsunami attribute such as intensity or maximum run-up.

Configure meaningful **pop-ups** for all three layers. Show only useful attributes and use understandable aliases and number formatting.

???+ note-fg-color "Map before app"
    Configure symbology, pop-ups and the initial map extent in the **Web Map** rather than treating the application builder as the primary place for cartographic design. The Web Map will be reused by multiple applications.

Save the map as:

```text
NOAA Natural Hazard Events
```

# ArcGIS Instant App

We will use an **ArcGIS Instant Apps – Slider** application to explore how the three types of events are distributed through time.

[ArcGIS Instant Apps :material-application:](https://www.arcgis.com/apps/instantgallery/index.html){ .md-button .md-button--primary .button_smaller }
[Slider documentation :material-tune-variant:](https://doc.arcgis.com/en/instant-apps/latest/create-apps/slider.htm){ .md-button .md-button--primary .button_smaller }
{: .button_array style="justify-content:flex-start;"}

## Configure the Slider app

1. Open the `NOAA Natural Hazard Events` Web Map.
2. Create an application using **Instant Apps**.
3. Select the **Slider** template.
4. Configure a **numeric slider** using the numeric year attribute.
5. Apply the slider to all three event layers.
6. Configure the slider so that users can interactively explore changes in the distribution of events through time.
7. Enable only interface elements that support the purpose of the application, such as the legend, layer list or pop-ups.
8. Review the title, description and sharing settings.
9. Publish the application.

Use a title such as:

```text
Natural Hazard Events Through Time
```

???+ note-fg-color "Numeric slider vs. time slider"
    The Slider template can animate data using a **numeric field in one or more layers**. Using the numeric year attribute avoids the need to construct complete date values for historical records where month or day may be unknown.


# ArcGIS StoryMap

The Instant App provides an **exploratory view** of the full dataset. We will now complement it with a **curated narrative** highlighting selected major events.

[ArcGIS StoryMaps :material-book-open-page-variant:](https://storymaps.arcgis.com/){ .md-button .md-button--primary .button_smaller }
{: .button_array style="justify-content:flex-start;"}

Create a StoryMap that combines a short narrative with selected event locations and the interactive Instant App.

## Map Tours

Prepare a short Map Tour, e.g.:

- **Top 5 Earthquake Events**
- **Top 5 Tsunami Events**
- **Top 5 Volcano Events**

Instructions:

1. Choose a meaningful quantitative criterion for selecting the five events.
2. State the criterion clearly in the StoryMap.
3. For each event, include:
   - event name or location,
   - year,
   - the quantitative value used for ranking,
   - a short explanatory text,
   - an appropriate image where available.

???+ question "What does Top 5 mean?"
    A ranking is meaningful only when the criterion is explicit. The most powerful earthquake, the deadliest earthquake and the most damaging earthquake are not necessarily the same event. Choose a criterion that can be justified from the available attributes.

## Embed the Instant App

Below the curated Map Tours, add a short transition explaining that the selected events represent only a small part of the complete dataset.

Embed the published **Natural Hazard Events Through Time** Instant App so that readers can explore the full data interactively.

???+ note-fg-color "Narrative + exploration"
    The StoryMap and Instant App serve different purposes. The Map Tours provide a **curated narrative**, while the embedded Instant App provides an **exploratory interface** to the complete dataset.

## Output

At the end of the practical, you should have the following ArcGIS Online items:

1. a custom **vector basemap style** created in VTSE,
2. a **Web Map** containing the three NOAA event layers,
3. a **Slider Instant App** filtering the three event layers by year,
4. a **StoryMap** containing *Top 5* Map Tour and the embedded Instant App.

!!! abstract "Final workflow"
    **NOAA application Views → custom VTSE basemap → Web Map → Slider Instant App → StoryMap**

    The same Web Map and data will be reused in the next practical when creating an **Experience Builder application** and an **ArcGIS Dashboard**.


# Advanced pop-ups

A pop-up is part of the **information design of a map**, not merely a table of attributes. A well-designed pop-up should select, structure and format information so that the user can understand the selected feature quickly.

Compare a default attribute list with a configured pop-up:

![](https://www.esri.com/arcgis-blog/app/uploads/2024/03/pute-2.png){ width=900px}
{align=center}

*Example from Esri ArcGIS Blog: a default pop-up compared with a configured information display.*

The general workflow follows the same logic as the Esri tutorial:

1. configure fields,
2. create a meaningful title,
3. organise pop-up content,
4. add charts or formatted text,
5. use **HTML** for greater control over layout,
6. use **Arcade** when information must be calculated, reformatted or displayed conditionally.

???+ note-fg-color "Resources"
    [Pop-ups: the essentials :material-open-in-new:](https://www.esri.com/arcgis-blog/products/arcgis-online/mapping/configure-pop-ups-basics){ .md-button .md-button--primary .button_smaller target="_blank" }
    [Pop-ups: Arcade essentials :material-open-in-new:](https://www.esri.com/arcgis-blog/products/arcgis-online/mapping/pop-ups-arcade-essentials){ .md-button .md-button--primary .button_smaller target="_blank" }
    [Arcade – Popup profile :material-open-in-new:](https://developers.arcgis.com/arcade/profiles/popup/){ .md-button .md-button--primary .button_smaller target="_blank" }
    [Pop-ups: Adding color :material-open-in-new:](https://www.esri.com/arcgis-blog/products/arcgis-online/mapping/beginner-steps-for-adding-color-to-pop-ups-with-html){ .md-button .md-button--primary .button_smaller target="_blank" }
    {: .button_array style="justify-content:flex-start;"}

## Configure fields

You already know how to enable pop-ups and display a field list. Before adding more advanced content, review the fields in each event layer and improve their presentation:

- hide fields that are unnecessary for the user,
- use readable **display names / aliases**,
- set appropriate number formatting,
- order the fields logically rather than following the source-table order.

For the NOAA datasets, for example:

- earthquake magnitude → **1 decimal place**,
- tsunami maximum water height → **1 decimal place**,
- VEI → **0 decimal places**,
- deaths, missing persons and injuries → **0 decimal places** with thousands separators where appropriate.

???+ warning "A chart needs numeric fields"
    Pop-up charts can only use numeric attributes. If a field such as `Deaths`, `Missing` or `Injuries` was imported as text, correct the data schema before using it in charts or analytical applications.

## Create a meaningful pop-up title

The title should identify the feature immediately. It can combine static text and one or more fields.

For **Tsunami Events**, build a title from:

**Location Name + Maximum Water Height + `m`**

For example:

> **TOHOKU, JAPAN — 38.9 m**

Use the **Fields** selector in the title editor rather than typing field tokens manually.

???+ note-fg-color "Think about missing values"
    A simple title works well when all required attributes are available. But what happens when `Maximum Water Height (m)` is empty?

    Later we will use **Arcade** to display the height only when a value exists.

## Organise pop-up content

A pop-up can contain several independent content elements. The most useful for our datasets are:

- **Fields list** – selected attributes in a structured table,
- **Text** – a combination of static text and field values,
- **Chart** – a graphical comparison of numeric fields,
- **Arcade** – dynamically generated content.

For `Tsunami Events`, add a **bar chart** called **Human impact** using:

- `Deaths`
- `Missing`
- `Injuries`

These values are directly comparable because all three are counts of people.

???+ note-fg-color "Use charts selectively"
    A pop-up chart should compare values that are meaningful together. Avoid combining attributes only because they are numeric. For example, earthquake magnitude, number of deaths and financial damage use different units and should not be presented as one comparable scale.

## HTML in pop-ups

The **Text** content element can use HTML to structure information more precisely than the default field list.

For example, create a compact summary table for `Tsunami Events`:

```html
<table style="width:100%; border-collapse:collapse;">
  <tr>
    <td><strong>Year</strong></td>
    <td>{Year}</td>
  </tr>
  <tr>
    <td><strong>Country</strong></td>
    <td>{Country}</td>
  </tr>
  <tr>
    <td><strong>Deaths</strong></td>
    <td>{Deaths}</td>
  </tr>
  <tr>
    <td><strong>Missing</strong></td>
    <td>{Missing}</td>
  </tr>
  <tr>
    <td><strong>Injuries</strong></td>
    <td>{Injuries}</td>
  </tr>
</table>
```

To add attributes whose original names contain spaces or special characters, use the **Fields** tool in the editor. ArcGIS will insert the correct field token.

HTML is useful for:

- organising attributes into tables,
- adding visual hierarchy,
- emphasising important values,
- combining explanatory text and attributes,
- adding supported links and web content.

???+ warning "Do not overdesign the pop-up"
    HTML gives more control, but the goal is still information hierarchy and readability. A pop-up should remain compact and usable on smaller screens.

## Arcade in pop-ups

[__Arcade__](https://developers.arcgis.com/arcade/){.color_def .underlined_dotted .external_link_icon target="_blank"} is an expression language used across ArcGIS. In pop-ups it is especially useful when a value needs to be **calculated, reformatted, interpreted or displayed conditionally** without modifying the source data.

Arcade can be used in two main ways:

1. **Attribute expression** – returns a single text or numeric value that can be used like another attribute.
2. **Arcade content element** – returns an entire dynamically generated pop-up block.

???+ note-fg-color "Attribute expression vs. Arcade content"
    **Attribute expression = calculate a value.**

    **Arcade content = build part of the pop-up.**

### Simple text formatting

The NOAA data contain some country names in uppercase. An attribute expression can reformat them without modifying the source data:

```arcade
return Proper($feature.Country);
```

For example:

```text
GREECE → Greece
NEW ZEALAND → New Zealand
```

`Proper()` is useful for ordinary names, but remember that abbreviations such as `USA` would become `Usa`.

### Format an incomplete event date

The NOAA datasets store `Year`, `Mo` and `Dy` in separate fields, and month or day may be missing. Instead of displaying three separate values, create one human-readable date.

Open **Pop-ups → Attribute expressions → Add expression** and enter:

```arcade
var y = $feature.Year;
var m = $feature.Mo;
var d = $feature.Dy;

if (IsEmpty(m)) {
    return Text(y);
}

if (IsEmpty(d)) {
    return Text(y) + "-" + Text(m, "00");
}

return Text(y) + "-" + Text(m, "00") + "-" + Text(d, "00");
```

Depending on the available attributes, the expression can return:

```text
2011-03-11
1755-11
-1610
```

Give the expression a meaningful name such as:

```text
Event date
```

The expression can then be inserted into a Text element like a normal field.

### Improve the tsunami title

Improve the earlier tsunami title so that the water height is shown only when the value is available.

Use the exact field names suggested by the Arcade editor for your layer:

```arcade
var place = $feature.Location_Name;
var height = $feature.Maximum_Water_Height_m;

if (IsEmpty(height)) {
    return place;
}

return place + " — " + Text(height, "0.0") + " m";
```

???+ note-fg-color "Field names in Arcade"
    The internal field names in your Hosted Feature Layer may differ from the display aliases shown in the map.

    Use **Profile variables → `$feature`** or editor autocomplete to insert the correct field names instead of guessing them.

## Arcade content element

An Arcade **content element** can generate a complete block of pop-up content. This is useful when the structure itself should change according to the available data.

For example, create a **Human impact** element that displays only casualty attributes for which NOAA contains a value:

```arcade
var items = [];

if (!IsEmpty($feature.Deaths)) {
    Push(items, "<strong>Deaths:</strong> " + Text($feature.Deaths, "#,###"));
}

if (!IsEmpty($feature.Missing)) {
    Push(items, "<strong>Missing:</strong> " + Text($feature.Missing, "#,###"));
}

if (!IsEmpty($feature.Injuries)) {
    Push(items, "<strong>Injuries:</strong> " + Text($feature.Injuries, "#,###"));
}

var content = "";

if (Count(items) == 0) {
    content = "No casualty values are reported for this event in the database.";
} else {
    content = Concatenate(items, "<br>");
}

return {
    type: "text",
    text: "<div><strong>Human impact</strong><br>" + content + "</div>"
};
```

This differs from replacing missing values with zero. The expression preserves the distinction between:

- **0** – a reported value of zero,
- **null / empty** – no value is available in the database.

## Pop-ups in applications

Pop-up configurations saved with a Web Map can be reused by ArcGIS applications such as Instant Apps, StoryMaps, Dashboards and Experience Builder.

The essential configuration usually persists, but individual applications may render content slightly differently. Always test the final pop-up in the application for which the Web Map is intended.

!!! abstract "Pop-up task"
    Improve the pop-ups of the three NOAA event layers in your Web Map.

    Your final map should demonstrate:

    - meaningful titles,
    - carefully selected and formatted fields,
    - at least one pop-up chart,
    - at least one HTML-formatted Text element,
    - at least one Arcade attribute expression,
    - at least one Arcade content element.

    You do not need to configure all three layers identically. Choose the pop-up design according to the attributes and purpose of each dataset.


# ArcGIS Dashboards

We will now use the same Web Map to create an interactive **ArcGIS Dashboard**. The aim is not to add as many elements as possible, but to build a **coordinated interface** in which the map, charts, indicators and selectors respond to each other.

???+ note-fg-color "Resources"
    [ArcGIS Dashboards documentation :material-open-in-new:](https://doc.arcgis.com/en/dashboards/){ .md-button .md-button--primary .button_smaller target="_blank" }
    [Configure actions :material-cursor-default-click:](https://doc.arcgis.com/en/dashboards/latest/create-and-share/configuring-actions-on-dashboard-elements.htm){ .md-button .md-button--primary .button_smaller target="_blank" }
    [Use selectors :material-tune:](https://doc.arcgis.com/en/dashboards/latest/create-and-share/selectors.htm){ .md-button .md-button--primary .button_smaller target="_blank" }
    {: .button_array style="justify-content:flex-start;"}

## Dashboard design

The dashboard will combine three perspectives:

- **Human impact** – aggregated deaths, missing persons and injuries,
- **Map** – spatial distribution and current map extent,
- **Event intensity** – magnitude, maximum tsunami water height and VEI.

A **Year selector** will filter the entire dashboard.

The interaction logic is:

- **Year range** → filters all three event types and analytical elements,
- **Map extent** → filters Human impact charts and event-count indicators,
- **Intensity selection** → filters the corresponding map layer, Human impact chart and indicator.

This allows several conditions to be combined.

## Add the Web Map

Create a new **ArcGIS Dashboard** and add the Web Map prepared in the previous practical.

Arrange the main dashboard into three vertical areas:

- left panel – Human impact,
- centre – Map,
- right panel – Event intensity.

The map should occupy most of the available width.

## Human impact charts

Create three **Serial Chart** elements, one for each event layer.

### Earthquakes

Use:

- **Data source:** Web Map → Earthquake Events
- **Categories:** Fields
- **Fields:** `Deaths`, `Missing`, `Injuries`
- **Statistic:** Sum
- **Title:** `Earthquakes — Human impact`

### Tsunamis

Use:

- **Data source:** Web Map → Tsunami Events
- **Categories:** Fields
- **Fields:** `Deaths`, `Missing`, `Injuries`
- **Statistic:** Sum
- **Title:** `Tsunamis — Human impact`

### Volcanic eruptions

Use:

- **Data source:** Web Map → Volcano Events
- **Categories:** Fields
- **Fields:** `Deaths`, `Missing`, `Injuries`
- **Statistic:** Sum
- **Title:** `Volcanic eruptions — Human impact`

???+ warning "Numeric fields are required"
    The `Deaths`, `Missing` and `Injuries` attributes must be numeric. If they were imported as text, they cannot be aggregated correctly in the chart.

## Filter Human impact by the current map extent

Configure the **Map** element:

**Map actions → Filter**

Use the three Human impact charts as targets.

```text
MAP EXTENT CHANGE
       │
       ├── Filter → Earthquakes — Human impact
       ├── Filter → Tsunamis — Human impact
       └── Filter → Volcanic eruptions — Human impact
```

When you zoom or pan the map, the three charts are recalculated using only events inside the current visible extent.

???+ note-fg-color "Categories from fields"
    The Human impact charts use **Categories from fields**. The bars represent several statistics calculated over the same set of features.

    This chart type can be used as a **target** of a filter action, but it does not support selection-change events and therefore cannot act as the interactive source of our map filtering.

---

## Event intensity charts

The right side of the dashboard will contain three charts that classify events by intensity.

These charts use **Grouped values**. Each bar or pie slice therefore represents a real group of features and can be used as a source of actions.

### Prepare classification fields

For earthquake magnitude and tsunami water height, first create real classification fields in the **source Hosted Feature Layers**. A pop-up Attribute Expression is not sufficient because it is only part of the Web Map's pop-up configuration.

If your Web Map uses a Hosted Feature Layer View with a restricted field definition, make sure the newly created field is also exposed by the View.

#### Earthquake magnitude classes

Create a new text field:

```text
Magnitude_Class
```

Calculate it using Arcade:

```arcade
var m = $feature.Mag;

if (IsEmpty(m)) return null;
if (m < 5) return "A — < 5.0";
if (m < 6) return "B — 5.0–5.9";
if (m < 7) return "C — 6.0–6.9";
if (m < 8) return "D — 7.0–7.9";

return "E — ≥ 8.0";
```

#### Tsunami water-height classes

Create another text field:

```text
Wave_Class
```

Calculate it using Arcade:

```arcade
var h = $feature["Maximum Water Height (m)"];

if (IsEmpty(h)) return null;
if (h < 1) return "A — < 1 m";
if (h < 3) return "B — 1–2.9 m";
if (h < 10) return "C — 3–9.9 m";
if (h < 30) return "D — 10–29.9 m";

return "E — ≥ 30 m";
```

???+ note-fg-color "Why real fields?"
    A pop-up **Attribute Expression** behaves like a calculated value for presentation in the Web Map. It does not automatically become a field that Dashboard can use for **Grouped values**.

    For this exercise, storing the classes in real fields keeps the Dashboard configuration transparent and reusable.

#### Earthquakes by magnitude

Create a **Serial Chart**:

- **Data source:** Web Map → Earthquake Events
- **Categories:** Grouped values
- **Category field:** `Magnitude_Class`
- **Statistic:** Count
- **Title:** `Earthquakes by magnitude`

Set:

```text
Sort by → Magnitude_Class
Order → Ascending
```

The categories should appear as:

```text
A — < 5.0
B — 5.0–5.9
C — 6.0–6.9
D — 7.0–7.9
E — ≥ 8.0
```

#### Tsunamis by maximum water height

Create another **Serial Chart**:

- **Data source:** Web Map → Tsunami Events
- **Categories:** Grouped values
- **Category field:** `Wave_Class`
- **Statistic:** Count
- **Title:** `Tsunamis by maximum water height`

Set:

```text
Sort by → Wave_Class
Order → Ascending
```

???+ note-fg-color "Why use A–E prefixes?"
    Dashboard can sort grouped categories by the category field itself. Prefixing labels with `A–E` gives the classes a stable logical order when **Sort by → class field → Ascending** is used.

    Sorting by `Count` would instead order the classes by frequency.

#### Volcanic eruptions by VEI

Use a **Pie Chart** for the third intensity view. This demonstrates that the same interaction logic is not limited to bar charts.

Configure:

- **Data source:** Web Map → Volcano Events
- **Categories:** Grouped values
- **Category field:** `VEI`
- **Statistic:** Count
- **Title:** `Eruptions by VEI`

Use the chart to show the **composition** of recorded eruptions by VEI category.

???+ note-fg-color "Bar chart or pie chart?"
    A bar chart is generally better for precise comparison of category frequencies.

    Here we deliberately use a pie chart to demonstrate a second interactive chart type and to emphasise the relative composition of the eruption dataset.

---

## Use intensity charts to control the dashboard

For each right-side intensity chart, configure **Filter** actions.

Each chart should filter:

1. its corresponding event layer in the map,
2. its corresponding Human impact chart,
3. its corresponding event-count Indicator.

For example:

```text
Earthquakes by magnitude
          │
          ├── Filter → Earthquake Events in the map
          ├── Filter → Earthquakes — Human impact
          └── Filter → Earthquake Events indicator
```

Apply the same logic to `Wave_Class` and `VEI`.

The Human impact chart therefore combines two conditions:

```text
CURRENT MAP EXTENT
        │
        ↓
Human impact chart
        ↑
        │
SELECTED INTENSITY CLASS
```

For example:

> Zoom to Japan → select `E — ≥ 8.0` → inspect the deaths, missing persons and injuries for earthquakes of magnitude 8 or greater inside the current extent.

???+ note-fg-color "Coordinated multiple views"
    The map and charts are not independent visualisations. A user action in one element changes the data displayed in other elements.

    This principle is often described as **coordinated multiple views**: the same data are explored through spatial, categorical and quantitative representations that remain linked.

---

## Event-count indicators

Add three **Indicator** elements above the map:

- `Earthquake Events`
- `Tsunami Events`
- `Volcano Events`

For each Indicator:

- use the corresponding event layer as the data source,
- calculate **Count**,
- use a clear title and a large numeric value.

Extend the Map extent action so that the indicators are also filtered by the current visible extent:

```text
MAP EXTENT CHANGE
       │
       ├── Human impact charts
       └── Event-count indicators
```

Also target the corresponding Indicator from each intensity chart.

For example, selecting `Wave_Class = D` should update:

- the Tsunami Events layer in the map,
- `Tsunamis — Human impact`,
- the Tsunami Events Indicator.

---

## Filter the dashboard by year

The NOAA datasets contain a numeric `Year` field, while month and day may be missing. We will therefore use a **Number selector** rather than a Date selector.

### Add the Number selector

Selectors are not added as ordinary dashboard elements.

1. Add a **Header** or **Sidebar** to the desktop view.
2. On the action bar, click **View**.
3. In the View pane, open **Header** or **Sidebar**.
4. Click **Add selector**.
5. Choose **Number selector**.

Configure the selector, for example:

- **Label:** `Year`
- **Presentation mode:** `Dropdown` or `Inline`
- **Display type:** `Slider` or `Combination`
- **Input type:** `Range`
- **Limits from:** `Defined values`
- **Minimum:** `1900`
- **Maximum:** `2026`
- **Increment:** `1`
- **Precision:** `0`

The selector itself is a generic numeric control. It is **not linked to the `Year` attribute on the Selector tab**.

### Connect the selector to the data

Open:

**Number selector → Actions → Filter**

For every target, map the selector values to the appropriate numeric `Year` field.

Configure the selector to filter:

- Earthquake Events map layer → `Year`
- Tsunami Events map layer → `Year`
- Volcano Events map layer → `Year`
- all three Human impact charts,
- all three intensity charts,
- all three event-count indicators.

???+ note-fg-color "Selector value vs. target field"
    The Number selector only produces a number or numeric range.

    The connection to a real attribute is defined later in **Actions**, where each target is linked to its `Year` field.

    One selector can therefore apply the same numeric range to several independent layers.

The final Dashboard combines three analytical dimensions:

```text
YEAR RANGE
    │
    ↓
all event types and dashboard elements

MAP EXTENT
    │
    ↓
Human impact + event counts

INTENSITY CLASS
    │
    ├── corresponding map layer
    ├── Human impact
    └── event count
```

For example:

> **2000–2026 → zoom to Japan → select earthquakes `E — ≥ 8.0`**

The map, Indicator and Human impact chart will update according to the combined filters.

!!! abstract "Dashboard task"
    Create a coordinated Dashboard using the NOAA event layers.

    Your final Dashboard should contain:

    - the Web Map,
    - three Human impact Serial Charts,
    - two intensity Serial Charts,
    - one VEI Pie Chart,
    - three event-count Indicators,
    - a Year range Number selector,
    - Map extent actions that dynamically update analytical elements,
    - intensity-chart actions that filter the corresponding map layer, Human impact chart and Indicator.

    Test several combinations of **time, map extent and event intensity** and verify that the dashboard elements respond consistently.

## What have we built?

The workflow in this practical progresses from **information design** to **interactive analytical design**:

```text
Web Map
   │
   ├── Pop-ups
   │     ├── field formatting
   │     ├── HTML
   │     └── Arcade
   │
   └── ArcGIS Dashboard
         ├── Map
         ├── Charts
         ├── Indicators
         ├── Selector
         └── Actions
```

The important principle is that a web mapping application is not only a collection of visual elements. The elements should be selected and connected according to the **questions the user needs to answer**.


# ArcGIS Experience Builder

In this practical, we will use the same NOAA natural hazard data and Web Map from the previous sessions to create a more flexible **map exploration application** in ArcGIS Experience Builder.

Unlike the previous applications, the main purpose will not be to summarise the data or explore them only through time. The application will allow users to **filter, query, select and inspect individual events**.

We will start from a blank layout and gradually connect individual widgets through shared data sources and actions.

## Create a blank experience

1. Open **ArcGIS Experience Builder** and make sure you are working in **Full mode**.
2. Click **Create new**.
3. Select **Blank fullscreen**.
4. Name the experience:

```text
Natural Hazard Explorer
```

5. Save the experience.

???+ note-fg-color "Why Blank fullscreen?"
    We start with a blank fullscreen template because Experience Builder is not only about configuring widgets. It also allows us to design the application layout and define how individual widgets communicate with each other.

    The result of this practical will be a map-centred working application rather than a scrolling page.

## Add the Map widget

1. Open the **Insert widget** panel.
2. Drag the **Map** widget onto the canvas.
3. Resize it so that it fills the entire page.
4. In the Map widget settings, click **Select map**.
5. Choose the Web Map created in the previous practical.

The Web Map should contain:

- `Earthquake Events`,
- `Tsunami Events`,
- `Volcano Events`,
- your custom VTSE basemap.

### Configure the initial map

Keep the initial view inherited from the Web Map and enable only a small set of useful map tools:

- **Zoom**
- **Home**
- **Search**
- **Layers**
- **Scale bar**
- optionally **Fullscreen**

Keep **Enable pop-up** turned on for now so that the pop-ups configured in the previous practical remain available.

???+ note-fg-color "Pop-ups and Feature Info"
    Later in the practical, we will add a **Feature Info** widget. At that point, the selected feature can be displayed permanently in a side panel and the standard map pop-up can optionally be disabled.

### Test the map

Open **Live view** or Preview and verify that:

- all three event layers are visible,
- the custom basemap loads correctly,
- layer visibility can be changed,
- pop-ups work,
- **Home** returns to the expected initial extent.

## Filter widget

The **Filter** widget limits the features visible in a data source according to one or more attribute expressions. Because the filter changes the shared data source, other widgets using the same layer are filtered as well.

We will first create a **cascading filter** for tsunami events.

### Add the Filter widget

1. Add the **Filter** widget to the application.
2. Place it as a narrow panel on the left side of the map.
3. Click **New filter**.
4. Use:

```text
Web Map → Tsunami Events
```

as the data source.
5. Name the filter:

```text
Find tsunami events
```

### Create a cascading filter

Create the first clause:

```text
Country is [value]
```

Configure the value as:

- **Source type:** Unique
- **Ask for values:** On
- **Input style:** Dropdown
- **Label:** `Country`

Add a second clause and connect it to the first one with **AND**:

```text
Location Name is [value]
```

Configure:

- **Source type:** Unique
- **Ask for values:** On
- **Label:** `Location`
- **Values list:** Filter values based on previous expressions

The second list now depends on the first selection:

```text
Country
   ↓
Location Name
```

For example, after selecting `JAPAN`, the Location list contains only locations that occur in Japanese tsunami records.

Add a third clause:

```text
Maximum Water Height (m) is at least [value]
```

Configure:

- **Ask for values:** On
- **Label:** `Minimum wave height (m)`

The resulting filter is:

```text
Country = user selection
    AND
Location Name = user selection
    AND
Maximum Water Height >= user input
```

### Add filter controls

Under **Advanced tools**, enable:

- **Reset all filters**

This allows users to quickly restore the original map state.

### Pan the map to filtered features

Open the **Action** tab of the Filter widget and configure:

```text
Data filtering changes
        ↓
Map → Pan to
```

Using **Pan to** preserves the user's current map scale and only moves the map towards the filtered features.

???+ note-fg-color "Pan to vs. Zoom to"
    `Zoom to` changes both the map position and scale so that the filtered features fit into the view.

    `Pan to` keeps the current scale and only changes the map position. For an exploratory application, this can provide a more stable user experience.

### Test the filter

Open Live view and try, for example:

```text
Country → JAPAN
Location → select one of the available locations
Minimum wave height → 5
```

The map should show only tsunami events that satisfy all active expressions and pan towards the resulting features.

## Group filter across multiple event layers

A **Group Filter** applies the same user-defined value to compatible fields in several data sources. This is useful when different layers share attributes with the same meaning.

The three NOAA event layers all contain the numeric attributes:

- `Deaths`
- `Missing`
- `Injuries`

We will use them to create one common **Human impact threshold**.

### Create the Group Filter

1. In the existing Filter widget, open the menu next to **New filter**.
2. Choose **New group**.
3. Add all three data sources:

   - `Earthquake Events`
   - `Tsunami Events`
   - `Volcano Events`

4. Name the group:

```text
Human impact threshold
```

5. Choose a numeric field such as `Deaths` as the **Main field**.
6. Under **All fields**, add the following fields from each connected layer:

```text
Deaths
Missing
Injuries
```

All fields in a Group Filter must use the same field type as the Main field.

### Use OR logic within each layer

For each event layer, connect the three fields with **OR**:

```text
Deaths
   OR
Missing
   OR
Injuries
```

Set the operator to:

```text
is at least
```

Enable **Ask for values** and use a label such as:

```text
Minimum reported impact
```

For example, entering:

```text
100
```

returns events for which at least one of the three attributes is 100 or greater:

```text
Deaths >= 100
OR
Missing >= 100
OR
Injuries >= 100
```

The same input value is applied simultaneously to the corresponding fields in all three event layers.

???+ note-fg-color "Why OR?"
    `Missing` and some other casualty attributes are sparsely populated in the NOAA datasets.

    Using **AND** would require an event to meet the threshold in all three fields at the same time. Using **OR** returns an event when at least one reported human-impact measure reaches the selected threshold.

    An empty value does not behave like zero; it simply does not satisfy the numeric condition.

### Pan to the filtered results

Use the same interaction as for the previous filter:

```text
Data filtering changes
        ↓
Map → Pan to
```

The map keeps the user's current scale while moving towards the filtered features.

### Test the Group Filter

Try several threshold values, for example:

```text
100
1000
10000
```

Observe how the same user input filters **Earthquake Events, Tsunami Events and Volcano Events simultaneously**.


## Query widget

The **Query** widget retrieves records that satisfy one or more attribute or spatial conditions.

Unlike the Filter widget, Query creates a **separate output data source** containing the query results. This result set can then be used by other widgets such as Map, List or Table.

### Attribute query: strong earthquakes

1. Add the **Query** widget to the application.
2. Place it in the left panel below the Filter widget.
3. Click **New query**.
4. Use:

```text
Web Map → Earthquake Events
```

as the data source.
5. Name the query:

```text
Strong earthquakes
```

### Configure the attribute filter

Create two expressions connected with **AND**:

```text
Mag is at least [user value]
AND
Year is at least [user value]
```

Enable **Ask for values** for both expressions and use labels such as:

```text
Minimum magnitude
From year
```

For example:

```text
Magnitude ≥ 7
Year ≥ 2000
```

returns strong earthquakes recorded from the selected year onwards.

### Configure the results

Under **Results**, configure the result card so that each record is easy to identify.

For example, use:

- `Location Name` as the heading,
- `Year`,
- `Country`,
- `Mag`,
- optionally `Focal Depth (km)` and `Deaths`.

Use:

```text
Select mode → Single
```

### Show query results on the map

Open the **Action** tab and configure:

```text
Records created
      ↓
Map → Show on map
```

When the query runs, the returned records are displayed as a separate result set in the map.

This demonstrates an important difference between Query and Filter:

```text
Filter → modifies the current view of an existing data source
Query  → creates a new output data source containing the results
```

### Pan to the selected result

Add another action:

```text
Record selection changes
      ↓
Map → Pan to
```

Selecting an earthquake in the Query results moves the map towards that event while preserving the current map scale.

### Test the query

Try:

```text
Minimum magnitude → 7
From year → 2000
```

Verify that:

- a result list is created,
- the returned features appear in the map,
- selecting one record pans the map towards it.

### Spatial query: eruptions in a selected area

Create a second query using the volcanic eruption layer.

1. In the Query widget, click **New query**.
2. Use:

```text
Web Map → Volcano Events
```

as the data source.
3. Name the query:

```text
Eruptions
```

This query will combine a **spatial filter** with an **attribute filter**.

### Configure the spatial filter

Enable **Spatial filter** and allow the user to define the query area interactively in the map.

Use drawing tools such as:

- **Rectangle**
- **Polygon**

Use the spatial relationship:

```text
Intersects
```

The query will return eruption events located inside the geometry drawn by the user.

### Add the VEI attribute filter

Add an attribute expression:

```text
VEI is [user value]
```

Configure the value as:

- **Source type:** Unique
- **Ask for values:** On
- **Input style:** Dropdown
- **Label:** `VEI`

The complete query therefore combines two conditions:

```text
Selected spatial area
        AND
VEI = selected value
```

For example:

> Find all eruption events with **VEI 5** inside a polygon drawn around Southeast Asia.

### Configure the results

Use a result card that includes useful eruption attributes, for example:

- event or volcano name,
- `Country`,
- `Year`,
- `VEI`,
- `Deaths`,
- optionally elevation or volcano type.

Use:

```text
Select mode → Multiple
```

because the purpose of the query is to explore a set of eruption events within the selected area.

### Show results on the map

Configure:

```text
Records created
      ↓
Map → Show on map
```

and:

```text
Record selection changes
      ↓
Map → Pan to
```

The query results become a separate output data source and are displayed in the map.

???+ note-fg-color "Four filtering workflows"
    At this point, the application demonstrates four different ways of limiting or retrieving data:

    **Tsunami Filter**
    : Cascading attribute filter using `Country`, `Location Name` and `Maximum Water Height`.

    **Human Impact Threshold**
    : Group Filter applied simultaneously to `Deaths`, `Missing` and `Injuries` across all three event layers.

    **Earthquakes Query**
    : Attribute query combining `Year` and `Magnitude`.

    **Eruptions Query**
    : Spatial query combined with a categorical `VEI` filter.

## Near Me widget

The **Near Me** widget performs distance-based spatial analysis around a location selected by the user.

In this application, the user will click anywhere in the map, define a search distance and find nearby:

- earthquake events,
- tsunami events,
- volcanic eruption events.

This introduces a different type of interaction than the previous filters and queries: instead of filtering by attributes or a manually drawn polygon, the application performs a **proximity analysis around a selected location**.

### Add the Near Me widget

1. Add the **Near Me** widget to the application.
2. Connect it to the existing **Map** widget.
3. Use:

```text
Search method → Specify a location
```

4. Allow the user to define the location using a **Point**.
5. Set a default search distance such as:

```text
500 km
```

6. Enable **Distance settings** so that the search radius can be changed interactively.

The basic workflow is:

```text
click location
      ↓
search distance
      ↓
find nearby events
```

### Configure analysis layers

If the widget displays:

```text
Analysis is not configured for features in this map.
```

no analysis has yet been assigned to the map layers.

Open the **Analysis** section and add three analyses.

### Earthquake Events

Configure:

- **Layer:** `Earthquake Events`
- **Analysis type:** `Proximity`
- **Label:** `Earthquakes`
- **Display field:** a suitable event or location name

### Tsunami Events

Configure:

- **Layer:** `Tsunami Events`
- **Analysis type:** `Proximity`
- **Label:** `Tsunamis`
- **Display field:** `Location Name`

### Volcano Events

Configure:

- **Layer:** `Volcano Events`
- **Analysis type:** `Proximity`
- **Label:** `Eruptions`
- **Display field:** a suitable volcano or event name

The Near Me configuration should now follow this logic:

```text
Near Me
│
├── Earthquakes → Proximity
├── Tsunamis    → Proximity
└── Eruptions   → Proximity
```

Each Proximity analysis returns all features located within the selected distance.

### Configure the results

In the Results settings, enable useful result information such as:

- analysis icons,
- map symbols,
- approximate distance.

You can also enable:

```text
Filter layers to only show results
```

so that the map temporarily displays only the events returned by the Near Me analysis.

### Test the analysis

Try several locations and search distances, for example:

```text
Japan → 500 km
Indonesia → 500 km
Iceland → 300 km
Southern Italy → 300 km
West Coast of North America → 1000 km
```

Compare how the number and combination of event types changes between locations.

### Add a Summary analysis

Near Me can also **summarise numeric attributes** of the features found within the search area. This is more than a list of nearby events: it creates a small spatially defined statistical overview.

Add another analysis:

- **Layer:** `Earthquake Events`
- **Analysis type:** `Summary`
- **Label:** `Earthquake summary`

Under **Add Summary**, configure several statistics, for example:

```text
COUNT → number of earthquake events
AVERAGE → Mag
MAX → Mag
SUM → Deaths
```

The result answers questions such as:

> How many earthquake events are recorded within 500 km of this location?

> What is their average and maximum magnitude?

> What is the total reported number of deaths?

The Near Me workflow can therefore combine detailed and aggregated results:

```text
Selected location + search distance
              │
              ├── Proximity → individual nearby events
              └── Summary   → statistics for nearby events
```

???+ note-fg-color "Summary statistics"
    Summary analysis can calculate `COUNT`, `SUM`, `AVERAGE`, `MIN` and `MAX` over numeric fields.

    Missing values remain missing and should not be interpreted as zero. For example, `SUM(Deaths)` summarises the reported numeric values available in the selected result set.

???+ note-fg-color "Near Me output"
    Near Me creates output data sources for the analysis results.

    These result sets can later be connected to other widgets, such as a Table, if a more detailed workflow is needed.

## Add Data widget

Experience Builder can also be extended with the **Add Data** widget. It allows users to add additional contextual datasets to the running application, for example from ArcGIS content, a URL or a supported local file.

This can turn a predefined application into a more flexible **working web GIS client**, because users can temporarily combine the prepared NOAA event layers with other contextual data.

For this practical, the widget is optional and does not need to be configured in detail.

???+ note-fg-color "Possible extension"
    Try adding a contextual layer such as tectonic plate boundaries, administrative boundaries or another publicly available dataset and compare it with the natural hazard events.

### What have we built?

The final Experience Builder application demonstrates several different ways of interacting with the same spatial data:

```text
Web Map
   │
   ├── Filter
   │     └── cascading tsunami filter
   │
   ├── Group Filter
   │     └── human impact threshold across all event layers
   │
   ├── Query
   │     ├── attribute query → earthquakes
   │     └── spatial + attribute query → eruptions
   │
   └── Near Me
         ├── Proximity → nearby events
         └── Summary → statistics for nearby earthquakes
```

The important distinction is that the widgets do not all solve the same problem:

- **Filter** changes the currently available features in an existing data source.
- **Group Filter** applies one user-defined condition across several compatible layers.
- **Query** creates a separate result set based on attribute or spatial conditions.
- **Near Me** performs distance-based spatial analysis around a selected location.
- **Add Data** can extend the application with additional contextual datasets.

!!! abstract "Final application"
    Your **Natural Hazard Explorer** should contain:

    - the NOAA Web Map with the custom VTSE basemap,
    - a cascading tsunami Filter,
    - a Human Impact Group Filter across all three event layers,
    - an earthquake attribute Query,
    - an eruption spatial + VEI Query,
    - a Near Me proximity analysis for all three event types,
    - an earthquake Summary analysis in Near Me.

    Test the application in Live view and verify that the individual widgets interact with the map and data as expected.