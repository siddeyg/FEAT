# FEAT - Claude AI Assistant Documentation

## Project Overview

**Project Name:** FEAT (Factcheck Explorer Analysis Tool)
**Purpose:** Interactive web application for analyzing and visualizing fact-checking data
**Technology Stack:** Python, Dash, Plotly, Pandas
**Repository:** https://github.com/GONZOsint/FEAT
**Live Demo:** https://feat.onrender.com

## Quick Summary

FEAT is a data visualization tool that helps researchers, journalists, and fact-checkers analyze misinformation by querying the Google Fact Check Explorer API. It provides interactive charts, network graphs, and exportable datasets to understand fact-checking patterns across multiple languages and sources.

## Architecture

### Core Components

1. **Frontend:** Dash framework with Bootstrap components
2. **Visualization:** Plotly for interactive charts (pie, bar, scatter, network)
3. **Data Processing:** Pandas for data manipulation and analysis
4. **API Integration:** FactCheckExplorer library for Google Fact Check API
5. **Server:** Flask (Dash backend) with Gunicorn for production

### File Structure

```
FEAT/
├── app.py                    # Main application (473 lines)
├── requirements.txt          # Python dependencies
├── README.md                # User-facing documentation
├── assets/                  # Static assets (logos, images)
└── docs/                    # Comprehensive documentation
    ├── ARCHITECTURE.md      # Technical architecture guide
    ├── API_REFERENCE.md     # API and function reference
    ├── BUG_REPORT.md        # Known issues and patches
    ├── DEPLOYMENT.md        # Deployment instructions
    ├── PATCHES.patch        # Bug fix patches
    └── INDEX.md             # Documentation index
```

### Key Functions

#### `create_info_card(title, icon_class, body_id)` (app.py:46)
Creates Bootstrap card components for displaying metrics.

#### `toggle_collapse(*values)` (app.py:54)
Controls visibility of chart sections via toggle switches.

#### `generate_csv(n_clicks)` (app.py:63)
Handles CSV export of search results.

#### `update_charts(n_clicks, query, language, num_results, graph_checkbox)` (app.py:69)
**Main callback function** - orchestrates:
- API data fetching via FactCheckLib
- Multi-language verdict normalization (70+ transformations)
- Tag processing and explosion
- Visualization generation (4 charts + network graph)
- DataTable population
- Temporary file cleanup

## Data Flow

```
User Input → Search Button → update_charts() →
FactCheckLib API Call → CSV Export → Pandas DataFrame →
Verdict Normalization → Tag Processing →
Chart Generation → UI Update → CSV Cleanup
```

## Known Issues

### Critical Bugs

1. **Global Variable Initialization** (app.py:44)
   - Variables declared but not initialized
   - **Impact:** Potential NameError on first use
   - **Fix:** Initialize as `df = pd.DataFrame()` and `csv_filename = ""`

2. **Return Statement Trailing Comma** (app.py:264)
   - Returns tuple instead of multiple values
   - **Impact:** May cause runtime errors
   - **Fix:** Remove trailing comma

### High Priority Issues

3. **Redundant Tag Processing** (app.py:112, 213, 216, 225)
   - Tags processed 4 times with different logic
   - **Impact:** Inefficient, confusing data flow
   - **Fix:** Consolidate processing, maintain single format

4. **Unsafe CSV Deletion** (app.py:259-262)
   - Bare except clause, no file existence check
   - **Impact:** Orphaned temp files
   - **Fix:** Implement context manager or proper exception handling

### Medium Priority Issues

5. **Fragile Global Check** (app.py:65)
   - Uses `'df' in globals()` string-based checking
   - **Impact:** Fragile, error-prone
   - **Fix:** Use dcc.Store for proper state management

6. **Insufficient Input Validation** (app.py:92-110)
   - No validation of query length, language codes, or num_results range
   - **Impact:** Potential API errors, security issues
   - **Fix:** Add comprehensive input validation

**Note:** See `docs/BUG_REPORT.md` for detailed analysis and `docs/PATCHES.patch` for fixes.

## Common Modification Patterns

### Adding a New Visualization

1. Create figure in `update_charts()` callback
2. Add Output to callback decorator
3. Add component to layout
4. Return figure from callback

```python
# In callback decorator:
Output("new-chart", "figure"),

# In layout:
dcc.Graph(id="new-chart")

# In callback:
new_fig = px.bar(df, x='column', y='value')
return ..., new_fig
```

### Adding Language Support

Add to verdict normalization chain (app.py:120-185):

```python
.str.replace(r"foreign_word", r"english_equivalent", regex=False)
```

### Modifying Network Graph Layout

Edit `layout` dictionary (app.py:14-26):

