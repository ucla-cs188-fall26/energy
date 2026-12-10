# EnergySync

EnergySync tracks sleep and caffeine and estimates your energy throughout the day.

<p align="center">
  <img src="docs/logo.png" alt="EnergySync logo: a crescent moon with a steaming cup" width="200">
</p>

## Setup and run (local, iOS Simulator)

The app runs locally against a FastAPI backend on `http://localhost:8000`.

**Requirements (macOS):** Python 3.11+, Node.js 22.13+ with npm, Xcode with an iOS Simulator runtime, CocoaPods (`brew install cocoapods`), and several GB of free disk space for the first iOS build. The app uses an Expo **development build**. Expo Go will not work.

Check your Python version with `python3 --version`. The Python that comes with macOS is 3.9, which is too old. If yours is below 3.11, install a newer one with `brew install python@3.12` and use `python3.12` in place of `python3` in step 3.

### 1. Get the code

```sh
git clone https://github.com/ucla-cs188-fall26/energy.git
cd energy
```

Every step below starts from this `energy` folder (the repository root).

### 2. Prepare Supabase

- **Using the team's existing project:** ask the team for its project URL and publishable key, then skip to step 3. The database is already set up.
- **Setting up your own project:**
  - Use a Supabase project with email/password authentication enabled.
  - For a new database, run all eight files in `database/migrations/` in order, from `01_create_user_profiles.sql` through `08_preferences_profile_fields.sql`. Skip migrations already applied.
  - Add `energyapp://auth/callback` to the allowed authentication redirect URLs.
  - Get the project's URL and **publishable key** (`sb_publishable_...`).

The backend and the app must use the same project.

### 3. Backend setup

From the repository root:

```sh
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
cp -n .env.example .env
```

In `backend/.env`, set your Supabase values. Keep `ENERGY_ENVIRONMENT=development` from the example: it enables the development-only **Simulate Sleep** tool.

```dotenv
ENERGY_ENVIRONMENT=development
SUPABASE_URL=https://YOUR_PROJECT.supabase.co
SUPABASE_PUBLISHABLE_KEY=sb_publishable_YOUR_KEY
```

### 4. Frontend setup

In a second terminal, from the repository root:

```sh
cd mobile
npm ci
cp -n .env.example .env
```

In `mobile/.env`:

```dotenv
EXPO_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_YOUR_KEY
EXPO_PUBLIC_API_URL=http://localhost:8000
```

Never commit either `.env` file. Both are git-ignored, and only the `.env.example` files are tracked.

### 5. Start FastAPI and Expo

**Backend terminal** (inside `backend/`, keep it running):

```sh
source .venv/bin/activate
python -m uvicorn energy_api.main:app --reload --port 8000
```

Check that [http://localhost:8000/health](http://localhost:8000/health) returns `{"status":"ok"}`. The API docs are at [http://localhost:8000/docs](http://localhost:8000/docs). In development mode, they list `POST /development/energy/simulate`.

**Frontend terminal** (inside `mobile/`, keep it running).

The first time, build and install the development app in the Simulator. This also starts Expo. The first build takes several minutes:

```sh
npx expo run:ios
```

After that, you only need to start Expo, then press **`i`** to open the app in the Simulator:

```sh
npx expo start --localhost --clear
```

Run `npx expo run:ios` again only after native dependency or `app.json` changes.

**Troubleshooting**

- **Simulate Sleep missing or failing:** the button only appears in the development build installed by `npx expo run:ios`. If it shows *Simulation unavailable*, set `ENERGY_ENVIRONMENT=development` in `backend/.env` and restart uvicorn.
- **The app can't reach the backend:** check that uvicorn is running on port 8000. Values in `mobile/.env` are built into the bundle, so after changing them, stop Expo and run `npx expo start --clear`.

### 6. Run the core demo

1. **Log in** with a test account. For a new account, choose **Get started**, complete setup, and sign up. If prompted to verify your email, open the link on the same device that requested it, then log in.
2. **Check the connection:** open **Account → Verify backend connection**. Your email should appear in the success message.
3. **Track sleep:** open **Sleep → Start sleep**, then **Stop sleep**. Answer **How refreshed do you feel?** (1–5) on the screen that appears. Check **History** for the saved entry with its duration and rating.
4. **Log caffeine:** open **Caffeine** and select a quick-add drink. For a custom drink, choose **Add another drink → Other**, enter its name, caffeine in mg, and serving volume in ml, then log it. Check the daily total; use the edit/delete controls to change an entry.
5. **View prediction:** return to **Home** to see the energy circle, caffeine remaining, and hourly forecast update from your recorded data. Energy is unavailable without recent completed sleep or while sleep/a nap is active. The score is a formula estimate, not a validated measurement.
6. **Simulate sleep (development only):** on **Home**, open **Simulate Sleep**, choose a duration, and run it to preview the forecast without saving anything. **Reset Simulation** returns to your real data.
7. **Optional:** log a nap with a refreshed rating, or record a 1–10 energy rating under **Insights**. Reload the app to check that your login and saved history persist.

### Tests

Inside `backend/`, with the virtual environment activated, run `python -m pytest`.

Inside `mobile/`, run `npm test` and `npm run typecheck`. The frontend contract tests also require the backend virtual environment.
