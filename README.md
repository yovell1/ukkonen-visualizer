# Ukkonen Visualizer

An interactive educational web application for learning and visualizing Ukkonen's suffix tree construction algorithm step by step.

## Live Demo

[Launch Ukkonen Visualizer](https://yovell1.github.io/ukkonen-visualizer/)

No installation required. Open the application directly in your browser.

## Preview

![Ukkonen Visualizer Screenshot](assets/screenshot.png)

## Overview

Ukkonen's algorithm constructs a suffix tree in linear time under standard constant-time edge lookup assumptions.

This project makes the algorithm easier to understand by combining interactive tree visualization, dynamic flowcharts, and detailed explanations of each construction step.

The application currently provides a Hebrew-language learning interface.

## Features

- Interactive suffix tree construction.
- Custom input strings and predefined examples.
- Step-by-step forward and backward navigation.
- Automatic playback with adjustable speed.
- Interactive timeline for navigating between steps.
- Real-time visualization of the active point (X, e, i).
- Visualization of Rule 1, Rule 2, and Rule 3.
- Edge splitting and suffix link visualization.
- Active point correction and suffix transitions.
- Dynamic algorithm flowcharts.
- Detailed explanations with visual illustrations.
- Real-time tracking of remaining suffixes, leaf count, and the global end index.
- Tree zoom controls.
- Dark-themed user interface.

## Technologies

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- SVG

The application is client-side and requires no backend, database, or external JavaScript framework.

## Getting Started

Clone or download the repository and open `index.html` in your browser.

Alternatively, run a local HTTP server using Python:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Example Inputs

- `a$`
- `aaaaa$`
- `aabaa$`
- `abababa$`
- `banana$`
- `abcabxabcd$`

The terminal symbol `$` is automatically appended if it is missing.

## Algorithm Concepts

The visualizer demonstrates the following concepts:

- Implicit and explicit suffix trees
- Active point
- Extension rules
- Global leaf end
- Remaining suffixes
- Edge splitting
- Suffix links
- Skip/Count technique
- Active point correction

## Project Structure

```text
Ukkonen-Visualizer/
├── index.html
└── README.md
```

## Version

v1.0.0 — Initial release.

## Future Improvements

- English-language interface.
- Improved mobile responsiveness.
- Additional educational examples.
- Extended algorithm testing.
- Additional string algorithms and visualizations.