# LinkSnap (URL Shortener)

Paste a long link, get a short one, and see how many times it's been clicked.

**Live demo:** https://url-shortener-d4fw.onrender.com
(Free hosting, so the first load can be slow and links reset on restarts.)

## Features
- Random or custom short codes
- Click counting
- URL validation

## Built with
Node.js, Express, HTML/CSS/JavaScript. Links are saved in a JSON file.

## Run it locally
    npm install
    npm start
Then open http://localhost:3000

## What I'd improve
- Use a real database so links don't get wiped
- Add login, so people only see their own links
- Add rate limiting
