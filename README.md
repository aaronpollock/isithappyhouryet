# Is It Happy Hour Yet?

A single-page site that counts down to 4 PM happy hour (4–7 PM) in your local timezone.

Live at [isithappyhouryet.today](https://isithappyhouryet.today/)

## Features

- Live countdown timer that updates every second
- Glow intensity that builds as 4 PM approaches
- Confetti celebration when happy hour hits
- Three vibes: Minimal, Warm, Party (persisted via localStorage)
- Mini confetti burst on click/tap
- Share button (Web Share API with clipboard fallback)

## Structure

```
public/
  index.html        # Everything — markup, styles, and JS in one file
  bar.jpg           # Background image
  fonts/            # Self-hosted Righteous font (woff2)
  vendor/           # canvas-confetti.min.js
  *.png / *.ico     # Favicons
```

## Running Locally

Serve the `public/` directory with any static file server:

```bash
# Python
python3 -m http.server 8000 --directory public

# PHP
php -S localhost:8000 -t public
```

Then open `http://localhost:8000`.

## Happy Hour Logic

Happy hour is 4–7 PM in the **browser's local timezone** (`currentHour >= 16 && currentHour < 19`). The countdown targets today's 4 PM if it hasn't passed, or tomorrow's 4 PM if it has.
