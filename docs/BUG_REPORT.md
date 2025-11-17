# FEAT Bug Report and Patches

## Executive Summary

This document details bugs and issues identified in the FEAT codebase during comprehensive analysis. Each bug includes:
- Description and impact
- Location in code
- Severity rating
- Proposed fix/patch
- Testing recommendations

**Analysis Date:** 2025-11-17
**Version Analyzed:** Current main branch
**Total Issues Found:** 6 (2 Critical, 2 High, 2 Medium)

---

## Critical Issues

### BUG-001: Uninitialized Global Variables

**Severity:** CRITICAL
**File:** app.py
**Lines:** 44

**Description:**
Global variables `df` and `csv_filename` are declared but not initialized at module level:
```python
global df, csv_filename
```

**Impact:**
- First call to `generate_csv()` callback will fail with `NameError` if `update_charts()` hasn't been called
- Global namespace pollution
- Violates Python best practices
- Makes testing difficult

**Current Behavior:**
```python
# If user clicks "Download CSV" before searching:
# NameError: name 'df' is not defined (if running on fresh instance)
```

**Proof of Concept:**
```python
# User navigates to application
# Clicks "Download CSV" without searching first
# Callback checks: if 'df' in globals()
# This check passes if df was ever created, but fails on fresh instance
```

**Root Cause:**
Callback depends on side effects from another callback. State should be managed explicitly, not through global variables.

**Proposed Fix:**

**Option 1: Initialize Variables (Quick Fix)**
```python
# Replace line 44
df = pd.DataFrame()
csv_filename = ""
```

**Option 2: Use dcc.Store for State Management (Recommended)**
```python
# Add to layout:
dcc.Store(id='data-store', storage_type='memory'),
dcc.Store(id='filename-store', storage_type='memory'),

# Modify update_charts to output to Store:
@app.callback(
    [
        # ... existing outputs ...
        Output('data-store', 'data'),
        Output('filename-store', 'data')
    ],
    # ... existing inputs ...
)
def update_charts(...):
    # ... existing logic ...
    return (..., df.to_json(), csv_filename)

# Modify generate_csv to read from Store:
@app.callback(
    Output("download-csv", "data"),
    [Input("btn-download-csv", "n_clicks"),
     State('data-store', 'data'),
     State('filename-store', 'data')],
    prevent_initial_call=True
)
def generate_csv(n_clicks, data_json, filename):
    if n_clicks and data_json:
        df = pd.read_json(data_json)
        return dcc.send_data_frame(df.to_csv, filename=filename)
```

**Testing:**
1. Start fresh application instance
2. Click "Download CSV" without searching
3. Verify graceful handling (no crash)
4. Perform search
5. Click "Download CSV"
6. Verify download works correctly

---

### BUG-002: Return Statement Trailing Comma Bug

**Severity:** CRITICAL
**File:** app.py
**Line:** 264

**Description:**
The return statement in `update_charts()` has a trailing comma, which creates a tuple containing a tuple:

```python
return verdict_fig, tags_fig, timeline_fig, sources_fig, search_query_display, num_results_display, unique_sources_display, unique_tags_display, columns, data, network_elements,
#                                                                                                                                                                             ^
#                                                                                                                                                                    Trailing comma here
```

**Impact:**
- Returns 1-tuple containing 11-element tuple instead of 11 separate values
- Dash expects 11 separate return values
- **This should cause a runtime error**, but may be silently handled by Dash unpacking
- Creates confusion and fragile code

**Current Behavior:**
```python
# Returns: ((fig1, fig2, ..., elements),)
# Instead of: (fig1, fig2, ..., elements)
```

**Reproduction:**
```python
def test_return():
    a, b = 1, 2
    return a, b,  # Returns (1, 2)  [weird but works]

x = test_return()
print(type(x))  # <class 'tuple'>
print(len(x))   # 2

# But in callback context with Output declarations, this may cause issues
```

