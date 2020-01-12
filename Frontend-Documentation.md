Client side code is responsible for data validation, communication with backend through AJAX requests and enhancing user experience. Only JavaScript code present in HTML files are init methods, which are called at the end of the document. This code is divided into three files:

1. [userValidation.js](https://github.com/tehSIRius/fake-a-gram/wiki/Frontend-Documentation#uservalidationjs)
1. [mainPage.js](https://github.com/tehSIRius/fake-a-gram/wiki/Frontend-Documentation#mainpagejs)
1. [settingsPage.js](https://github.com/tehSIRius/fake-a-gram/wiki/Frontend-Documentation#settingspagejs)

## userValidation.js

User Validation is used in Register, Login and Add Post pages. It's main purpose is to validate all of the submitted data before they are sent to the backend. Warning messages are usually displayed on the page to warn the user that their data is wrong.

Some of these validations use AJAX POST requests to validate data with backend before they are submitted. This happens at the Register page, where emails or usernames can be a duplicate. That is why fronted can send a POST request to see, if any of the submitted information is duplicated and could not be submitted.

**Noteworthy** is the inclusion of reCaptcha. This function is called at the page load and sets it's theme according to the system theme preference (light/dark). reCaptcha generates a token which is then sent to backend for evaluation. In case of a bot activity, a generic warning message is used.

## mainPage.js

Main page has two functions. First is to send AJAX POST requests when submitting a like a or comment. All of the data is again processed at backend and only a success message is returned. User does not have to reload their page because of this.

The second function is to provide an overlay. Some images may be too small, so an option to open them in their full resolution in an overlay is presented. User only has to click on the picture and full document overlay is opened. Clicking again on the overlay closes it.

## settingsPage.js

Settings page again serves two functions. First is sending AJAX POST requests to save or reset user defined settings. 

The second is giving a live preview of what their settings will look like. This means temporarily changing the colour of the nav element and the font colour of the a elements. These changes are not permanent and have to be saved to take effect on other pages or after a reload.