# GlowStudy · Science in the browser

A single-file educational prototype. JavaScript handles screen navigation and the sign-in dialog.

## Terminal

Run these commands from the repository root.

```sh
# Python 3 · Press Ctrl+C to stop the server
python -m http.server 8000 --bind 127.0.0.1 --directory "."
```

## Development notes

Open the [local preview](http://127.0.0.1:8000/index.html). Complete the sign-in flow with dummy data, then refresh the tab. The function `performLogin()` updates `userLoggedIn` in memory. This mock session has no credential verification.

If a screen disappears, set a breakpoint in `showPage(pageId)` and compare its argument with the expected element ID.
