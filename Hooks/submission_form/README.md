# Form in React - Submission Form

A React application built with Vite that demonstrates form handling using React Hooks (useState). This project showcases how to manage form state for various input types including text fields, radio buttons, checkboxes, select dropdowns, and file uploads.

## Features

- **Text Inputs**: First Name, Last Name, Email, and Contact fields
- **Radio Buttons**: Gender selection (Male, Female, Other)
- **Checkboxes**: Subject selection (English, Maths, Physics)
- **File Upload**: Resume upload functionality
- **URL Input**: URL field for user profile or portfolio link
- **Select Dropdown**: Technology choice with optgroups (Beginners and Advance levels)
- **Textarea**: About section for user description
- **Form Control**: Reset and Submit buttons

## Form Fields

| Field | Type | Required | State |
|-------|------|----------|-------|
| First Name | Text | Yes | firstName |
| Last Name | Text | Yes | lastName |
| Email | Email | Yes | email |
| Contact | Tel | Yes | contact |
| Gender | Radio | Yes | gender |
| Subjects | Checkbox | No | subjects |
| Resume | File | Yes | resume |
| URL | URL | Yes | url |
| Technology Choice | Select | No | selectedOption |
| About | Textarea | Yes | about |

## Tech Stack

- **Framework**: React
- **Build Tool**: Vite
- **State Management**: React Hooks (useState)
- **Styling**: CSS

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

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

## Form Submission

When the form is submitted, all form data is logged to the browser console, including:
- User personal information (name, email, contact)
- Gender selection
- Subject selections
- Resume file
- URL
- Technology choice
- About description

## Reset Functionality

The Reset button clears all form fields and returns them to their default values.

## Project Structure

```
src/
├── App.jsx          # Main form component
├── App.css          # Form styling
├── main.jsx         # React entry point
└── index.css        # Global styles
```
