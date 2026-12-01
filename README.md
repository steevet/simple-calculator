# Simple JavaScript Calculator

![React](https://img.shields.io/badge/React-18.2-61DAFB?logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?logo=css3&logoColor=white)
![npm](https://img.shields.io/badge/npm-Package%20Manager-CB3837?logo=npm&logoColor=white)

## Overview

A browser-based calculator built with React and JavaScript that performs basic arithmetic operations through an interactive keypad. The application uses React hooks to manage calculation state and CSS Grid to organize its custom dark-themed interface.

This project explores frontend development fundamentals, including functional components, state management, event handling, dynamic UI updates, and CSS layout design.

## Features

- Addition, subtraction, multiplication, and division.
- Multi-digit and decimal number input.
- Arithmetic expression evaluation using JavaScript operator precedence.
- Live expression display as keypad buttons are pressed.
- Delete the last character using **Del**.
- Reset the expression using **AC** (All Clear).
- Calculate and display the result using **=**.
- Custom dark-themed interface with highlighted operation buttons.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| React 18.2 | Functional UI component and state management |
| JavaScript (ES6+) | Calculator logic and event handlers |
| HTML / JSX | Application structure |
| CSS3 | Grid layout and visual styling |
| Create React App / react-scripts 5.0.1 | Development server and production build tooling |
| npm | Dependency management |
| React Testing Library | Existing test scaffold |

## Application Architecture

The calculator is a client-side application. Its main `App` component manages the interface and calculation logic without a backend or database.

```mermaid
flowchart TD
    A[User presses a keypad button] --> B{Button action}
    B -->|Number or operator| C[Append character]
    B -->|Del| D[Remove last character]
    B -->|AC| E[Reset expression]
    B -->|Equals| F[Evaluate expression]
    C --> G[Update React state]
    D --> G
    E --> G
    F --> G
    G --> H[Re-render calculator display]
```

### Core Functions

| Function | Responsibility |
| --- | --- |
| `handleClick(e)` | Appends the selected button's `name` to the expression. |
| `clear()` | Resets the expression to an empty string. |
| `del()` | Removes the last character from the expression. |
| `calc()` | Evaluates the expression and stores the result as a string. |

The `result` state, initialized with `useState("")`, drives the calculator display. Each keypad action updates that state, causing React to re-render the interface.

## Project Structure

```text
simple-javascript-calculator/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── ...
├── src/
│   ├── App.js              # Calculator UI and logic
│   ├── App.css             # Calculator styling and grid layout
│   ├── App.test.js         # Existing starter test
│   ├── index.js            # React entry point
│   ├── index.css           # Global styles
│   ├── reportWebVitals.js  # Performance reporting utility
│   └── setupTests.js       # Test configuration
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm installed.
- Git (if cloning the repository).

The project uses the original Create React App toolchain; dependency compatibility may vary with newer Node.js releases.

### Installation

```bash
git clone https://github.com/steevet/simple-javascript-calculator.git
cd simple-javascript-calculator
npm ci
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
```

The build command generates production assets in the `build/` directory.

## Usage

Enter numbers and operators using the on-screen keypad, then press `=` to evaluate the expression. Use `Del` to correct the last character or `AC` to start a new calculation.

| Example input | Expected result |
| --- | --- |
| `12 + 8` | `20` |
| `15 - 6` | `9` |
| `7 × 4` | `28` |
| `20 ÷ 5` | `4` |
| `2.5 + 1.5` | `4` |
| `2 + 3 × 4` | `14` |

These are illustrative examples of valid expressions, not recorded test results.

## Screenshots

<!-- Add a screenshot of the running calculator here. Suggested path: docs/screenshots/calculator.png -->
<!-- ![Calculator interface](docs/screenshots/calculator.png) -->

## Testing

```bash
npm test
```

The repository contains the default Create React App test scaffold. The existing test checks for a starter-template link that is no longer present in the calculator UI, so it needs to be replaced with calculator-specific assertions.

Recommended test cases include basic arithmetic, decimals, operator precedence, clear and delete actions, invalid expressions, and division by zero.

## Known Limitations and Future Improvements

- Replace `eval()` with a dedicated arithmetic parser or explicit operation logic to avoid arbitrary code evaluation.
- Handle empty or malformed expressions and division by zero gracefully.
- Mark the keypad-controlled display as read-only or implement validated keyboard input.
- Improve responsiveness for smaller screens; the current layout uses a fixed-width container.
- Restore visible keyboard focus indicators and improve accessibility labels.
- Add calculation history and keyboard support.
- Replace the starter test with meaningful unit and interaction tests.
- Modernize the build tooling and dependencies.
- Add a screenshot and deploy a live demo.

## Author

Developed by [Steeve Toussaint](https://github.com/steevet) as a hands-on project exploring React and frontend application development.
