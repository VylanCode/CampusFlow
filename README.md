# CampusFlow — Mobile Navigation and Gestures

A responsive, mobile-first student practical project demonstrating navigation patterns and touch interactions. Built with plain HTML, CSS and JavaScript. No backend, API key, build step or paid service is required.

## Run locally

**Option A — open directly**
1. Download and extract the ZIP.
2. Open `index.html` in a modern browser.

**Option B — run a local static server (recommended)**
1. Install Python 3 if it is not already installed.
2. Open a terminal in the extracted `CampusFlow` folder.
3. Run:
   ```bash
   python -m http.server 8000
   ```
4. Visit `http://localhost:8000`.

The app stores task changes and theme preferences in `localStorage` under `campusflow-demo-v1`. Data remains in the browser on that device. Use **Profile → Reset demo data** to restore the sample state. First launch shows onboarding; skipping or completing it saves the onboarding state.

## Features

- Three-step onboarding with Previous, Next, Skip, Get Started and horizontal swipe.
- Persistent bottom tab navigation: Home, Courses, Tasks and Profile.
- Course search, course detail hierarchy, in-app back control and browser history support.
- Task creation, editing, completion, deletion, required-field validation and delete confirmation.
- Swipe-left task actions, swipe-right close, long-press action menu, plus visible action buttons.
- Home refresh button and pull-down-to-refresh gesture.
- Light/dark theme and resettable sample data.
- Navigation and Gestures Guide.
- Keyboard focus indicators, labelled controls, semantic dialog, focus return and basic focus trapping.
- Layout adapts to 320px mobile screens and wider desktop screens.

## Test checklist

Use this checklist after launching the app. Gesture tests are easiest on a touchscreen; desktop pointer and keyboard alternatives are included.

### Welcome and onboarding
- [ ] First launch opens onboarding.
- [ ] Next advances through all three pages; Previous goes back.
- [ ] Skip exits onboarding immediately.
- [ ] Get Started exits from the final page.
- [ ] Swipe left advances and swipe right goes back.
- [ ] Reload after completion opens the dashboard rather than onboarding.

### Home
- [ ] Announcements, shortcuts and focus card render.
- [ ] Each shortcut opens its intended screen.
- [ ] Refresh button displays feedback.
- [ ] Pull down from the top on a touch device displays refresh feedback.
- [ ] Navigation & Gestures Guide opens correctly.

### Courses and navigation
- [ ] Search filters by course name, code and lecturer.
- [ ] No-result search shows an empty state.
- [ ] Selecting a course opens the correct detail.
- [ ] In-page Back returns to the course list.
- [ ] Browser Back returns from course detail to the previous route.
- [ ] Bottom tabs navigate between all four main sections.

### Tasks and gestures
- [ ] Add task with valid title and due date; it appears in the list.
- [ ] Empty title and missing due date show validation errors.
- [ ] Edit a task and confirm changes persist after reload.
- [ ] Complete and uncomplete a task with its checkbox.
- [ ] Filter All, Active and Done.
- [ ] Delete opens a confirmation; Cancel preserves the task.
- [ ] Confirm Delete removes the task.
- [ ] Swipe left reveals Edit/Delete; swipe right closes actions.
- [ ] Long-press a task opens the action menu.
- [ ] Visible Edit, Delete and ••• buttons work without gestures.
- [ ] Empty list shows an empty state and Add task action.

### Profile, settings and dialogs
- [ ] Profile information displays.
- [ ] Dark mode toggle changes theme and persists after reload.
- [ ] Header theme control also toggles theme.
- [ ] Reset demo data asks for confirmation; cancel preserves data.
- [ ] Confirm reset restores sample tasks and light theme.
- [ ] Dialog closes with ×, backdrop click and Escape.
- [ ] Tab/Shift+Tab remains within an open dialog; closing returns focus to the opener.

### Guide, responsive and accessibility
- [ ] Guide explains tab, hierarchical, sequential and modal navigation.
- [ ] Guide explains swipe left/right, long press, tap and pull to refresh.
- [ ] Test at 320px, 375px, tablet and desktop widths; no horizontal overflow.
- [ ] Keyboard Tab reaches controls and visible focus rings appear.
- [ ] Inputs and buttons have accessible labels or visible text.
- [ ] Touch scrolling remains usable on task rows.

## Publish to a public HTTPS URL

The project is static and can be hosted free on GitHub Pages, Netlify or Cloudflare Pages. No deployment is performed by this project package, so a public URL is not claimed here.

### GitHub Pages
1. Sign in to GitHub and create a new public repository (for example `campusflow`).
2. Upload `index.html`, `styles.css`, `app.js` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. The URL will be shown in the Pages settings and normally follows `https://YOUR-USERNAME.github.io/campusflow/`.

### Netlify Drop
1. Visit https://app.netlify.com/drop and sign in or create a free account.
2. Drag the extracted `CampusFlow` folder onto the drop area.
3. Netlify will publish the site and show its generated HTTPS URL.
4. Optionally change the site name in Site configuration.

### Cloudflare Pages
1. Create a Pages project in the Cloudflare dashboard.
2. Connect the Git repository or upload the static assets using the direct-upload workflow.
3. Set the build command to blank / none and output directory to the project root.
4. Deploy and use the generated `*.pages.dev` HTTPS URL.

## Project files

- `index.html` — page structure and accessible dialog shell.
- `styles.css` — responsive visual system, themes, components and focus styles.
- `app.js` — sample data, routing, local storage, gestures, dialogs and rendering.
- `README.md` — setup, test checklist and publishing guide.

## Notes

- Campus data is fictional sample content for demonstration.
- Onboarding swipe and task swipe are implemented with pointer/touch events; vertical task scrolling is left to the browser.
- Pull-to-refresh is a local demonstration and does not contact a server.
- The app uses a Google Fonts stylesheet when online and falls back to system sans-serif fonts when offline.
