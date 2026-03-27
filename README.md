# React Router Navigation Demo

A comprehensive React application demonstrating class components, function components, and React Router navigation patterns.

## Features

### ✨ Components Included

1. **Function Components** (Modern Approach)
   - **Home.jsx**: Demonstrates React Hooks (`useState`) with a counter and user input
   - **Contact.jsx**: Shows multiple hooks (`useState`, `useEffect`) with form handling and localStorage persistence

2. **Class Components** (Traditional Approach)
   - **About.jsx**: Uses class-based state management with `this.state` and lifecycle methods, features expandable content and dynamic list management

3. **React Router Navigation**
   - Client-side routing with React Router v6+
   - Navigation links in the header
   - Smooth page transitions
   - Multiple routes configured

## Project Structure

```
FSD lab 2/
├── src/
│   ├── components/
│   │   ├── Home.jsx          (Function Component)
│   │   ├── About.jsx         (Class Component)
│   │   └── Contact.jsx       (Function Component)
│   ├── App.jsx               (Main App with Router)
│   ├── App.css               (Styling)
│   ├── index.css             (Global styles)
│   └── main.jsx              (React entry point)
├── index.html                (HTML template)
├── vite.config.js            (Vite configuration)
├── package.json              (Dependencies & scripts)
└── README.md                 (This file)
```

## Technologies Used

- **React 19**: UI library
- **React Router 7**: Client-side routing
- **Vite 8**: Modern build tool
- **CSS3**: Styling with animations and responsive design

## Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```
   The application will open at `http://localhost:3000`

3. **Build for production:**
   ```bash
   npm run build
   ```

4. **Preview production build:**
   ```bash
   npm run preview
   ```

## Key Concepts Demonstrated

### Function Components with Hooks

**Home.jsx**:
- `useState()` for state management
- Event handling with functions
- Modern React patterns
- Form inputs and dynamic rendering

**Contact.jsx**:
- Multiple hooks (`useState`, `useEffect`)
- Form submission and validation
- LocalStorage integration for persistence
- Side effects management

### Class Components

**About.jsx**:
- Class component with `constructor` and `this.state`
- Event handling with arrow functions
- Dynamic list manipulation
- Conditional rendering

### React Router v6+ Features

- `<BrowserRouter>`: Router setup
- `<Routes>` and `<Route>`: Route definitions
- `<Link>`: Navigation without page reloads
- Nested routing structure

## Component Features

### Home Page (Function Component)
- Counter with increment and reset buttons
- User input field with dynamic greeting
- Hooks demonstration

### About Page (Class Component)
- Expandable/collapsible section
- Tech stack list with add/remove functionality
- Traditional class component patterns

### Contact Page (Function Component)
- Contact form with validation
- Submitted messages display
- LocalStorage persistence
- Success notification

## Styling

- Modern gradient design with purple/blue theme
- Responsive layout for mobile and desktop
- Smooth animations and transitions
- Accessible form elements

## Usage Examples

### Navigation
Click the links in the header to navigate between pages:
- **Home**: Counter and user input demo
- **About**: Class component with list management
- **Contact**: Form submission with storage

### Local Storage
The Contact page uses browser localStorage to persist messages between page refreshes. Clear browser storage to reset the messages.

## Browser Support

Works in all modern browsers that support:
- ES2020+ JavaScript features
- CSS Grid and Flexbox
- localStorage API

## Development Tips

1. **Hot Module Replacement**: Changes are reflected instantly during development
2. **Chrome DevTools**: Use React DevTools extension for component debugging
3. **Console Warnings**: React will warn about missing dependencies in hooks
4. **Error Boundaries**: Consider adding error boundaries for production apps

## Next Steps

Enhance this project by:
- Adding form validation libraries (Formik, React Hook Form)
- Implementing API calls (fetch, Axios)
- Adding state management (Redux, Zustand)
- Creating more complex nested routes
- Adding authentication/authorization
- Adding unit tests (Jest, Vitest)

## License

ISC

## Author

Created for FSD Lab 2 - Demonstrating React fundamentals
