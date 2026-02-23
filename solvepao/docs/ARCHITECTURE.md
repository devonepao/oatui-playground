# Architecture Overview

SolvePao is designed to be as simple and robust as possible. It avoids the complexity of modern Single Page Applications (SPAs) in favor of a Multi-Page Application (MPA) approach, leveraging the browser's native capabilities.

## Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript.
- **UI Library**: Oat UI (Semantic, Zero-dependency).
- **Backend**: (Planned) Go or Rust for high performance and low resource usage.

## Directory Structure

```
solvepao/
├── css/
│   ├── oat.css       # Core UI library (compiled)
│   └── style.css     # Custom application styles
├── js/
│   └── oat.js        # Core UI interactive components (compiled)
├── docs/             # Documentation
├── index.html        # Landing page
└── login.html        # Authentication page
```

## Design Philosophy

1. **Semantic HTML**: Content should be structured meaningfully. This improves accessibility and SEO.
2. **Progressive Enhancement**: The site should work decently without JavaScript. JS is used only for enhancements (voting, comments expansion).
3. **Speed**: Minimal payload size. No heavy bundles.

## Future Plans

- **API Integration**: Connect the frontend to a real API.
- **Theme Support**: Add a dark mode toggle (supported by Oat UI).
- **PWA**: Add a service worker for offline capabilities.
