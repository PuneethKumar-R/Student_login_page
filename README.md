# Student Login Page

A single-file HTML demo of a student portal login form. The form checks your input in the browser and displays a simulated login result. Use sample credentials to try it.

## How to run it

Open the [live student login page](https://puneethkumar-r.github.io/Student_login_page/) or open `index.html` from your downloaded copy of the project. To serve the page locally instead, run this command from the folder containing the file:

```sh
python -m http.server 8000
```

Then open [the login page](http://localhost:8000/) in your browser.

## Try it

1. Click **Log in** with an empty form. The page asks for a student ID or email and moves focus to that field.
2. Enter `student-demo` as the ID. Try a password shorter than six characters to see the password validation message.
3. Enter `demo123` and use **Show** and **Hide** to toggle password visibility. Click **Log in**. After a short delay, the form displays a demo success message with your ID.

**Forgot password?** displays a message directing you to the department office. **Keep me logged in** is a visual placeholder. The demo has no account backend or persistent login session.

## Customizing

The HTML, CSS, and JavaScript are all in `index.html`. Edit the portal description and bullet list in the side panel, or adjust the CSS variables in the style section to change the colors. The page follows the system light or dark preference and switches to a single-column layout on smaller screens.
