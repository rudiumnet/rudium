# Rudium website

## Website files
- `index.html` is the homepage.
- `apps.json` stores the project catalogue.
- `app.js` reads the JSON and renders the cards.
- Each card links to the `page` filename in its JSON object.
- Each app has its own standalone HTML page.
- `styles.css` contains the shared homepage styles.

## Add a new app
Use the separate **Rudium App Page Generator** tool; it is not part of this website package.

1. Open the generator HTML file locally in your browser.
2. Enter the project details and select its `.ico` application icon.
3. Download the generated HTML file, the `.ico` file, and the JSON entry.
4. Put the generated HTML file beside `index.html`.
5. Put the downloaded `.ico` file inside an `icons` folder beside `index.html`. Create the folder if needed.
6. Add the JSON object to `apps.json`, inside the outer array, with a comma separating it from the previous object.
7. Upload/redeploy the updated website folder, including the `icons` folder.

The JSON `icon` value points to the ICO file, for example `icons/my-new-app.ico`. The homepage card and generated app page both use this file. The generated app page also uses it as the browser tab favicon.

The `page` value must exactly match the generated HTML filename, including `.html`.

## Existing example projects
The sample projects retain their placeholder symbols until you supply real `.ico` files. To switch one to an actual icon, put its ICO in `icons/` and change that project's `icon` value in `apps.json` to the relative path, such as `icons/switchyard.ico`.

## Local preview
Run `python -m http.server 8000` in this folder and open `http://localhost:8000`.
