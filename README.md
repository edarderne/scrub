# SCRUB

Domestic worker task management app.

## Deploy to Vercel

1. Push this folder to a GitHub repo
2. Go to vercel.com → New Project → Import that repo
3. No build settings needed — it's a static HTML file
4. Hit Deploy

## Usage

- **Worker view**: Default screen. Tap tasks to tick them off with a timestamp.
- **Owner view**: Tap the person icon (top right) → enter PIN 1994

## Changing the PIN
Open `index.html`, find `const PIN = '1994';` near the top of the script and change the value.