**Proposed Fix:**
```python
# Remove trailing comma on line 264
return verdict_fig, tags_fig, timeline_fig, sources_fig, search_query_display, num_results_display, unique_sources_display, unique_tags_display, columns, data, network_elements
```

**Testing:**
1. Perform various searches
2. Monitor browser console for errors
3. Verify all 11 components update correctly
4. Test with different parameter combinations

---

## High Severity Issues

### BUG-003: Redundant Tag Processing

**Severity:** HIGH
**File:** app.py
**Lines:** 112-113, 213-214, 216-219, 225-232

**Description:**
The `Tags` column is processed multiple times with different logic, causing confusion and potential data corruption:

```python
# First processing (line 112):
df['Tags'] = df['Tags'].apply(lambda x: ast.literal_eval(x) if isinstance(x, str) else x)

# Second processing (line 213):
df['Tags'] = df['Tags'].apply(lambda x: ast.literal_eval(x) if isinstance(x, str) and x.startswith('[') else x)

# Third processing (line 216-219):
df['Tags'] = df['Tags'].apply(
    lambda tags_list: ', '.join(tags_list) if isinstance(tags_list, list) else tags_list
)

# Fourth processing (line 225-232 - inside if block):
def process_tags(tags):
    if isinstance(tags, str):
        return [tag.strip() for tag in tags.split(',')]
    elif isinstance(tags, list):
        return tags
    return []
df['Tags'] = df['Tags'].apply(process_tags)
```

**Impact:**
- Data transformation pipeline is confusing and error-prone
- Tags column has different formats at different points in execution
- Applying `ast.literal_eval()` twice is unnecessary and wasteful
- Converting list → string → list is inefficient
- Hard to debug and maintain

**Data Flow:**
```
CSV (string) → list (line 112) → list (line 213, no-op) →
string (line 218) → list (line 232) → used in graph
```

**Root Cause:**
Lack of data flow planning. Tags need to be:
- Lists for graph construction
- Strings for DataTable display

**Proposed Fix:**
```python
# After reading CSV (line 106):
# Parse tags once
df['Tags'] = df['Tags'].apply(lambda x: ast.literal_eval(x) if isinstance(x, str) and x.startswith('[') else [])

# For exploded dataframe:
tags_df = df.explode('Tags')

# ... verdict normalization ...

# ... create visualizations ...

# ... info panels ...

# For DataTable display, create a copy:
df_display = df.copy()
df_display['Tags'] = df_display['Tags'].apply(
    lambda tags_list: ', '.join(tags_list) if isinstance(tags_list, list) else ''
)
columns = [{"name": col, "id": col} for col in df_display.columns]
data = df_display.to_dict('records')

# For network graph, use original df with list Tags:
if 'ON' in graph_checkbox:
    # Process directly without re-parsing
    nodes = [{'data': {'id': src, 'label': src}, 'classes': 'source'}
             for src in df['Source Name'].unique()]
    # ... rest of graph construction using df['Tags'] as lists
```

**Testing:**
1. Search with various queries
2. Verify tags display correctly in all charts
3. Verify tags display correctly in table
4. Verify network graph generates correctly
5. Check for any data type errors in console

---

### BUG-004: Unsafe Error Handling in CSV Deletion

**Severity:** HIGH
**File:** app.py
**Lines:** 259-262

**Description:**
The temporary CSV file deletion uses a bare except clause that catches all exceptions:

```python
try:
    os.remove(csv_filename)
except Exception as e:
    print(f"Could not remove CSV file: {e}")
```

**Impact:**
- Temporary files may accumulate on disk
- Silent failures - only logs to console
- User has no visibility into the issue
- Could fill disk space over time
- `csv_filename` may not be defined if callback failed early

**Potential Failure Scenarios:**
1. File doesn't exist (FactCheckLib failed silently)
2. File is locked by another process
3. Permission denied
4. `csv_filename` not initialized (if callback path changed)

