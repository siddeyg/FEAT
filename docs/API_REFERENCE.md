# FEAT API Reference

## Overview

This document provides detailed API documentation for all functions, callbacks, and components in the FEAT application.

## Table of Contents

1. [Global Variables](#global-variables)
2. [Utility Functions](#utility-functions)
3. [Dash Callbacks](#dash-callbacks)
4. [Layout Components](#layout-components)
5. [Configuration Objects](#configuration-objects)

---

## Global Variables

### `df`
**Type:** `pandas.DataFrame`
**Scope:** Module-level global
**Purpose:** Stores the current fact-check dataset

**Columns:**
- `Claim Text`: The claim being fact-checked
- `Claim Review`: URL to the fact-check review
- `Source Name`: Name of the fact-checking organization
- `Verdict`: The fact-check verdict
- `Review Publication Date`: Date the review was published
- `Tags`: List of associated topic tags
- Additional metadata fields

### `csv_filename`
**Type:** `str`
**Scope:** Module-level global
**Purpose:** Stores the temporary CSV filename for the current search

**Format:** `{query}_{timestamp}.csv`

---

## Utility Functions

### `create_info_card(title, icon_class, body_id)`

Creates a standardized information card component for displaying metrics.

**Parameters:**
- `title` (str): Card header text
- `icon_class` (str): Font Awesome icon class (e.g., "fas fa-search")
- `body_id` (str): HTML element ID for the card body content

**Returns:** `dbc.Card` - A Dash Bootstrap Card component

**Example:**
```python
card = create_info_card("Search Query", "fas fa-search", "panel-search-query")
```

**Usage in Application:**
- Search Query display (app.py:332)
- Number of Results display (app.py:334)
- Unique Sources display (app.py:336)
- Unique Tags display (app.py:338)

**Styling:**
- Header: Bold font weight
- Body: Centered text, 20px font size, bold
- Shadow effect applied
- Full height (h-100)

---

### `normalize_text(text)`

Internal utility function for text normalization.

**Parameters:**
- `text` (str): Input text string

**Returns:** `str` - Normalized text

**Transformations:**
1. Remove trailing periods
2. Convert to lowercase

**Location:** app.py:115-118

**Example:**
```python
normalize_text("False.") # Returns: "false"
normalize_text("TRUE") # Returns: "true"
```

---

## Dash Callbacks

### 1. `toggle_collapse(*values)`

Controls the visibility of chart sections based on toggle switch states.

**Decorator:**
```python
@app.callback(
    [Output(f"collapse-{chart_id}", "is_open") for chart_id in [
        "verdict-chart", "tags-chart", "claims-timeline", "sources-bar-chart", "network-graph"]],
    [Input(f"toggle-{chart_id}", "value") for chart_id in [
        "verdict-chart", "tags-chart", "claims-timeline", "sources-bar-chart", "network-graph"]]
)
```

**Location:** app.py:54-61

**Parameters:**
- `*values`: Variable number of toggle switch values (lists containing 1 or empty)

**Returns:** `list[bool]` - List of 5 boolean values indicating collapse states

**Logic:**
```python
return [1 in value for value in values]
```

**Behavior:**
- If toggle value is `[1]`, section is visible (True)
- If toggle value is `[]`, section is hidden (False)

**Connected Components:**
| Toggle ID | Collapse ID | Chart |
|-----------|-------------|-------|
| toggle-verdict-chart | collapse-verdict-chart | Verdict Distribution |
| toggle-tags-chart | collapse-tags-chart | Tags Volume |
| toggle-claims-timeline | collapse-claims-timeline | Claims Timeline |
| toggle-sources-bar-chart | collapse-sources-bar-chart | Source Volume |
| toggle-network-graph | collapse-network-graph | Network Graph |

---

### 2. `generate_csv(n_clicks)`

Generates and triggers download of CSV file containing current results.

**Decorator:**
```python
@app.callback(
    Output("download-csv", "data"),
    Input("btn-download-csv", "n_clicks"),
    prevent_initial_call=True
)
```

**Location:** app.py:63-66

**Parameters:**
- `n_clicks` (int): Number of times download button has been clicked

**Returns:** `dcc.send_data_frame` - CSV download trigger

**Behavior:**
1. Checks if download button was clicked (`n_clicks` is truthy)
2. Verifies `df` exists in global namespace
3. Verifies DataFrame is not empty
4. Triggers CSV download with current filename

**Error Handling:**
- Returns `None` if conditions not met
- No explicit error messages to user

**Usage:**
```python
# Triggered by clicking "Download CSV" button
# Downloads file as: {query}_{timestamp}.csv
```

---

### 3. `update_charts(n_clicks, query, language, num_results, graph_checkbox)`

Main callback function that orchestrates data fetching, processing, and visualization.

**Decorator:**
```python
@app.callback(
    [
        Output("verdict-pie-chart", "figure"),
        Output("tags-bar-chart", "figure"),
        Output("claims-timeline", "figure"),
        Output("sources-bar-chart", "figure"),
        Output("panel-search-query", "children"),
        Output("panel-num-results", "children"),
        Output("panel-unique-sources", "children"),
        Output("panel-unique-tags", "children"),
        Output("factcheck-table", "columns"),
        Output("factcheck-table", "data"),
        Output("network-graph", "elements")
    ],
    [
        Input("search-button", "n_clicks"),
        State("query-input", "value"),
        State("language-input", "value"),
        State("num-results-input", "value"),
        State("graph-checkbox", "value")
    ],
    prevent_initial_call=True
)
```

**Location:** app.py:69-264

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| n_clicks | int | - | Search button click count |
| query | str | None | Search query string |
| language | str | None | ISO 639-1 language code |
| num_results | int | None | Maximum number of results |
| graph_checkbox | list | [] | Graph generation toggle |

**Returns:** `tuple` - 11 elements:

1. **verdict_fig** (`plotly.graph_objects.Figure`): Pie chart of verdict distribution
2. **tags_fig** (`plotly.graph_objects.Figure`): Bar chart of tag volumes
3. **timeline_fig** (`plotly.graph_objects.Figure`): Scatter plot of claims over time
4. **sources_fig** (`plotly.graph_objects.Figure`): Horizontal bar chart of source volumes
5. **search_query_display** (`str`): Formatted search query
6. **num_results_display** (`str`): Formatted result count
7. **unique_sources_display** (`str`): Formatted unique source count
8. **unique_tags_display** (`str`): Formatted unique tag count
9. **columns** (`list[dict]`): DataTable column definitions
10. **data** (`list[dict]`): DataTable row data
11. **network_elements** (`list[dict]`): Cytoscape graph elements

**Processing Pipeline:**

#### Stage 1: Validation (app.py:94-97)
```python
if n_clicks < 1 or not query:
    return empty_fig, empty_fig, empty_fig, empty_fig, "N/A", "0 Results", "0 Unique Sources", "0 Unique Tags"
```

#### Stage 2: Data Fetching (app.py:101-110)
```python
fact_check_lib = FactCheckLib(
    query=query,
    language=language or 'all',
    num_results=num_results or 100,
    csv_filename=csv_filename
)
fact_check_lib.process()
df = pd.read_csv(csv_filename, encoding='utf-8')
```

#### Stage 3: Tag Processing (app.py:112-113)
```python
df['Tags'] = df['Tags'].apply(lambda x: ast.literal_eval(x) if isinstance(x, str) else x)
tags_df = df.explode('Tags')
```

#### Stage 4: Verdict Normalization (app.py:115-185)
70+ language-specific string replacements to standardize verdicts.

**Example Transformations:**
```python
"falso" → "false"          # Spanish
"faux" → "false"           # French
"yanlış" → "false"         # Turkish
"pants on fire" → "false"  # PolitiFact rating
"four pinocchios" → "false" # Washington Post rating
```

#### Stage 5: Verdict Grouping (app.py:186-188)
```python
verdict_counts = df['Verdict'].value_counts(normalize=True) * 100
small_verdicts = verdict_counts[verdict_counts < 2].index
df['Verdict Grouped'] = df['Verdict'].apply(lambda x: 'other' if x in small_verdicts else x)
```
Verdicts representing less than 2% of total are grouped as "other".

#### Stage 6: Visualization Generation (app.py:190-207)

**Verdict Pie Chart:**
```python
verdict_fig = px.pie(df, names='Verdict Grouped', title='Verdict Distribution')
verdict_fig.update_traces(textinfo='percent+label')
```

**Tags Bar Chart:**
```python
tags_fig = px.bar(
    tags_df['Tags'].value_counts().reset_index(),
    x='index',
    y='Tags',
    title='Tags Volume',
    labels={'index': 'Tag', 'Tags': 'Count'}
)
```

**Claims Timeline:**
```python
df['Review Publication Date'] = pd.to_datetime(df['Review Publication Date'])
timeline_fig = px.scatter(
    df,
    x='Review Publication Date',
    y='Verdict Grouped',
    color='Verdict Grouped',
    title='Timeline of Claims'
)
```

**Source Volume Chart:**
```python
sources_counts = df['Source Name'].value_counts().reset_index()
sources_fig = px.bar(
    sources_counts,
    x='Source Name',
    y='index',
    orientation='h',
    title='Source Volume'
)
```

#### Stage 7: Info Panel Data (app.py:209-214)
```python
search_query_display = query if query else "Not specified"
num_results_display = f"{len(df)} Results"
unique_sources_display = f"{df['Source Name'].nunique()} Unique Sources"
unique_tags_display = f"{df.explode('Tags')['Tags'].nunique()} Unique Tags"
```

#### Stage 8: DataTable Preparation (app.py:216-222)
```python
df['Tags'] = df['Tags'].apply(
    lambda tags_list: ', '.join(tags_list) if isinstance(tags_list, list) else tags_list
)
columns = [{"name": col, "id": col} for col in df.columns]
data = df.to_dict('records')
```

#### Stage 9: Network Graph Construction (app.py:224-257)
Only executed if `'ON' in graph_checkbox`:

```python
# Create source nodes (blue circles)
nodes = [{'data': {'id': src, 'label': src}, 'classes': 'source'}
         for src in df['Source Name'].unique()]

# Create tag nodes (red circles)
nodes += [{'data': {'id': tag, 'label': tag}, 'classes': 'tag'}
          for tag in set().union(*(df['Tags'].dropna()))]

# Create edges (avoiding duplicates)
added_edges = set()
edges = []
for _, row in df.iterrows():
    src = row['Source Name']
    tags = row['Tags'] if isinstance(row['Tags'], list) else []
    for tag in tags:
        edge_identifier = (src, tag)
        if edge_identifier not in added_edges:
            edges.append({'data': {'source': src, 'target': tag}})
            added_edges.add(edge_identifier)

network_elements = nodes + edges
```

#### Stage 10: Cleanup (app.py:259-262)
```python
try:
    os.remove(csv_filename)
except Exception as e:
    print(f"Could not remove CSV file: {e}")
```

**Error Handling:**

```python
try:
    # Data fetching and processing
except Exception as e:
    print(f"Error processing FactCheckLib: {e}")
    error_fig = px.scatter(title="Error fetching data")
    return error_fig, error_fig, error_fig, error_fig, query, "Error", "Error", "Error"
```

---

## Layout Components

### Application Layout Structure

```python
app.layout = dbc.Container(fluid=True, children=[...])
```

**Location:** app.py:267-468

### Component Hierarchy

```
Container (fluid)
├── Row: Header
│   └── Col: Logo Image
├── Hr
├── H2: "Search"
├── Row: Search Interface
│   ├── Col: Query Input
│   ├── Col: Language Input (with Tooltip)
│   ├── Col: Results Input (with Tooltip)
│   ├── Col: Graph Checkbox (with Tooltip)
│   ├── Col: Search Button
│   ├── Col: Download Button
│   └── Download Component
├── Hr
├── Row: Info Cards
│   ├── Col: Search Query Card
│   ├── Col: Num Results Card
│   ├── Col: Unique Sources Card
│   └── Col: Unique Tags Card
├── Hr
├── H2: "Analytics"
├── Row: Top Charts
│   ├── Col: Verdict Chart (with Toggle & Collapse)
│   └── Col: Tags Chart (with Toggle & Collapse)
├── Hr
├── Row: Bottom Charts
│   ├── Col: Timeline Chart (with Toggle & Collapse)
│   └── Col: Sources Chart (with Toggle & Collapse)
├── Hr
├── P: "Source > Node graph"
├── Row: Network Graph
│   └── Col: Cytoscape Graph (with Toggle & Collapse)
├── Hr
├── H2: "Fact Check Details"
└── Row: Data Table
    └── Col: DataTable
```

### Input Components

#### Query Input
```python
dcc.Input(
    id="query-input",
    type="text",
    placeholder="Enter a query...",
    className="form-control mb-2",
    debounce=True
)
```

#### Language Input
```python
dcc.Input(
    id="language-input",
    type="text",
    placeholder="Language (default: all)",
    className="form-control mb-2",
    debounce=True
)
```
Tooltip: "Use ISO 639-1 language codes (e.g., 'en' for English, 'es' for Spanish)."

#### Number of Results Input
```python
dcc.Input(
    id="num-results-input",
    type="number",
    placeholder="# Results (default: 100)",
    className="form-control mb-2",
    debounce=True
)
```
Tooltip: "Max: 10.000"

#### Graph Checkbox
```python
dbc.Checklist(
    options=[{"label": " Generate Graph", "value": "ON"}],
    value=[],
    id="graph-checkbox",
    switch=True
)
```
Tooltip: "Enabling this option will generate a network graph of sources and tags. Be cautious with large datasets as it might slow down the response."

### Output Components

#### Verdict Pie Chart
```python
dcc.Graph(id="verdict-pie-chart")
```
Type: Pie Chart
Data: Verdict distribution with percentages

#### Tags Bar Chart
```python
dcc.Graph(id="tags-bar-chart")
```
Type: Vertical Bar Chart
Data: Tag frequency counts

#### Claims Timeline
```python
dcc.Graph(id="claims-timeline")
```
Type: Scatter Plot
Data: Claims over time, colored by verdict

#### Sources Bar Chart
```python
dcc.Graph(id="sources-bar-chart")
```
Type: Horizontal Bar Chart
Data: Fact-checking sources ranked by volume

#### Network Graph
```python
cyto.Cytoscape(
    id='network-graph',
    layout=layout,
    style={'width': '100%', 'height': '400px'},
    elements=[],
    stylesheet=stylesheet
)
```

#### Data Table
```python
dash_table.DataTable(
    id='factcheck-table',
    filter_action="native",
    sort_action="native",
    page_action="native",
    page_size=10,
    style_table={'overflowX': 'auto'},
    ...
)
```

---

## Configuration Objects

### Network Graph Layout
```python
layout = {
    'name': 'cose',              # COSE algorithm
    'idealEdgeLength': 350,       # Preferred edge length
    'nodeOverlap': 10,            # Minimum node spacing
    'refresh': 20,                # Refresh iterations
    'fit': True,                  # Fit to viewport
    'padding': 30,                # Viewport padding
    'randomize': False,           # Deterministic layout
    'componentSpacing': 100,      # Space between components
    'nodeRepulsion': 800000,      # Node repulsion force
    'edgeElasticity': 100,        # Edge spring force
    'nestingFactor': 20,          # Nesting strength
}
```

### Network Graph Stylesheet
```python
stylesheet = [
    {
        'selector': 'node',
        'style': {
            'content': 'data(label)',
            'text-valign': 'center',
            'text-halign': 'center',
            'font-size': '10px',
            'font-family': 'Helvetica'
        }
    },
    {
        'selector': 'node.source',
        'style': {
            'background-color': '#636efa',
            'color': '#000000',
            'width': '50px',
            'height': '50px',
            'border-color': '#4e57c6',
            'border-width': 2,
            'shape': 'ellipse'
        }
    },
    {
        'selector': 'node.tag',
        'style': {
            'background-color': '#ef553b',
            'color': '#000000',
            'width': '40px',
            'height': '40px',
            'border-color': '#bc422e',
            'border-width': 2,
            'shape': 'ellipse'
        }
    },
    {
        'selector': 'edge',
        'style': {
            'curve-style': 'bezier',
            'width': 2,
            'line-color': '#ABB2B9',
            'target-arrow-color': '#ABB2B9',
            'target-arrow-shape': 'triangle'
        }
    }
]
```

---

## Data Structures

### DataFrame Schema

| Column Name | Type | Description |
|-------------|------|-------------|
| Claim Text | str | The claim being fact-checked |
| Claim Review | str | URL to the review |
| Source Name | str | Fact-checking organization |
| Verdict | str | Original verdict (before normalization) |
| Verdict Grouped | str | Normalized verdict |
| Review Publication Date | datetime | Publication date |
| Tags | list[str] | Topic tags |

### Cytoscape Element Structure

**Node (Source):**
```python
{
    'data': {
        'id': 'Source Name',
        'label': 'Source Name'
    },
    'classes': 'source'
}
```

**Node (Tag):**
```python
{
    'data': {
        'id': 'Tag Name',
        'label': 'Tag Name'
    },
    'classes': 'tag'
}
```

**Edge:**
```python
{
    'data': {
        'source': 'Source Name',
        'target': 'Tag Name'
    }
}
```

---

## Constants

### Default Values
- **Default Language:** `'all'`
- **Default Results:** `100`
- **Max Results:** `10,000` (as per tooltip)
- **Default Port:** `8050`
- **Table Page Size:** `10`
- **Verdict Grouping Threshold:** `2%`

### Color Palette
- **Source Nodes:** `#636efa` (Blue)
- **Tag Nodes:** `#ef553b` (Red)
- **Download Button:** `#00cc96` (Green)
- **Edge Color:** `#ABB2B9` (Gray)

---

## Usage Examples

### Example 1: Basic Search
```python
# User inputs:
query = "climate change"
language = "en"
num_results = 50
graph_checkbox = []

# Callback executes and returns 11 outputs
```

### Example 2: Multi-Language Search with Graph
```python
# User inputs:
query = "vaccine"
language = "all"
num_results = 200
graph_checkbox = ["ON"]

# Callback generates visualizations including network graph
```

### Example 3: Download Results
```python
# User performs search, then clicks "Download CSV"
# CSV file downloaded: vaccine_1234567890.csv
```

---

## Performance Characteristics

### Time Complexity

| Operation | Complexity | Notes |
|-----------|-----------|-------|
| Verdict Normalization | O(n × m) | n = rows, m = replacements (70+) |
| Tag Explosion | O(n × t) | t = avg tags per row |
| Network Graph | O(s × t) | s = sources, t = tags |
| Table Rendering | O(n) | Dash handles pagination |

### Space Complexity

| Component | Space | Notes |
|-----------|-------|-------|
| DataFrame | O(n × c) | n = rows, c = columns |
| Network Elements | O(s + t + e) | s = sources, t = tags, e = edges |
| Cached Figures | O(1) | Stored in browser |

---

## Error Codes

The application does not use structured error codes. Error handling is minimal:

| Scenario | Behavior |
|----------|----------|
| API Failure | Shows "Error fetching data" in charts |
| Empty Query | Returns empty figures with "Waiting for data..." |
| CSV Deletion Failure | Prints to console, continues execution |
| Invalid Tag Format | May cause callback to fail |

---

## Future API Enhancements

### Recommended Additions

1. **Structured Error Responses**
   ```python
   {
       'status': 'error',
       'code': 'API_FAILURE',
       'message': 'Could not reach Fact Check API'
   }
   ```

2. **Caching System**
   ```python
   @cache.memoize(timeout=300)
   def fetch_and_process(query, language, num_results):
       # Implementation
   ```

3. **Pagination API**
   ```python
   def get_results(query, page=1, page_size=100):
       # Implementation
   ```

4. **Export Formats**
   ```python
   def export_data(format='csv'):
       # Support for CSV, JSON, Excel
   ```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Unknown | Initial release |
| Current | 2025 | Active version documented here |

---

## Dependencies API

### FactCheckLib
```python
from factcheckexplorer.factcheckexplorer import FactCheckLib

fact_check_lib = FactCheckLib(
    query: str,
    language: str = 'all',
    num_results: int = 100,
    csv_filename: str
)
fact_check_lib.process()  # Fetches data and writes CSV
```

### Dash
See official Dash documentation: https://dash.plotly.com/

### Plotly
See official Plotly documentation: https://plotly.com/python/

---

This API reference is comprehensive and should be updated as the application evolves.
