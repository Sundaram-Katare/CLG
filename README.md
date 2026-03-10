# Mini Apps - Day 6 Assignment 🚀

A collection of two mini applications built with vanilla JavaScript, demonstrating mastery of the **localStorage API** and **inline CSS styling**.

## Projects Overview

### 1. 🌓 Dark Mode Toggle
A simple but elegant theme switcher that persists user preference using localStorage.

**Features:**
- Toggle between light and dark modes
- Smooth CSS transitions
- Theme preference saved to localStorage
- Persists across browser sessions
- Mobile-responsive design

**Learning Points:**
- `localStorage.setItem()` and `localStorage.getItem()`
- CSS transitions and media queries
- DOM manipulation with JavaScript

**Files:**
- `dark-mode-toggle/index.html` - Complete app with inline styles and JavaScript

---

### 2. 📝 Sticky Notes
A full-featured note-taking application with create, read, update, and delete (CRUD) operations, all persisted in localStorage.

**Features:**
- ✅ Create unlimited notes
- ✅ Edit note title and content
- ✅ Choose from 6 beautiful colors
- ✅ Delete notes with confirmation
- ✅ All data persisted in localStorage
- ✅ Data survives page refresh
- ✅ Beautiful responsive grid layout
- ✅ Modal-based editing interface

**Learning Points:**
- Complete CRUD operations with localStorage
- JSON serialization/deserialization
- Modal dialogs and form handling
- Event listeners and event delegation
- Grid layout and responsive design

**Files:**
- `sticky-notes/index.html` - Complete app with all functionality

---

## localStorage API Reference

### Basic Methods Used

```javascript
// Store data
localStorage.setItem('key', value);

// Retrieve data
const data = localStorage.getItem('key');

// Remove specific item
localStorage.removeItem('key');

// Clear all localStorage
localStorage.clear();

// Get item count
console.log(localStorage.length);
```

### Key Implementation Details

**Dark Mode Toggle:**
```javascript
// Save theme preference
localStorage.setItem('theme', 'dark');

// Load theme on page load
const savedTheme = localStorage.getItem('theme');
```

**Sticky Notes:**
```javascript
// Store notes as JSON
const notes = [...];
localStorage.setItem('stickyNotes', JSON.stringify(notes));

// Retrieve and parse notes
const notes = JSON.parse(localStorage.getItem('stickyNotes'));
```

---

## Inline CSS Implementation

All CSS is implemented using `<style>` tags within HTML files. No external stylesheets are used.

**Key Techniques:**
- CSS Grid for responsive layouts
- CSS Flexbox for component alignment
- CSS Transitions for smooth interactions
- CSS Variables and custom properties
- Media queries for mobile responsiveness

---

## Getting Started

### Option 1: Local Development
1. Clone or download this repository
2. Open `index.html` in your web browser
3. Click on either app to launch it

### Option 2: Live Server (Recommended)
1. Install VS Code Live Server extension
2. Right-click on `index.html`
3. Select "Open with Live Server"

---

## File Structure

```
CLG/
├── index.html                 (Main entry point / Portfolio page)
├── dark-mode-toggle/
│   └── index.html            (Dark Mode Toggle App)
├── sticky-notes/
│   └── index.html            (Sticky Notes App)
├── .gitignore                (Git configuration)
└── README.md                 (This file)
```

---

## Browser Compatibility

- ✅ Chrome/Edge (Latest)
- ✅ Firefox (Latest)
- ✅ Safari (Latest)
- ✅ All modern browsers with localStorage support

**Note:** localStorage requires modern browser. IE11+ supported.

---

## localStorage Limitations

- Storage limit: ~5-10MB per domain (varies by browser)
- Data stored as strings (requires JSON serialization)
- Synchronous operations (can impact performance)
- Same-origin policy applies

---

## Lessons Learned

### ✓ localStorage API
- Persist user preferences without backend
- Understand localStorage vs sessionStorage differences
- Handle JSON serialization/deserialization
- Build apps that gracefully handle missing data

### ✓ CSS Skills
- Write clean, maintainable inline styles
- Create responsive designs without external frameworks
- Implement smooth transitions and animations
- Use modern CSS features (Grid, Flexbox, etc.)

### ✓ JavaScript Best Practices
- Modular function design
- Event handling and delegation
- DOM manipulation efficiently
- Data persistence strategies

---

## Future Enhancements

Possible improvements for future iterations:
- [ ] Export/Import notes functionality
- [ ] Search and filter notes
- [ ] Tags and categories
- [ ] Cloud sync with Backend API
- [ ] Dark mode for Sticky Notes
- [ ] Note sorting options
- [ ] Undo/Redo functionality
- [ ] Desktop notifications

---

## Submission Details

**Assignment:** Day 6 - localStorage Mastery  
**Date:** March 9-10, 2026  
**Status:** ✅ Complete & Ready for GitHub

### To Deploy to GitHub:

1. Initialize git repository:
```bash
git init
git add .
git commit -m "Day 6: localStorage Mini Apps - Dark Mode Toggle & Sticky Notes"
```

2. Add remote and push:
```bash
git remote add origin https://github.com/YOUR_USERNAME/repository-name.git
git branch -M main
git push -u origin main
```

3. Enable GitHub Pages:
- Go to repository Settings
- Scroll to "GitHub Pages"
- Select main branch as source
- Access your portfolio at: `https://YOUR_USERNAME.github.io/repository-name/`

---

## License

Open source - Feel free to use, modify, and distribute!

---

## Author Notes

This assignment demonstrates practical understanding of:
- Client-side data persistence
- Modern JavaScript patterns
- Responsive UI/UX design
- Professional code organization

All code is written in vanilla JavaScript with no dependencies, making it lightweight and educational.

---

**Happy Coding! 🎉**