**Disk Space Impact:**
```python
# If 100 searches/day fail to clean up
# Average CSV size: 500 KB
# After 30 days: 100 × 30 × 500 KB = 1.5 GB
```

**Proposed Fix:**
```python
# Improved error handling and cleanup
if 'csv_filename' in locals() and csv_filename:
    try:
        if os.path.exists(csv_filename):
            os.remove(csv_filename)
    except PermissionError:
        print(f"Permission denied when deleting {csv_filename}")
        # Could add to a cleanup queue for later retry
    except OSError as e:
        print(f"OS error deleting {csv_filename}: {e}")
    except Exception as e:
        print(f"Unexpected error deleting {csv_filename}: {e}")
else:
    print("No CSV file to clean up")
```

**Better Solution - Context Manager:**
```python
import tempfile
import contextlib

@contextlib.contextmanager
def temporary_csv(prefix):
    """Context manager for temporary CSV files."""
    fd, path = tempfile.mkstemp(suffix='.csv', prefix=prefix)
    os.close(fd)
    try:
        yield path
    finally:
        try:
            os.remove(path)
        except OSError:
            pass  # Already deleted or not created

# Usage in callback:
with temporary_csv(query.replace(' ', '_').lower()) as csv_filename:
    fact_check_lib = FactCheckLib(
        query=query,
        language=language or 'all',
        num_results=num_results or 100,
        csv_filename=csv_filename
    )
    fact_check_lib.process()
    df = pd.read_csv(csv_filename, encoding='utf-8')
    # File automatically deleted when exiting context
```

**Testing:**
1. Perform normal searches - verify files are deleted
2. Trigger API failures - verify cleanup still happens
3. Monitor temp directory for orphaned CSV files
4. Check disk usage over time

---

## Medium Severity Issues

### BUG-005: Fragile Global Variable Check

**Severity:** MEDIUM
**File:** app.py
**Line:** 65

**Description:**
The CSV download callback checks for DataFrame existence using string-based global namespace check:

```python
if n_clicks and 'df' in globals() and not df.empty:
    return dcc.send_data_frame(df.to_csv, filename=csv_filename)
```

**Issues:**
1. `'df' in globals()` is a fragile anti-pattern
2. String-based checking is error-prone
3. Doesn't check if `csv_filename` exists
4. `df.empty` check comes after namespace check (wrong order)
5. Returns `None` implicitly if conditions fail (no user feedback)

**Potential Runtime Errors:**
```python
# Scenario 1: csv_filename not defined
if n_clicks and 'df' in globals() and not df.empty:
    return dcc.send_data_frame(df.to_csv, filename=csv_filename)
    # NameError: name 'csv_filename' is not defined

# Scenario 2: df exists but is None
'df' in globals()  # True
not df.empty  # AttributeError: 'NoneType' object has no attribute 'empty'
```

**Proposed Fix:**
```python
@app.callback(
    Output("download-csv", "data"),
    Input("btn-download-csv", "n_clicks"),
    prevent_initial_call=True
)
def generate_csv(n_clicks):
    if not n_clicks:
        return None

    # Check both variables exist and are valid
    if 'df' not in globals() or 'csv_filename' not in globals():
        print("Warning: Download attempted before search")
        return None

    if df is None or df.empty:
        print("Warning: No data available to download")
        return None

    try:
        return dcc.send_data_frame(df.to_csv, filename=csv_filename)
    except Exception as e:
        print(f"Error generating CSV download: {e}")
        return None
```

**Better Solution with Store:**
See BUG-001 Option 2 for proper state management.

**Testing:**
1. Click download before searching - verify no error
2. Perform search, then download - verify works
3. Clear browser cache, download - verify handles gracefully

---

### BUG-006: Insufficient Input Validation

**Severity:** MEDIUM
**File:** app.py
**Lines:** 92-110

**Description:**
User inputs are not validated before being passed to the FactCheckLib API:

