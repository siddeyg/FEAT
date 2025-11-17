# FEAT Architecture Documentation

## Overview

FEAT (Factcheck Explorer Analysis Tool) is a web-based data visualization and analysis platform built using the Dash framework. It provides an interactive interface for exploring fact-checking data from the Google Fact Check Explorer API.

## Technology Stack

### Core Technologies
- **Python 3.6+**: Primary programming language
- **Dash 2.16.1**: Web application framework
- **Plotly 5.20.0**: Interactive visualization library
- **Pandas 1.5.3**: Data manipulation and analysis
- **Dash Bootstrap Components 1.5.0**: UI component library
- **Dash Cytoscape 1.0.0**: Network graph visualization

### External Dependencies
- **FactCheckExplorer Library**: Custom library for interfacing with Google Fact Check Explorer API
- **Requests**: HTTP library for API calls

## Application Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    User Interface (Browser)              │
│                  (Dash/Plotly/Bootstrap)                 │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ HTTP/WebSocket
                     │
┌────────────────────▼────────────────────────────────────┐
│                 Dash Application Server                  │
│                      (app.py)                            │
│  ┌──────────────────────────────────────────────────┐  │
│  │           Callback Functions                      │  │
│  │  - update_charts()                                │  │
│  │  - toggle_collapse()                              │  │
│  │  - generate_csv()                                 │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ API Calls
                     │
┌────────────────────▼────────────────────────────────────┐
│              FactCheckExplorer Library                   │
│         (External Python Package)                        │
└────────────────────┬────────────────────────────────────┘
                     │
                     │ HTTP Requests
                     │
┌────────────────────▼────────────────────────────────────┐
│         Google Fact Check Explorer API                   │
└──────────────────────────────────────────────────────────┘
```

## Component Architecture

### 1. Layout Components

The application uses a component-based architecture with the following main sections:

#### Header Section
- Application logo
- Branding elements

#### Search Interface
- Query input field
- Language selector (ISO 639-1 codes)
- Results count input
- Graph generation toggle
- Search and download buttons

#### Information Panel
- Search query display
- Results count display
- Unique sources counter
- Unique tags counter

#### Analytics Section
- Verdict Distribution (Pie Chart)
- Tags Volume (Bar Chart)
- Claims Timeline (Scatter Plot)
- Source Volume (Horizontal Bar Chart)
- Network Graph (Cytoscape Graph)

#### Data Table Section
- Interactive DataTable with filtering, sorting, and pagination

### 2. State Management

The application uses a mixed state management approach:

#### Global State
```python
global df, csv_filename
```
- **df**: Pandas DataFrame containing fact-check results
- **csv_filename**: Temporary CSV file name for data storage

#### Component State
- Managed through Dash's reactive callback system
- Input/State/Output decorators define data flow
- Component values stored in browser session

### 3. Callback System

The application implements three main callbacks:

#### `toggle_collapse(*values)` (app.py:54-61)
- **Purpose**: Control visibility of chart sections
- **Inputs**: 5 toggle switches (one per chart)
- **Outputs**: 5 collapse states
- **Pattern**: Direct 1:1 mapping

#### `generate_csv(n_clicks)` (app.py:63-66)
- **Purpose**: Export data to CSV
- **Input**: Download button click
- **Output**: CSV file download
- **Pattern**: Event-driven download

#### `update_charts(...)` (app.py:69-264)
- **Purpose**: Main data processing and visualization
- **Inputs**: Search button, query, language, num_results, graph_checkbox
- **Outputs**: 11 different components (charts, panels, table, graph)
- **Pattern**: Complex multi-output callback

## Data Flow

### 1. User Interaction Flow

```
User Input → Search Button Click → update_charts() Callback →
FactCheckLib API Call → Data Processing → Visualization Generation →
UI Update
```

### 2. Data Processing Pipeline

```
1. Query Submission
   ↓
2. FactCheckLib Initialization
   ↓
3. API Data Fetch & CSV Export
   ↓
4. CSV Import to DataFrame
   ↓
5. Data Cleaning & Normalization
   ↓
6. Tag Processing (ast.literal_eval)
   ↓
7. Verdict Normalization (multi-language)
   ↓
8. Aggregations & Grouping
   ↓
9. Visualization Generation
   ↓
10. Network Graph Construction (optional)
   ↓
11. UI Component Update
   ↓
