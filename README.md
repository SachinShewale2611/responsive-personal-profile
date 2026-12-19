# Personal Profile Card

A responsive, dependency-free profile card built as a single `index.html` file.

## Run locally

### Open directly

Open `index.html` in a modern web browser. No installation or build step is required.

### Serve with Python (optional)

From this project folder, run:

```sh
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000) in your browser. Stop the server with `Ctrl+C`.

## Try the features

- Use the theme button to switch between light and dark mode. The page follows your system preference on first load and remembers your selection in local storage.
- Activate a skill badge by clicking it or focusing it and pressing Enter or Space. The inline panel shows that skill's engineering highlight; activating the open badge again closes it.
- Use **Copy Email** to copy the email address, then paste it into a text field to confirm.

The page uses browser clipboard access when available and a fallback copy method otherwise. Clipboard behavior may vary when opening the file directly; serving it locally over `localhost` provides a secure context for the browser clipboard API.
