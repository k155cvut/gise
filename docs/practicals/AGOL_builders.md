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

<hr/>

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

<hr/>

# Web Map

## Create a Web Map

Open **Map Viewer** and create a new map containing:

- your custom VTSE basemap,
- `Earthquake Events – App`,
- `Volcano Events – App`,
- `Tsunami Events – App`.

### Configure the thematic layers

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
<hr/>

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

<hr/>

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

<hr/>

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

<hr/>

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
