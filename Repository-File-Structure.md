## Introduction
This page shows how the file structure is laid out within the repository.

## Structure
The repository contains several files & folders:

#### `themes`
Contains the HTML for all of the themes for the widget. Please see the [creating a theme](#) page to see how to make your own theme. All themes are in a subfolder which contains the `html` and `css`. For example, the **Clean** theme is in the `/themes/0-clean/index.html` and `/themes/0-clean/index.css`.

#### `colors`
Contains the `CSS` color values for all of the color profiles, named `primary-secondary.css` where the primary color is followed by the secondary color in the filename.

#### `js`
Contains all of the JavaScript logic for the widget. For each new file added, add it to the end of the body along with the other JavaScript. *Remember: The order of the <script> tags matters execution wise, so the theme and color are imported first etc.*

#### `index.html`
Contains all of the basic, required HTML for the widget to work.