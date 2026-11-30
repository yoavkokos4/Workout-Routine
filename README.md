# Pump: Training Log

A minimal, personal workout tracker you can install on your phone. Log sets, plan training days and follow your progress.
Everything is stored on your device. There is no account and no server.

**Live:** https://yoavkokos4.github.io/Workout-Routine/

<p>
  <img src="docs/home.png" alt="Home with next workout, weekly goal and last-time lifts" width="240">
  <img src="docs/workout.png" alt="Workout screen with a logged set and rest timer" width="240">
  <img src="docs/home-dark.png" alt="Home dashboard in dark mode" width="240">
</p>

## Features
- **Home:** your next workout and when you last did it, your weekly goal progress, and a "Beat last time" list of what you lifted on each exercise, with a nudge when you've earned a heavier weight.
- **Workout:** log weight and reps for each set with large steppers, values pre-filled from last time, a rest timer and a progress bar that stays on screen.
- **Trends:** a strength chart for each exercise, workouts per week against your goal, and your personal records.
- **History:** every past session, with filters and search.
- **Plans:** edit your training days and their exercises.
- **Settings and backup:** export and import your data as a file.
- **Light and dark mode**, following your phone's setting.
- **Works offline** and can be added to your home screen (it is an installable web app).

## Run it
Open `index.html` in a browser, or visit the live link and use "Add to Home Screen".

## Notes
Data is kept in the browser's localStorage under one key, so use the backup export before clearing site data.
A small service worker (`sw.js`) caches the app for offline use. Its cache name is bumped whenever `index.html` changes.
