# Keeper React Notes

A simple note-taking front-end inspired by Google Keep, built with React and Material-UI. The application demonstrates reusable components, React hooks and rendering lists from state.

## Features
- Expandable note creation form with title and content.
- Add notes to a card list and delete individual cards.
- Material-UI icons, floating action button and transition animation.

## Stack and structure
React 16, Material-UI 4 and Create React App (`react-scripts` 3). `src/components/App.jsx` manages notes, `CreateArea.jsx` renders the form, `Note.jsx` represents each note, and `public/styles.css` provides styling.

## Run locally
```bash
npm install
npm start
```
Open http://localhost:3000. The manifest also provides `npm run build` to create a static production build. Older dependencies may require a compatible Node.js version.

## Scope
Notes are held in component state and are lost on reload; there is no backend, authentication or persistent storage. The project is a historical learning exercise and has not been rebuilt as part of this documentation update.
