# EduTrack

**EduTrack** is a lightweight, browser-based classroom management dashboard. It lets a teacher create classes, add students with their grades, edit or remove them, and see the class average at a glance — all from a single HTML file with no installation, no server, and no account required.

All data is saved in the browser's `localStorage`, so your classes and students are still there when you close and reopen the page.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
- [How It Works](#how-it-works)
  - [Data Model](#data-model)
  - [JavaScript Functions](#javascript-functions)
  - [Styling and Animations](#styling-and-animations)
- [Browser Support](#browser-support)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Features

| Feature | Description |
| --- | --- |
| **Create classes** | Add as many classes as you like (e.g. `JSS1`, `Maths A`, `Physics 101`). Each class appears as a button in the sidebar. |
| **Switch between classes** | Click a class in the sidebar to make it the active class and load its students. |
| **Add students** | Enter a student's name and numeric grade and add them to the active class. |
| **Edit grades** | Click ✏️ next to a student to enter a new grade. |
| **Delete students** | Click 🗑️ next to a student to remove them from the class. |
| **Automatic class average** | The average grade of the active class is recalculated (to 2 decimal places) every time the list changes. |
| **Persistent storage** | Everything is saved to the browser's `localStorage` and restored on page load. |
| **Modern UI** | Glass-style cards, gradient background and buttons, hover effects, and entry/click animations. |
| **Responsive layout** | The sidebar is hidden on screens narrower than 768px to give the main content more room. |

---

## Tech Stack

- **HTML5** – page structure
- **CSS3** – layout (Flexbox), glassmorphism (`backdrop-filter`), gradients, keyframe animations, and a media query for small screens
- **Vanilla JavaScript (ES6)** – application logic and DOM rendering
- **Web Storage API (`localStorage`)** – data persistence

There are **no frameworks, libraries, build tools, or dependencies**.

---

## Project Structure

```
EduTrack/
├── index.html   # The whole app: markup, styles (<style>) and logic (<script>)
└── README.md    # Project documentation (this file)
```

Inside `index.html`:

| Section | What it contains |
| --- | --- |
| `<style>` | Global reset, body background, sidebar, main area, top bar, cards, inputs, buttons, table, and mobile media query |
| `.sidebar` | App title (📘 ClassApp) and the `#classList` container where class buttons are rendered |
| `.main` | Top bar ("Dashboard" / "Welcome back 👋") and four cards: **Create Class**, **Add Student**, **Students** table, and **Average** |
| `<script>` | State, storage helpers, rendering functions, CRUD actions, and the button click animation |

---

## Getting Started

### Prerequisites

Any modern web browser (Chrome, Edge, Firefox, Safari). Nothing else is needed.

### Option 1 – Open the file directly

1. Clone or download the repository:

   ```powershell
   git clone https://github.com/logicgirl/EduTrack.git
   ```

2. Open `index.html` in your browser (double-click it, or drag it into a browser window).

### Option 2 – Run with a local web server (optional)

A local server is not required, but it can be convenient during development (for example, to use live reload).

Using **VS Code**: install the *Live Server* extension, right-click `index.html`, and choose **Open with Live Server**.

Using **Python**:

```powershell
cd EduTrack
```

```powershell
python -m http.server 8000
```

Then visit <http://localhost:8000> in your browser.

> **Note:** `localStorage` is tied to the page's origin. Data saved while opening the file directly (`file://`) is separate from data saved via `http://localhost:8000`, and data saved on one port is separate from another.

### Deploying

Because EduTrack is a single static file, it can be hosted on any static hosting service, such as **GitHub Pages**, Netlify, or Vercel. For GitHub Pages: go to the repository's **Settings → Pages**, choose the `main` branch and the root folder, and save.

---

## How to Use

1. **Create a class** – Type a class name in the **Create Class** card and click **Add**. The class appears in the left sidebar. (Creating a class with a name that already exists does nothing.)
2. **Select a class** – Click the class name in the sidebar. This makes it the active class and shows its students in the table.
3. **Add a student** – Type the student's name and grade in the **Add Student** card and click **Add Student**. If no class is selected you'll see a *"Select a class"* alert.
4. **Edit a grade** – Click ✏️ on a student's row and type the new grade in the prompt. Click *Cancel* to leave it unchanged.
5. **Delete a student** – Click 🗑️ on a student's row. The student is removed immediately (there is no confirmation).
6. **Check the average** – The **Average** card at the bottom always shows the average grade of the active class.

Your data is saved automatically after every change.

### Resetting all data

To wipe all classes and students, open the browser's developer tools (F12), go to the **Console**, and run:

```js
localStorage.removeItem("classes"); location.reload();
```

---

## How It Works

### Data Model

All data lives in a single JavaScript object called `classes`, where each key is a class name and each value is an array of students:

```json
{
  "JSS1": [
    { "name": "Ada", "grade": 85 },
    { "name": "Tunde", "grade": 72 }
  ],
  "Physics 101": [
    { "name": "Grace", "grade": 91 }
  ]
}
```

This object is stored in `localStorage` under the key **`classes`** as a JSON string. On page load it is read back with `JSON.parse(localStorage.getItem("classes")) || {}`, so a first-time visitor starts with an empty object.

The currently selected class is kept in the variable `currentClass` (in memory only — it is not saved, so no class is selected after a reload).

### JavaScript Functions

| Function | Purpose |
| --- | --- |
| `saveData()` | Serialises `classes` to JSON and writes it to `localStorage`. |
| `createClass()` | Reads the class name input; if it is non-empty and not already used, creates an empty student list, saves, and re-renders the sidebar. |
| `renderClasses()` | Clears `#classList` and adds one sidebar button per class. |
| `switchClass(name)` | Sets `currentClass` and calls `displayStudents()`. |
| `addStudent()` | Reads the name and grade inputs, alerts if no class is selected, otherwise pushes `{ name, grade }` into the active class, saves, and re-renders. |
| `displayStudents()` | Rebuilds the students table for the active class and recalculates the average (2 decimal places, or `0` for an empty class). |
| `editStudent(i)` | Prompts for a new grade for the student at index `i`, saves, and re-renders. |
| `deleteStudent(i)` | Removes the student at index `i`, saves, and re-renders. |
| Click listener | Gives every `<button>` a brief "press" effect by scaling it to 95% for 150 ms. |

On load, the script calls `renderClasses()` to draw the saved classes in the sidebar.

### Styling and Animations

- **Background:** a soft diagonal gradient (`#eef2ff` → `#f8fafc`).
- **Sidebar:** 230px wide, dark translucent slate (`rgba(30,41,59,0.95)`) with a blur; slides in from the left on load. Buttons turn blue (`#2563eb`) and shift right on hover.
- **Cards:** semi-transparent white with `backdrop-filter: blur(12px)`, rounded corners, a light shadow, a fade-in on load, and a slight lift on hover.
- **Primary buttons (`.btn`):** blue-to-indigo gradient (`#2563eb` → `#4f46e5`) that grows slightly on hover.
- **Inputs:** blue border and glow on focus.
- **Table:** full width, light header, row highlight on hover.
- **Animations:** `fadeIn` (page and cards) and `slideIn` (sidebar) keyframes.
- **Responsive:** below 768px the sidebar is hidden (`display: none`).

---

## Browser Support

Works in all current versions of Chrome, Edge, Firefox, and Safari. The frosted-glass effect relies on `backdrop-filter`; in browsers that don't support it the app still works, just without the blur.

---

## Known Limitations

EduTrack is an early-stage project. These are the current limitations worth knowing about:

- **Data is per browser and per device.** It is not synced anywhere; clearing browser data, using private/incognito mode, or switching browsers or devices means the data is not available. There is no export/backup yet.
- **No class can be selected on small screens.** The sidebar (the only way to choose a class) is hidden below 768px, so students cannot be added or viewed on most phones.
- **Limited input validation.** A student can be added with an empty name or empty grade (an empty grade is stored as `0`), and grades are not restricted to a range such as 0–100. Inputs are not cleared after adding.
- **Editing only changes the grade**, not the student's name. Entering non-numeric text when editing results in `NaN`.
- **Classes cannot be renamed or deleted** from the UI.
- **Special characters in class names** — a class name containing an apostrophe (e.g. `Mr O'Neil`) breaks its sidebar button, because the name is inserted into an inline `onclick` handler.
- **User input is inserted as raw HTML.** Names are rendered with `innerHTML`, so text containing HTML tags will be interpreted as HTML. Since the data never leaves the user's own browser the risk is low, but it should be fixed before any sharing or syncing is added.
- **No delete confirmation** and no undo.
- **The active class isn't highlighted** in the sidebar, and the table isn't labelled with the class name.
- **Selection isn't remembered** after a page reload.

---

## Roadmap

Ideas for future improvements:

- [ ] Mobile navigation (hamburger menu or class dropdown) so the app works on phones
- [ ] Input validation (required name, grade range 0–100) and clearing inputs after adding
- [ ] Rename and delete classes
- [ ] Edit student names, not just grades
- [ ] Highlight the active class and show its name above the table
- [ ] Confirmation before deleting
- [ ] Safe rendering using `textContent` / `createElement` instead of `innerHTML`
- [ ] Highest/lowest grade, pass/fail counts, and letter grades
- [ ] Search and sort students
- [ ] Attendance tracking
- [ ] Export / import data (CSV or JSON) for backup
- [ ] Charts of grade distribution
- [ ] Dark mode
- [ ] Optional cloud sync and teacher login

---

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch:

   ```powershell
   git checkout -b feature/your-feature-name
   ```

3. Make your changes in `index.html` and test them in a browser.
4. Commit with a clear message:

   ```powershell
   git commit -m "Add your feature"
   ```

5. Push the branch and open a Pull Request describing what you changed and why.

Please keep the project dependency-free and in a single file unless a change clearly benefits from splitting it up.

---

## License

No license has been chosen for this project yet. Until one is added, all rights are reserved by the author. If you'd like others to be able to use and modify the code, consider adding an open-source license such as [MIT](https://choosealicense.com/licenses/mit/).
