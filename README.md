# Student Prompt Collector

A web app that collects students' AI chat logs and extracts every prompt they wrote. I built it for graduate Machine Learning and NLP / Deep Learning courses at Yuan Ze University, where more than 50 students have used it.

## The problem

Students use ChatGPT, Gemini and Claude for homework, but instructors cannot easily see how. Reading long chat exports by hand takes too much time.

## What it does

1. A student enters their name, ID and homework, then uploads a chat export (PDF, JPG or PNG).
2. The Claude API reads the file and returns the student's prompts as structured JSON.
3. The app saves the result to Google Sheets, with a separate tab for each homework.
4. The Professor View lets instructors search, filter by homework and download a CSV.

## How it works

```
Browser (HTML, CSS, JavaScript)
   |
   |-- file --> Cloudflare Worker --> Claude API --> prompts as JSON
   |
   |-- result --> Google Apps Script --> Google Sheets
```

The Cloudflare Worker sits between the browser and the Claude API, so the API key stays on the server and out of the page.

## Built with

- HTML, CSS and JavaScript in a single page, with no framework
- Cloudflare Workers
- Anthropic Claude API (PDF and image input, structured JSON output)
- Google Apps Script and Google Sheets

## Set up your own copy

1. Create a Google Sheet and add the Apps Script shown on the app's Setup tab. Deploy it as a web app.
2. Create a Cloudflare Worker that forwards requests to the Claude API. Store your API key as a Worker secret.
3. In `index.html`, replace the Worker address and the Apps Script address with your own.
4. Open `index.html` in a browser, or host it on GitHub Pages.

The Worker code is not included in this repository.

## Privacy

This repository contains no student data. Never put an API key in `index.html`, because anyone who opens the page can read it.

## Author

Suriya Prakash Rajan, PhD candidate in Electrical Engineering, Yuan Ze University