```python
layout = {
    'name': 'cose',
    'idealEdgeLength': 350,  # Adjust spacing
    'nodeRepulsion': 800000,  # Adjust repulsion
    # ... other parameters
}
```

## Development Workflow

### Setting Up Development Environment

```bash
git clone https://github.com/GONZOsint/FEAT.git
cd FEAT
python -m venv feat
source feat/bin/activate  # or .\feat\Scripts\activate on Windows
pip install -r requirements.txt
pip install git+https://github.com/GONZOsint/factcheckexplorer.git
python app.py
```

### Testing Changes

1. **Manual Testing:** Run app and test UI interactions
2. **Console Monitoring:** Check browser console for JS errors
3. **Server Logs:** Monitor terminal for Python errors
4. **Data Validation:** Verify chart data accuracy

### Debugging Tips

- Enable debug mode: `app.run_server(debug=True)`
- Add print statements in callbacks
- Use browser DevTools for frontend issues
- Check Dash DevTools (appears in debug mode)

## AI Assistant Guidelines

### When Helping Users

1. **Understanding Requests:**
   - Clarify whether user wants to modify functionality or add features
   - Ask about deployment target (local dev vs. production)
   - Verify Python version compatibility

2. **Code Modifications:**
   - Always read `app.py` before suggesting changes
   - Consider impact on existing callbacks
   - Maintain consistent code style
   - Test suggestions mentally for Dash callback rules

3. **Bug Fixes:**
   - Reference `docs/BUG_REPORT.md` for known issues
   - Apply patches from `docs/PATCHES.patch` when relevant
   - Explain why bug occurs, not just how to fix

4. **New Features:**
   - Follow Dash reactive programming patterns
   - Use appropriate Plotly chart types
   - Consider performance impact (especially for network graphs)
   - Maintain UI consistency (use existing components)

### Common User Questions

**Q: How do I add authentication?**
A: Dash doesn't include auth out-of-box. Recommend dash-auth package or implement Flask-Login on app.server object.

**Q: Can I connect to a different API?**
A: Yes, replace FactCheckLib with custom API client. Maintain DataFrame schema for compatibility with visualizations.

**Q: How do I deploy to [platform]?**
A: Refer to `docs/DEPLOYMENT.md` for platform-specific guides (Render, Heroku, AWS, GCP, Docker).

**Q: Why is the network graph slow?**
A: Graph generation is O(sources × tags). Recommend:
- Keep it optional (checkbox)
- Limit dataset size
- Use pagination
- Consider alternative viz for large datasets

**Q: How do I customize colors?**
A: Modify stylesheet (app.py:28-42) for network graph, or use Plotly's color parameters for charts.

### Code Quality Recommendations

When suggesting improvements:

1. **Add type hints:**
   ```python
   def create_info_card(title: str, icon_class: str, body_id: str) -> dbc.Card:
   ```

2. **Add docstrings:**
   ```python
   def update_charts(...):
       """
       Main callback for updating all visualizations.

       Args:
           n_clicks: Number of search button clicks
           query: Search query string
           ...

       Returns:
           Tuple of 11 elements: figures, displays, table data
       """
   ```

3. **Extract constants:**
   ```python
   DEFAULT_NUM_RESULTS = 100
   MAX_NUM_RESULTS = 10000
   VERDICT_THRESHOLD = 2.0
   ```

4. **Improve error handling:**
   ```python
   try:
       # API call
   except requests.RequestException as e:
       logger.error(f"API error: {e}")
       return error_response()
   ```

5. **Use proper state management:**
   Replace global variables with dcc.Store components.

## Technical Limitations

### Current Limitations

1. **No persistent storage:** Data fetched per session, not cached
2. **No user authentication:** Open to all visitors
3. **No rate limiting:** Could be abused
4. **Single-user design:** Not optimized for concurrent users
5. **Memory-bound:** Large datasets load entirely in RAM
6. **No pagination:** API calls fetch all results at once
7. **Temporary CSV files:** Written to disk temporarily

### Scaling Considerations

For high-traffic scenarios:

1. Implement Redis caching
2. Add PostgreSQL for data persistence
3. Use Celery for background tasks
4. Deploy with multiple workers
5. Add load balancer
6. Implement rate limiting
7. Use CDN for static assets

## Security Considerations

### Current Security Posture

- ✅ Uses `ast.literal_eval()` (safe eval)
- ✅ No direct SQL queries (no SQL injection risk)
- ❌ No input validation
- ❌ No rate limiting
- ❌ No authentication
- ❌ No CSRF protection
- ❌ No request sanitization

### Recommendations

1. Validate all inputs
2. Implement rate limiting (10 requests/minute suggested)
3. Add authentication for sensitive deployments
4. Use environment variables for secrets
5. Enable HTTPS only
6. Add security headers (CSP, HSTS, etc.)
7. Regular dependency updates

