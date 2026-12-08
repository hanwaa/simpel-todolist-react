# Simple To-do List (React)

A minimal to-do list built with React. One of my first React projects (2022), made to practise state, controlled inputs and splitting a UI into components.

## Features

- Add a task with a text input (empty tasks are rejected)
- Delete a task
- Tasks live in component state, so they reset when the page is reloaded

## Tech stack

- React 18 (hooks: `useState`)
- Create React App (`react-scripts`)
- Plain CSS

## Getting started

```bash
git clone https://github.com/hanwaa/simpel-todolist-react.git
cd simpel-todolist-react
npm install
npm start
```

The app opens at [http://localhost:3000](http://localhost:3000).

| Command | What it does |
| --- | --- |
| `npm start` | Start the dev server |
| `npm run build` | Production build into `build/` |
| `npm test` | Run tests in watch mode |

## Project structure

```
src/
├ App.js                       app shell
└ Components/
  ├ Todo.js                    holds the list state and the add / delete handlers
  ├ Todocreate/Todocreate.js   input form
  └ Todolist/Todolist.js       renders the list with delete buttons
```
