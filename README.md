# Number Guessing Game — Beginner JavaScript Browser Game with HTML and Bootstrap 5

A simple **number guessing game** built with **HTML, Bootstrap 5, and vanilla JavaScript** that runs entirely in the browser. This was my first JavaScript project, created to practise DOM interaction and basic game logic without any framework or build step.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)

## What is the Number Guessing Game?

The Number Guessing Game is a small browser game by Thushan Rathnayaka, a Sri Lankan software student in Japan. The player guesses a hidden number and the page responds to each guess, using only `index.html` for the interface and `app.js` for the game logic. No backend, no database, no build tool.

## Features

- Playable number guessing game in a single web page
- The hidden number is randomly chosen from **1 to 5**, and you start with **4 chances**
- Wrong guesses show "Try Again" and your remaining chances (there are no higher/lower hints)
- Win and game-over messages with GIFs, revealing the correct number
- Responsive layout styled with Bootstrap 5
- Vanilla JavaScript game logic in `app.js`
- Custom fonts bundled under `public/fonts/`
- No installation or build step required

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML (`index.html`) |
| Styling | Bootstrap 5 |
| Logic | Vanilla JavaScript (`app.js`) |
| Assets | Local fonts in `public/fonts/` |
| Backend / build | None |

## How It Works

```mermaid
flowchart TD
    A[Player opens index.html] --> B[Bootstrap 5 renders the game UI]
    B --> C[Player enters a guess]
    C --> D[app.js checks the guess]
    D --> E{Guess correct}
    E -->|No| F[Page shows feedback]
    F --> C
    E -->|Yes| G[Page shows the win message]
```

## Project Structure

```text
-Number-Guessing-Game/
├── index.html
├── app.js
├── public/fonts/
├── .vscode/
└── README.md
```

## How to Run

No dependencies. Open `index.html` in a browser, or serve locally: `python -m http.server 8000` then open `http://localhost:8000`.

## FAQ

### What technologies does this number guessing game use?
HTML, Bootstrap 5, and vanilla JavaScript in `app.js`. No framework, backend, or build tool.

### What is the number range and how many chances do I get?
The hidden number is between 1 and 5, and you start with 4 chances. Wrong guesses show how many chances remain; there are no higher/lower hints.

### Do I need to install anything to play it?
No. Open `index.html` in a browser or use any static file server.

### Is this a good first JavaScript project to learn from?
Yes — the whole game is in two files (`index.html` and `app.js`), so DOM interaction is easy to follow.

## Project Summary

| Field | Detail |
|---|---|
| Project | Number Guessing Game |
| Author | Thushan Rathnayaka — Sri Lankan software student in Japan |
| Type | Beginner browser game / first JavaScript project |
| Tech | HTML, Bootstrap 5, vanilla JavaScript |
| Purpose | Practise DOM interaction and basic game logic |
| Status | Complete small project; runs as a static page |

## Author

**Thushan Rathnayaka** — Sri Lankan software student in Japan.
- GitHub: https://github.com/tt25304025-dev
- Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