## Performance Optimization

### Current Performance

- **Initial Load:** ~2-5 seconds
- **Search Query:** 5-30 seconds (depends on API)
- **Network Graph:** +5-15 seconds for large datasets
- **CSV Export:** <1 second

### Optimization Opportunities

1. **Caching:** Cache API responses (5-15 min TTL)
2. **Lazy Loading:** Load charts on-demand
3. **Pagination:** Limit initial results, add "Load More"
4. **Worker Pooling:** Use multiple Gunicorn workers
5. **Asset Optimization:** Minify CSS/JS
6. **Database:** Store popular queries

## Integration Points

### External APIs

**Google Fact Check Explorer API**
- Accessed via FactCheckExplorer library
- Rate limits: Unknown (public API)
- Authentication: Not required for basic access
- Documentation: Part of Google Custom Search API

### Extensibility

Easy to integrate:
- Other fact-checking APIs
- Database storage
- User management systems
- Analytics tracking
- Export formats (Excel, JSON)

Moderate effort:
- Real-time updates (WebSockets)
- Multi-language UI
- Advanced filtering
- Saved searches
- Report generation

## Troubleshooting Guide

### Issue: "Module not found"
**Solution:** Install FactCheckExplorer: `pip install git+https://github.com/GONZOsint/factcheckexplorer.git`

### Issue: "Port already in use"
**Solution:** Change port: `app.run_server(port=8051)` or kill process: `lsof -i :8050`

### Issue: "No data showing"
**Solution:** Check API connectivity, verify query validity, check browser console for errors

### Issue: Network graph not appearing
**Solution:** Ensure "Generate Graph" checkbox is enabled, check for JavaScript errors

### Issue: CSV download not working
**Solution:** Perform search first, verify global variables initialized (see BUG-001)

## Resources

### Documentation
- **Architecture:** `docs/ARCHITECTURE.md`
- **API Reference:** `docs/API_REFERENCE.md`
- **Bug Report:** `docs/BUG_REPORT.md`
- **Deployment:** `docs/DEPLOYMENT.md`

### External Resources
- **Dash Documentation:** https://dash.plotly.com/
- **Plotly Python:** https://plotly.com/python/
- **Pandas Documentation:** https://pandas.pydata.org/docs/
- **Bootstrap Components:** https://dash-bootstrap-components.opensource.faculty.ai/

### Community
- **GitHub Issues:** https://github.com/GONZOsint/FEAT/issues
- **FactCheckExplorer:** https://github.com/GONZOsint/factcheckexplorer

## Best Practices for AI Assistance

### Do:
✅ Read relevant documentation before answering
✅ Test code suggestions for syntax errors
✅ Consider backward compatibility
✅ Explain trade-offs of different approaches
✅ Reference specific line numbers
✅ Provide complete, working code examples
✅ Mention relevant bugs from BUG_REPORT.md
✅ Consider performance implications

### Don't:
❌ Suggest changes without understanding context
❌ Ignore existing code patterns
❌ Recommend breaking changes without warning
❌ Forget about callback dependencies
❌ Suggest features without implementation details
❌ Ignore security implications
❌ Provide untested code snippets

## Quick Reference

### Important File Locations
- Main application: `app.py`
- Dependencies: `requirements.txt`
- Static assets: `assets/`
- Documentation: `docs/`

### Key Line Numbers in app.py
- Global variables: 44
- Layout config: 14-42
- Callbacks: 54, 63, 69
- Main callback: 69-264
- Layout definition: 267-468
- Server start: 471-472

### Common Tasks
- **Add visualization:** Modify callback 69-264
- **Change styling:** Modify layout 267-468 or stylesheet 28-42
- **Add language:** Modify normalization 120-185
- **Fix bugs:** Apply PATCHES.patch
- **Deploy:** Follow DEPLOYMENT.md

## Version Information

**Current Version:** 1.0 (inferred)
**Python Version:** 3.6+ (3.8+ recommended)
**Dash Version:** 2.16.1
**Last Analysis:** 2025-11-17

## Notes for Future Development

1. Consider refactoring into multiple files (callbacks.py, layouts.py, utils.py)
2. Add unit tests and integration tests
3. Implement proper logging framework
4. Create configuration file (config.py or .env)
5. Add database support for caching
6. Implement user authentication
7. Add admin panel for monitoring
8. Create API endpoint for programmatic access
9. Add export to multiple formats (Excel, JSON, PDF)
10. Implement scheduled/automated queries

---

This documentation is specifically designed for AI assistants helping users work with FEAT. For user-facing documentation, see README.md and docs/.
