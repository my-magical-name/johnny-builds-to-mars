# Johnny Builds to Mars

A read-and-play story for kids, made with plain HTML, CSS, and JavaScript. It has no external libraries or build step.

## Read

Open `index.html` in a browser. Each page has a simple task. Drag, swipe, or hold as shown, then tap **Next page**. Use **Previous** to go back. Sound is optional.

On the first page, pick a color and draw a path from the yellow ring to Mars. The path saves in this browser's local storage, returns when the story is opened again, and animates with the rocket at launch. Use **Erase** to draw a new path. On Mars, swipe the dust away to find the empty snack box and the story's original ending.

## Publish with GitHub Pages

The project root contains its own `index.html`, so GitHub Pages can serve this project from the main branch and `/ (root)`. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, then select the main branch and `/ (root)`. `outputs/index.html` is a ready-to-open copy.
