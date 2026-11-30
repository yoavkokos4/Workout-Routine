# Pump: Training Log

A minimal, personal workout tracker you can install on your phone. Log sets, plan training days and follow your progress.
Everything is stored on your device. There is no account and no server.

**Live:** https://yoavkokos4.github.io/Workout-Routine/

<p>
  <img src="docs/home.png" alt="Home screen with weekly goal and next workout" width="260">
  <img src="docs/workout.png" alt="Workout screen with a logged set and rest timer" width="260">
</p>

## Features
- **Home:** weekly goal ring, a strip of the last 7 days and your next workout.
- **Workout:** log weight and reps for each set, with the values pre-filled from last time and a rest timer.
- **Trends and History:** best weights, charts and every past session.
- **Plans:** edit your training days and their exercises.
- **Settings and backup:** export and import your data as a file.
- **Works offline** and can be added to your home screen (it is an installable web app).

## Run it
Open `index.html` in a browser, or visit the live link and use "Add to Home Screen".

## Notes
Data is kept in the browser's localStorage under one key, so use the backup export before clearing site data.
A small service worker (`sw.js`) caches the app for offline use. Its cache name is bumped whenever `index.html` changes.
