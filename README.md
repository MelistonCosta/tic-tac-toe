# ❌⭕ Tic-Tac-Toe

A classic two-player Tic-Tac-Toe game built with **React** and modern **JavaScript**, with a focus on clean component structure and predictable state management.

### 🔗 [Live Demo](https://melistoncosta.github.io/tic-tac-toe/)

![Tic-Tac-Toe screenshot](./screenshot.png)

## ✨ Features

- Two-player gameplay with alternating X and O turns
- Automatic win and draw detection
- Highlighted winning line
- Restart button to reset the board
- Responsive layout that works on desktop and mobile

## 🛠️ Tech Stack

| Area      | Tools                     |
| --------- | ------------------------- |
| Framework | React                     |
| Language  | JavaScript (ES6+)         |
| Styling   | CSS                       |
| Tooling   | Vite / Create React App   |
| Hosting   | GitHub Pages              |

## 🧠 What This Project Demonstrates

- **Component-based design:** `Board`, `Square` and `Game` components with clear responsibilities
- **State management with hooks:** `useState` for the board and current player
- **Lifting state up:** the parent owns the game state and passes it to children through props
- **Pure logic functions:** win calculation is separated from the UI, so it is easy to test
- **Immutable updates:** the board array is copied rather than mutated

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/MelistonCosta/tic-tac-toe.git

# Go into the project folder
cd tic-tac-toe

# Install dependencies
npm install

# Start the dev server
npm run dev   # or: npm start
```

Then open the local URL shown in your terminal.

## 📁 Project Structure

```
tic-tac-toe/
├── public/
├── src/
│   ├── components/
│   │   ├── Board.jsx
│   │   └── Square.jsx
│   ├── App.jsx
│   └── index.css
└── package.json
```

## 🔮 Future Improvements

- [ ] Play against the computer (minimax AI)
- [ ] Move history with undo
- [ ] Score tracking across rounds
- [ ] Unit tests with Jest / React Testing Library

## 👤 Author

**Meliston Costa**
[GitHub](https://github.com/MelistonCosta)
