# SolvePao

SolvePao is a community-driven platform dedicated to crowdsourcing research and innovation solutions. Built with a focus on simplicity, performance, and semantic HTML, SolvePao allows researchers, innovators, and problem solvers to collaborate efficiently.

## Features

- **Lightweight UI**: Built using [Oat UI](https://github.com/knadh/oat), ensuring zero dependencies and blazing fast load times.
- **Community Ranking**: Upvote/downvote mechanism similar to HackerNews/Reddit to bubble up the best solutions.
- **Privacy First**: No tracking, no ads. Just pure innovation.
- **Semantic HTML**: Accessible and SEO-friendly out of the box.

## Getting Started

To run the project locally, you simply need a static file server.

### Prerequisites

- A modern web browser.
- Python (optional, for running a simple local server).

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/solvepao.git
   cd solvepao
   ```

2. Serve the files:
   ```bash
   # Using Python 3
   python3 -m http.server 8000
   ```

3. Open your browser and navigate to `http://localhost:8000`.

## Project Structure

- `index.html`: The main landing page displaying the feed.
- `login.html`: User authentication page.
- `css/`: Contains `oat.css` (library) and `style.css` (custom).
- `js/`: Contains `oat.js` (library).
- `docs/`: Detailed documentation.

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on how to submit pull requests, report issues, and request features.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