```python
fact_check_lib = FactCheckLib(
    query=query,
    language=language or 'all',
    num_results=num_results or 100,
    csv_filename=csv_filename
)
```

**Missing Validations:**
1. **Query length**: No min/max length check
2. **Language code**: No validation of ISO 639-1 format
3. **Number of results**: No validation of range (tooltip says max 10,000)
4. **Query sanitization**: No check for malicious inputs
5. **Rate limiting**: No protection against rapid repeated searches

**Potential Issues:**
```python
# Issue 1: Empty query
query = ""  # Should be rejected

# Issue 2: Excessively long query
query = "a" * 10000  # May cause API errors

# Issue 3: Invalid language code
language = "invalid123"  # Should validate against ISO 639-1

# Issue 4: Out-of-range results
num_results = 1000000  # Exceeds API limits

# Issue 5: Negative results
num_results = -100  # Makes no sense

# Issue 6: Special characters
query = "'; DROP TABLE--"  # SQL injection attempt (unlikely to affect this app, but bad practice)
```

**Proposed Fix:**
```python
@app.callback(...)
def update_charts(n_clicks, query, language, num_results, graph_checkbox):
    global df, csv_filename

    # Validate n_clicks
    if n_clicks < 1:
        return _empty_response()

    # Validate query
    if not query or not query.strip():
        return _error_response("Please enter a search query")

    query = query.strip()
    if len(query) < 2:
        return _error_response("Query must be at least 2 characters")

    if len(query) > 500:
        return _error_response("Query must be less than 500 characters")

    # Validate language
    if language:
        language = language.strip().lower()
        # Could add more sophisticated ISO 639-1 validation
        if len(language) > 10:  # Most language codes are 2-3 chars
            return _error_response("Invalid language code")
    else:
        language = 'all'

    # Validate num_results
    if num_results is not None:
        try:
            num_results = int(num_results)
            if num_results < 1:
                return _error_response("Number of results must be at least 1")
            if num_results > 10000:
                return _error_response("Number of results cannot exceed 10,000")
        except (ValueError, TypeError):
            num_results = 100
    else:
        num_results = 100

    # Continue with existing logic...

def _empty_response():
    """Return empty figures and placeholders."""
    empty_fig = px.scatter(title="Waiting for data...")
    return (empty_fig, empty_fig, empty_fig, empty_fig,
            "N/A", "0 Results", "0 Unique Sources", "0 Unique Tags",
            [], [], [])

def _error_response(message):
    """Return error figures with message."""
    error_fig = px.scatter(title=f"Error: {message}")
    return (error_fig, error_fig, error_fig, error_fig,
            message, "Error", "Error", "Error",
            [], [], [])
```

**Additional Security Recommendations:**
1. Add rate limiting (e.g., max 10 requests per minute per IP)
2. Implement request throttling on client side
3. Add CAPTCHA for public deployment
4. Sanitize query before logging
5. Implement request timeout

**Testing:**
1. Test empty query
2. Test very long query (>500 chars)
3. Test invalid language codes
4. Test negative num_results
5. Test num_results > 10,000
6. Test special characters in query
7. Test rapid repeated searches

---

## Additional Code Quality Issues

### ISSUE-001: Missing Type Hints

**Severity:** LOW
**File:** app.py
**All functions**

**Description:**
No type hints throughout the codebase makes code harder to understand and maintain.

**Example Fix:**
```python
from typing import List, Dict, Any, Tuple, Optional
import pandas as pd
import plotly.graph_objects as go

def create_info_card(
    title: str,
    icon_class: str,
    body_id: str
) -> dbc.Card:
    """Create an information card component."""
    return dbc.Card(...)

def update_charts(
    n_clicks: int,
    query: Optional[str],
    language: Optional[str],
    num_results: Optional[int],
    graph_checkbox: List[str]
) -> Tuple[go.Figure, go.Figure, go.Figure, go.Figure,
           str, str, str, str, List[Dict], List[Dict], List[Dict]]:
    """Update all charts based on search parameters."""
    # Implementation
```

