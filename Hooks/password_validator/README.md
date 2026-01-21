# Password Strength Validator

A React application built with Vite that validates password strength in real-time. This project demonstrates form validation using React Hooks and the `validator` library to ensure passwords meet security requirements.

## Features

- **Real-time Password Validation**: Validates password strength as the user types
- **Strong Password Requirements**:
  - Minimum 8 characters
  - At least 1 lowercase letter
  - At least 1 uppercase letter
  - At least 1 number
  - At least 1 symbol
- **Instant Feedback**: Displays whether the entered password is strong or not
- **User-friendly Interface**: Simple and clean UI for password validation

## Tech Stack

- **Framework**: React
- **Build Tool**: Vite
- **State Management**: React Hooks (useState)
- **Validation Library**: [validator.js](https://github.com/validatorjs/validator.js)
- **Styling**: Inline CSS

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

This will install:
- React and React-DOM
- Vite
- validator library for password validation

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to the local development URL (typically http://localhost:5173)

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint to check code quality

## How It Works

1. User enters a password in the input field
2. The `validate()` function is triggered on every keystroke
3. The validator library checks if the password meets all strength requirements
4. Real-time feedback is displayed:
   - **Is Strong Password** - Green text (password meets all criteria)
   - **Is Not Strong Password** - Red text (password does not meet requirements)

## Password Requirements

For a password to be considered "Strong", it must contain:
- Minimum 8 characters
- At least 1 lowercase letter (a-z)
- At least 1 uppercase letter (A-Z)
- At least 1 number (0-9)
- At least 1 symbol (!@#$%^&*, etc.)

## Project Structure

```
src/
├── App.jsx          # Main password validator component
├── App.css          # Component styling
├── main.jsx         # React entry point
└── index.css        # Global styles
```

## Example

Valid Strong Password: `MyPass123!`
- Contains uppercase: M, P
- Contains lowercase: y, a, s, s
- Contains number: 1, 2, 3
- Contains symbol: !
- Length: 10 characters ✓
