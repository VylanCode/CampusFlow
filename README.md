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


---

## CampusFlow accounts, logo and cloud saving

This version adds a CampusFlow academic-navigation logo, a signup/login screen, editable student profile details, logout, and per-account cloud persistence for tasks, theme, onboarding state and profile information.

### One-time Supabase setup (required for real accounts)

This deployment is already connected to the Supabase project **campusflow** (`https://bxhapxxnbpdwlpohkjga.supabase.co`): the URL and publishable key are set in `app.js`, and the `campusflow_user_data` table with the Row Level Security policies below has been created. The steps below are only needed if you want to connect a different Supabase project.

1. Create a free project at [https://supabase.com](https://supabase.com).
2. In the Supabase dashboard, open **Project Settings → API**. Copy the **Project URL** and the **anon/public key**. Never use or publish the `service_role` key.
3. Open `app.js` and replace these two placeholders near the top:

   ```js
   const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
   const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
   ```

4. In Supabase, open **SQL Editor → New query**, paste and run:

   ```sql
   create table if not exists public.campusflow_user_data (
     user_id uuid primary key references auth.users(id) on delete cascade,
     data jsonb not null default '{}'::jsonb,
     updated_at timestamptz not null default now()
   );

   alter table public.campusflow_user_data enable row level security;

   create policy "Users can read their own CampusFlow data"
   on public.campusflow_user_data for select
   to authenticated
   using (auth.uid() = user_id);

   create policy "Users can insert their own CampusFlow data"
   on public.campusflow_user_data for insert
   to authenticated
   with check (auth.uid() = user_id);

   create policy "Users can update their own CampusFlow data"
   on public.campusflow_user_data for update
   to authenticated
   using (auth.uid() = user_id)
   with check (auth.uid() = user_id);
   ```

5. In Supabase **Authentication → URL Configuration**, add your deployed website URL to the allowed redirect URLs. For local testing, you can add `http://localhost:5500`.
6. Save the files and deploy the website using HTTPS. Open it and create an account.

### How the account system works

- Signup requires a name, email and password (minimum 8 characters).
- Login uses the registered email and password.
- Supabase handles password hashing, authentication sessions and account security; this website does not store passwords in local storage.
- If email confirmation is enabled in Supabase, users must confirm their email before logging in.
- Tasks, profile information and preferences are saved in a row belonging to the signed-in user's ID. Row Level Security prevents users from reading or changing another user's row.
- The Profile page lets users edit their name, email, matriculation number, group, department and level. Supabase may send a confirmation message when the email address changes.
- Logout ends the Supabase session.

### Important deployment notes

- Internet access is required for Supabase authentication and cloud saving.
- The Supabase URL and anon/public key are intended for browser use; database access is protected by the Row Level Security policies above. Never put a service-role secret in `app.js`.
- If the Supabase credentials or database table are not configured, the app displays a setup message and disables account submission rather than pretending signup succeeded.
- The project still uses browser local storage as a local cache. Cloud data is loaded for the signed-in account and changes are synchronized to Supabase.