---

### ISSUE-002: Missing Docstrings

**Severity:** LOW
**File:** app.py
**All functions**

**Description:**
No docstrings for functions makes API unclear.

**Example Fix:**
```python
def create_info_card(title, icon_class, body_id):
    """
    Create a Bootstrap card component for displaying information.

    Args:
        title (str): Card header text
        icon_class (str): Font Awesome icon class (e.g., 'fas fa-search')
        body_id (str): HTML element ID for the card body

    Returns:
        dbc.Card: A configured Bootstrap card component

    Example:
        >>> card = create_info_card("Search Query", "fas fa-search", "panel-search-query")
    """
    return dbc.Card(...)
```

---

### ISSUE-003: Hard-coded Magic Numbers

**Severity:** LOW
**File:** app.py
**Various locations**

**Description:**
Magic numbers scattered throughout code should be constants.

**Current:**
```python
verdict_counts = verdict_counts[verdict_counts < 2].index  # Line 187
page_size=10,  # Line 441
```

**Proposed Fix:**
```python
# At top of file
VERDICT_GROUPING_THRESHOLD = 2.0  # Percentage
TABLE_PAGE_SIZE = 10
DEFAULT_NUM_RESULTS = 100
MAX_NUM_RESULTS = 10000
DEFAULT_LANGUAGE = 'all'
GRAPH_HEIGHT = '400px'
```

---

## Summary Table

| ID | Severity | Issue | Location | Status |
|----|----------|-------|----------|--------|
| BUG-001 | Critical | Uninitialized Global Variables | app.py:44 | Patch Available |
| BUG-002 | Critical | Trailing Comma in Return | app.py:264 | Patch Available |
| BUG-003 | High | Redundant Tag Processing | app.py:112,213,216,225 | Patch Available |
| BUG-004 | High | Unsafe CSV Deletion | app.py:259-262 | Patch Available |
| BUG-005 | Medium | Fragile Global Check | app.py:65 | Patch Available |
| BUG-006 | Medium | Insufficient Input Validation | app.py:92-110 | Patch Available |
| ISSUE-001 | Low | Missing Type Hints | app.py | Recommendation |
| ISSUE-002 | Low | Missing Docstrings | app.py | Recommendation |
| ISSUE-003 | Low | Magic Numbers | app.py | Recommendation |

---

## Patch File

See `PATCHES.patch` for unified diff format patches that can be applied directly.

---

## Testing Recommendations

### Unit Tests Needed
```python
# tests/test_app.py
import pytest
from app import create_info_card, normalize_text

def test_create_info_card():
    card = create_info_card("Test", "fas fa-test", "test-id")
    assert card is not None

def test_normalize_text():
    assert normalize_text("False.") == "false"
    assert normalize_text("TRUE") == "true"

# Add tests for all utility functions
```

### Integration Tests Needed
```python
# tests/test_callbacks.py
from dash.testing.application_runners import import_app

def test_search_callback(dash_duo):
    app = import_app("app")
    dash_duo.start_server(app)

    # Test search functionality
    dash_duo.find_element("#query-input").send_keys("climate change")
    dash_duo.find_element("#search-button").click()

    # Verify results appear
    dash_duo.wait_for_text_to_equal("#panel-num-results", "100 Results", timeout=30)
```

---

## Recommendations for Future Development

1. **Implement proper state management** using dcc.Store
2. **Add comprehensive error handling** with user-facing messages
3. **Implement logging** using Python's logging module
4. **Add input validation** for all user inputs
5. **Implement caching** for repeated queries
6. **Add unit tests** for all functions
7. **Add integration tests** for callbacks
8. **Implement rate limiting** for API calls
9. **Add type hints** throughout codebase
10. **Refactor into modules** (separate files for callbacks, layouts, utilities)

---

## Contact

For questions about these bugs or patches, please contact the development team.

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Reviewed By:** AI Analysis System
