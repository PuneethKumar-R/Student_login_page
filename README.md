# Student Login Page

A single-file HTML demo of a student portal login page.

## What's included

- `student-login.html` — the entire page (HTML, CSS, and JavaScript in one file)

## Features

- Student ID / email field and password field
- Show / Hide password toggle
- "Keep me logged in" checkbox
- "Forgot password?" link (shows a placeholder message — not connected to anything)
- Basic validation: empty ID, password under 6 characters
- Light and dark mode support (follows your system/browser setting)
- Responsive layout for mobile screens

## How to run it

1. Save `student-login.html` anywhere on your computer.
2. Double-click the file. It opens in your default browser.
   - If it opens in a text editor instead, right-click the file and choose **Open with → Chrome / Edge / Firefox**.

Alternative: run a local server from the folder containing the file —
```
python -m http.server 8000
```
then open `http://localhost:8000/student-login.html` in your browser.

## Try it

Type any student ID and a password of 6+ characters, then click **Log in**. You'll see a demo success message after about a second.

Leave a field empty, or enter a short password, to see the error messages.

## This is a demo, not a real login system

The login button does not check your details against any real account — it only simulates a delay and shows a message. To make it functional, open the `<script>` section near the bottom of the file and replace this part:

```js
// Demo only: replace this timeout with a call to your login API.
setTimeout(function(){
  ...
}, 900);
```

with a real request to your backend, for example:

```js
fetch('/api/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ id: sid.value, password: pw.value })
})
  .then(res => res.json())
  .then(data => { /* handle success or failure */ });
```

## Customizing

- Colors and fonts are defined as CSS variables near the top of the `<style>` section (`--bg`, `--brand`, `--side`, etc.) — change these to match your college's branding.
- The left-hand panel text and bullet list can be edited directly in the HTML to describe your own portal's features.
