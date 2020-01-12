## HTML

HTML5 is used throughout the project. All of the pages were validated without errors or warnings except Settings. Settings has one warning, which is present because of the input for colour. This feature is supported on most mobile and desktop browsers, so it should not be a web breaking problem.

All of the forms have labels and required attribute, where applicable. Register form also has autocomplete attributes. This stops browsers from autocompleting passwords and usernames during the registration process.

## CSS

CSS is present both in screen and print forms. Print is only included in the main page, since other pages have no content and thus print skin is not used there. Main style file is a PHP file that acts as a CSS file. This allows the server to change colours of the nav and a elements.

**Noteworthy** is the inclusion of the prefers-color-scheme media query. This allows the site to use two different CSS files based on system preference of theme (dark or light). If no preference is reported by the system, the dark theme is used as a fallback. Most desktop browsers support this feature, just like Chrome, Firefox and the Android Browser do. 