# Tic-Tac-Toe Game - React Learning Day 1

A simple tic-tac-toe game built with React to learn fundamental React concepts.

## Project Overview

This project is a learning exercise for **Day 1 of React fundamentals**. It demonstrates core React concepts including:

- **Components**: Building reusable `Square` and `Board` components
- **State Management**: Using `useState` hook to manage game state
- **Props**: Passing data and callbacks between parent and child components
- **Event Handling**: Handling click events and user interactions
- **Conditional Rendering**: Displaying winner and next player status
- **Arrays & Loops**: Rendering lists and calculating game logic

## Features

- ✅ 3x3 interactive game board
- ✅ Two-player gameplay (X and O)
- ✅ Winner detection
- ✅ Move history tracking
- ✅ Jump to previous moves
- ✅ Game status display

## Tech Stack

- **React 18** - UI library
- **Vite** - Build tool
- **CSS** - Styling

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm

### Installation

1. Navigate to the project directory:
   ```bash
   cd tic-tac-toe
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and go to `http://localhost:5173`

## How to Play

1. Click on any empty square to make a move
2. Players alternate between X and O
3. First player to get three in a row (horizontally, vertically, or diagonally) wins
4. Use the move history buttons on the right to jump to previous game states

## Project Structure

```
src/
├── App.jsx       # Main Game component with move history
├── index.css     # Styling for the game board
└── main.jsx      # Entry point
```

## Learning Objectives

By completing this project, you'll learn:

- How to create and manage React components
- Using hooks (`useState`) for state management
- Passing props and callbacks between components
- Event handling in React
- Rendering lists with `.map()`
- Conditional logic in JSX
- Building interactive user interfaces

## Next Steps

Try these enhancements to practice more:

- Add a reset button to start a new game
- Display the move number in the history
- Highlight the winning squares
- Add animations for moves
- Store game history in localStorage

---

Happy Learning! 🚀