12. Temporary File Cleanup
```

## Key Design Patterns

### 1. Reactive Programming
- Uses Dash's reactive callback system
- Declarative UI updates based on state changes
- Automatic dependency tracking

### 2. Multi-Language Support
- Verdict normalization for 20+ languages
- Pattern matching for consistent categorization
- Extensible translation system

### 3. Lazy Loading
- Network graph generation is optional
- Reduces computational overhead for large datasets
- User-controlled feature activation

### 4. Component Reusability
- `create_info_card()` factory function
- Consistent styling and structure
- DRY principle applied

## Data Normalization System

### Verdict Normalization (app.py:115-185)

The application implements a comprehensive verdict normalization system:

**Supported Languages:**
- Spanish (falso → false)
- French (faux → false)
- Turkish (yanlış → false)
- Bengali (মিথ্যা → false)
- German (falsch → false)
- Russian (неверно → false)
- Ukrainian (помилковий → false)
- Chinese (錯誤 → false)
- Japanese (錯誤な → false)
- Italian (notizia false → false)
- Polish (fałsz → false)
- Finnish (epätosi → false)
- And many more...

**Normalization Rules:**
1. Convert to lowercase
2. Remove trailing periods
3. Map language-specific terms to English equivalents
4. Consolidate similar verdicts (e.g., "mostly true" → "half true")
5. Handle special rating systems (e.g., "pants on fire", "pinocchios")

### Tag Processing

Tags are processed from string representations to list objects:
```python
df['Tags'] = df['Tags'].apply(lambda x: ast.literal_eval(x) if isinstance(x, str) else x)
```

## Network Graph Architecture

### Graph Construction (app.py:224-257)

The network graph uses a bipartite structure:

**Node Types:**
1. **Source Nodes** (Blue Circles)
   - Represent fact-checking organizations
   - Size: 50px
   - Color: #636efa

2. **Tag Nodes** (Red Circles)
   - Represent topic tags
   - Size: 40px
   - Color: #ef553b

**Edge Construction:**
- Edges connect sources to their associated tags
- Duplicate edges are prevented using a set-based tracking system
- Bidirectional relationships not supported

**Layout Algorithm:**
- COSE (Compound Spring Embedder)
- Force-directed graph layout
- Configurable parameters:
  - idealEdgeLength: 350
  - nodeRepulsion: 800000
  - edgeElasticity: 100

## Styling System

### Theme
- Bootstrap SANDSTONE theme
- Monospace font for interface elements
- Custom color palette matching Plotly defaults

### Responsive Design
- Fluid container layout
- Grid-based column system
- Mobile-friendly components

## File Structure

```
FEAT/
├── app.py                 # Main application file
├── requirements.txt       # Python dependencies
├── README.md             # User documentation
├── assets/               # Static assets
│   ├── FEAT.png         # Application logo
│   └── *.png            # Dashboard screenshots
└── docs/                # Documentation (to be created)
    ├── ARCHITECTURE.md
    ├── API_REFERENCE.md
    ├── BUG_REPORT.md
    └── DEPLOYMENT.md
```

## Performance Considerations

### Strengths
- Efficient Pandas operations for data processing
- Client-side interactivity through Plotly
- Lazy loading of network graphs

### Potential Bottlenecks
1. **Large Dataset Processing**: The verdict normalization involves 70+ string replacements per row
2. **Network Graph Generation**: Can be slow with thousands of nodes
3. **API Rate Limiting**: Dependent on Google Fact Check Explorer API limits
4. **Memory Usage**: Global DataFrame persists in memory

### Optimization Opportunities
1. Cache processed data
2. Implement pagination for large datasets
3. Use Dask for large-scale data processing
4. Add request throttling
5. Implement database storage instead of in-memory DataFrames

## Security Considerations

### Current Implementation
- `ast.literal_eval()` is used for safe evaluation of tag lists
- No user authentication system
- No input sanitization beyond Dash's defaults

### Recommendations
1. Add input validation for query parameters
2. Implement rate limiting
3. Add CSRF protection for production deployment
4. Sanitize user inputs before API calls
5. Add authentication if handling sensitive data

## Deployment Architecture

### Development
- Local Flask development server
- Port 8050 (default)
- Debug mode available

### Production (Render.com)
- WSGI server (Gunicorn recommended)
- Environment variable configuration
- Horizontal scaling possible

## Extension Points

### Adding New Visualizations
1. Create new callback function
2. Add output component to layout
3. Process data in callback
4. Return Plotly figure object

### Adding New Languages
1. Extend verdict normalization chain
2. Add language-specific patterns
3. Update documentation

### Custom Data Sources
1. Replace FactCheckLib with custom API client
2. Maintain DataFrame structure
3. Ensure column compatibility

## Testing Strategy

### Recommended Test Coverage
1. **Unit Tests**
   - Verdict normalization function
   - Tag processing functions
   - Network graph construction

2. **Integration Tests**
   - Callback functionality
   - Data flow through pipeline
   - API integration

3. **UI Tests**
   - Component rendering
   - User interaction flows
   - Responsive design

## Conclusion

FEAT demonstrates a solid architecture for a data visualization application. The use of Dash and Plotly provides powerful interactive capabilities, while the modular callback system allows for maintainable code. The main areas for improvement include state management, error handling, and performance optimization for large datasets.
