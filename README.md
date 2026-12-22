# Modular To-Do App

A clean, responsive, theme-rich to-do list web app built with modular vanilla JavaScript. Tasks are saved in the browser with localStorage, so your list is still there when you come back.

![Demo](Assets/Todo-app-Demo.gif)

## Features

- Add, edit, complete, pin and delete tasks
- Clear-all with confirmation and toast notifications
- Tasks persist in localStorage
- Light/dark theme plus selectable accent colours (saved between visits)
- Motivational quote banner and empty-state illustration
- Offline banner when the connection drops
- PWA-ready manifest and GitHub Pages deployment workflow

## Tech Stack

- HTML5, CSS3, vanilla JavaScript (ES modules)
- Lucide icons (CDN), Google Fonts (Inter)
- GitHub Actions → GitHub Pages

## Run Locally

Serve the folder (ES modules need http):

```bash
npx serve .
```

## Project Structure

```
List-to-do/
├── index.html       # App layout and meta/PWA tags
├── styles.css       # Styles and themes
├── main.js          # App logic (tasks, themes, toasts)
├── manifest.json    # PWA manifest
├── Assets/          # Demo GIF and empty-state art
└── .github/workflows/deploy.yml  # GitHub Pages deploy
```

## Author

**Arul Babu** — [GitHub](https://github.com/rmarulbabu) · [LinkedIn](https://linkedin.com/in/rmarulbabu)
