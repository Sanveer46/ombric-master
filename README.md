# OMBRIC React Website

## Overview

OMBRIC stands for Odisha Marine Biotechnology Research & Innovation Corridor. This project is a React + Vite website for showcasing research themes, institutes, projects, and public information.

## Current structure

```text
ombric-master/
├── index.html
├── package.json
├── vite.config.js
├── public/
├── src/
│   ├── App.jsx
│   ├── data.js
│   ├── main.jsx
│   ├── components/
│   ├── pages/
│   └── styles/
├── images/
│   └── flowchart/
├── server.js
└── .github/workflows/deploy.yml
```

## Run locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
3. Open the local URL shown by Vite.

## Build

```bash
npm run build
```

## Deployment

The project is configured for GitHub Pages through the workflow in [.github/workflows/deploy.yml](.github/workflows/deploy.yml). The site is built from the Vite app and published automatically when changes are pushed to the main branch.

## Notes

- The notification form uses a mailto flow instead of a backend email API.
- The backend server is intentionally minimal and only serves a simple health-check response.

### `src/data.js`
- **Contains all the website content** (projects, institutes, descriptions, images)
- Organized as JavaScript objects that pages import and display
- If you want to **change text or add new projects**, edit this file

### `src/components/`
- **Reusable UI pieces** used on multiple pages
- **Header.jsx**: Navigation bar at the top with links to all pages
- **Footer.jsx**: Footer section at the bottom with contact info
- **Layout.jsx**: Wrapper that combines Header, page content, and Footer

### `src/pages/`
- **Full page components** (each file = one page on the website)
- **HomePage.jsx**: Main landing page with hero section, mission, and projects
- **InstitutePage.jsx**: Shows 6 institute cards in a grid
- **ProjectPage.jsx**: Shows 6 project cards with details
- **DetailPage.jsx**: Individual project details (used for IIT, ILS, IISER, etc.)
- **SimplePage.jsx**: Template for simple pages (Publication, Gallery, Fieldtrip)

### `style.css`
- **Global CSS styling** - applies to the entire website
- Defines colors, fonts, spacing, responsive design, etc.
- If you want to **change colors or layout**, edit this file

---

## How the Website Works

### User Visits Home Page
1. Browser requests `http://localhost:5173/`
2. React Router detects the path `/` and shows `<HomePage />`
3. HomePage displays:
   - Hero section (title, description, buttons)
   - Mission & Vision section
   - 6 project cards from `data.js`

### User Clicks on "Institute" Link
1. User clicks the "Institute" link in the header
2. React Router changes URL to `/institues/institute`
3. Detects this path and shows `<InstitutePage />`
4. InstitutePage displays 6 institute cards (IIT, ILS, IISER, NIT, FMU, Berhampur)

### User Clicks on IIT Berhampur Card
1. User clicks the IIT card
2. React Router changes URL to `/institues/viewdetails/iit`
3. Detects this path and shows `<DetailPage />`
4. DetailPage receives data about IIT from `data.js`
5. Displays: title, institution, coordinators, objectives, deliverables, flowchart

### User Clicks "Explore Projects"
1. User clicks button on home page
2. React Router changes URL to `/project/project`
3. Shows `<ProjectPage />`
4. Displays all 6 projects in a grid

---

## Common Tasks

### Task: Change the Website Title
**File**: `index.html`
```html
<title>OMBRIC</title>  ← Change this
```

### Task: Change the Main Heading Color
**File**: `style.css`
```css
h1 {
  color: blue;  ← Change this to any color
}
```

### Task: Add a New Project
**File**: `src/data.js`
```javascript
export const projectCards = [
  // ... existing projects ...
  {
    tag: 'PROJECT 07',
    title: 'Your New Project Title',
    institution: 'Your Institution',
    coordinator: 'Coordinator Name',
    objectives: ['Objective 1', 'Objective 2'],
  },
];
```

### Task: Change the Logo Text
**File**: `src/components/Header.jsx`
```jsx
<Link to="/" className="logo">
  OMBRIC  {/* Change this text */}
</Link>
```

### Task: Add a New Page
1. Create a new file in `src/pages/NewPage.jsx`:
```jsx
import React from 'react';

export default function NewPage() {
  return (
    <main>
      <h1>My New Page</h1>
      <p>Content here</p>
    </main>
  );
}
```

2. Add route in `src/App.jsx`:
```jsx
<Route path="/newpage" element={<NewPage />} />
```

3. Add link in `src/data.js` (navLinks) or `Header.jsx`

### Task: Change Button Colors
**File**: `style.css`
```css
.btn-primary {
  background: blue;  ← Change this
  color: white;
}

.btn-outline {
  border: 2px solid blue;  ← Change this
  color: blue;
}
```

---

## Troubleshooting

### Error: "React is not defined"
- **Cause**: Missing `import React from 'react'` at the top
- **Fix**: Add this line to the top of your JSX file

### Error: "Module not found"
- **Cause**: Importing from wrong path or file doesn't exist
- **Fix**: Check the file path and make sure file exists

### Page shows blank/white
- **Cause**: Usually an error in the code
- **Fix**: Check browser console (F12) for error messages

### Changes don't appear in browser
- **Cause**: Need to refresh or hot reload didn't work
- **Fix**: Press `Ctrl + Shift + R` to force refresh, or restart dev server

---

## Important Terms Glossary

| Term | Meaning |
|------|---------|
| **Component** | A reusable piece of UI (like a LEGO brick) |
| **JSX** | HTML-like syntax inside JavaScript |
| **Route** | A URL path that shows a specific page |
| **State** | Data that can change and update the UI |
| **Props** | Data passed to a component |
| **Render** | Display something on the screen |
| **DOM** | The actual HTML displayed on the page |
| **Virtual DOM** | React's internal representation (faster updates) |
| **Hook** | Special React function (useState, useEffect, etc.) |
| **Export** | Make a file available for other files to use |
| **Import** | Use code from another file |

---

## Learning Resources

- **React Docs**: https://react.dev
- **React Router**: https://reactrouter.com
- **Vite**: https://vitejs.dev
- **MDN Web Docs** (HTML, CSS, JS): https://developer.mozilla.org
- **JavaScript Tutorial**: https://javascript.info

---

## Next Steps

1. **Explore the code**: Open each file and read the comments
2. **Make small changes**: Change colors, text, headings
3. **Add content**: Add new projects or institutes to `data.js`
4. **Create new pages**: Build a new page and add a route
5. **Learn more**: Read the official React documentation

**Happy learning! 🚀**
