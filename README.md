# Crime Spatial Analytics Dashboard

A comprehensive crime incident data visualization and analytics dashboard for Nigeria built with React and Apache ECharts.

## Features

✨ **Key Features:**

- 📊 **Real-time Data Visualization** - Interactive charts and heatmaps showing crime incidents across Nigeria
- 📍 **Spatial Analysis** - Geographic heatmaps displaying crime hotspots and patterns
- 📈 **Trend Analysis** - 30-day incident trends to identify patterns over time
- 🎯 **Advanced Filtering** - Filter by state, crime type, severity level, and status
- 📋 **Incident Tracking** - Real-time tracking of latest incidents with status monitoring
- 📊 **Analytics Dashboard**:
  - Crime type distribution analysis
  - Severity level breakdown
  - Incident status tracking
  - Top states by incident count
  - Resource allocation metrics
- 🔢 **Key Performance Indicators (KPIs)**:
  - Total incidents
  - Critical cases
  - Resolved cases
  - Cases under investigation
- 📊 **Incident Table** - Comprehensive sortable and paginated incident list
- 🎨 **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices

## Technology Stack

- **Frontend Framework**: React 18.2
- **Visualization Library**: Apache ECharts 5.4
- **Icons**: React Icons
- **Styling**: CSS3
- **Build Tool**: React Scripts

## Installation

1. Clone the repository:
```bash
git clone https://github.com/aleeyouadda-Shadow/Crime-spatial-Analytics.git
cd Crime-spatial-Analytics
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The dashboard will open at `http://localhost:3000`

## Project Structure

```
src/
├── components/
│   ├── Header.js                 # Header with title and stats
│   ├── KPICards.js              # Key performance indicator cards
│   ├── HeatmapChart.js          # Crime hotspot heatmap
│   ├── IncidentTrend.js         # 30-day trend chart
│   ├── CrimeTypeAnalysis.js     # Crime type distribution
│   ├── SeverityDistribution.js  # Severity level pie chart
│   ├── StatusBreakdown.js       # Status distribution
│   ├── StateAnalysis.js         # Top states bar chart
│   ├── ResourceAllocation.js    # Resource metrics
│   ├── RealtimeIncidents.js     # Latest incidents list
│   ├── IncidentTable.js         # Full incidents table
│   └── FilterPanel.js           # Filter controls
├── data/
│   └── mockData.js              # Mock data and analytics functions
├── App.js                        # Main app component
└── index.js                      # React entry point
```

## Available Scripts

### `npm start`
Runs the app in development mode.

### `npm build`
Builds the app for production.

### `npm test`
Launches the test runner.

## Features Explained

### 1. **KPI Cards**
Displays four key metrics:
- Total Incidents
- Critical Cases (severity = Critical)
- Resolved Cases (status = Resolved)
- Cases Under Investigation (status = Under Investigation)

### 2. **Crime Hotspot Map**
Visualization showing geographic distribution of crime incidents with severity levels indicated by color gradients.

### 3. **Incident Trends**
Line chart showing incident count changes over the last 30 days with smooth animations.

### 4. **Crime Type Analysis**
Bar chart displaying distribution of different crime types (top 8).

### 5. **Severity Distribution**
Pie chart showing breakdown of incidents by severity level (Critical, High, Medium, Low).

### 6. **Status Breakdown**
Donut chart showing incident statuses (Reported, Under Investigation, Resolved, Pending).

### 7. **State Analysis**
Horizontal bar chart showing top 12 states by incident count.

### 8. **Resource Allocation**
Showing:
- Total resources allocated
- Average resources per incident
- Total estimated cost
- Average cost per incident

### 9. **Real-time Incidents**
Scrollable list of latest 10 incidents with status badges and severity indicators.

### 10. **Incident Table**
Full table with:
- Sortable columns
- Pagination (10 items per page)
- All incident details

### 11. **Advanced Filtering**
Filter incidents by:
- State (36 Nigerian states)
- Crime Type (12 types)
- Severity Level (4 levels)
- Status (4 statuses)

## Mock Data

The dashboard comes with 500 mock crime incidents featuring:
- All 36 Nigerian states
- 12 crime types
- Geographic coordinates (latitude/longitude)
- Realistic timestamps (last 90 days)
- Resource allocation data
- Cost estimates

## Customization

### Adding Real Data
Replace the mock data in `src/data/mockData.js` with your actual API endpoints:

```javascript
// Replace generateMockIncidents with API call
const [incidents, setIncidents] = useState([]);

useEffect(() => {
  fetch('YOUR_API_ENDPOINT')
    .then(res => res.json())
    .then(data => setIncidents(data));
}, []);
```

### Styling
The dashboard uses CSS custom properties for theming. Edit colors in:
- `src/index.css` - Global styles
- `src/App.css` - Layout styles
- Individual component `.css` files

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance Optimization

- Memoized filtered incidents using `useMemo`
- Efficient data aggregation functions
- Responsive grid layouts
- Optimized ECharts rendering

## Future Enhancements

- [ ] Export data to CSV/PDF
- [ ] Real-time WebSocket updates
- [ ] User authentication
- [ ] Custom date range selection
- [ ] Advanced geospatial analysis
- [ ] Officer management module
- [ ] Case management system
- [ ] Reports generation
- [ ] Dark mode
- [ ] Multi-language support

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

For questions or feedback, please reach out to [aleeyouadda-Shadow](https://github.com/aleeyouadda-Shadow).

## Acknowledgments

- Apache ECharts for powerful visualization capabilities
- React community for excellent documentation
- All contributors and users of this dashboard
