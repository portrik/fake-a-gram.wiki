Server side is responsible for holding the session, communication with the database and rendering all of the dynamic data. It is divided into three major parts:
1. [db_communication.php](https://github.com/tehSIRius/fake-a-gram/wiki/Backend-Documentation#db_communicationphp)
1. [User Inaccessible PHP files](https://github.com/tehSIRius/fake-a-gram/wiki/Backend-Documentation#user-inaccessible-php-files)
1. [User Accessible PHP Files](https://github.com/tehSIRius/fake-a-gram/wiki/Backend-Documentation#user-accessible-php-files)

## db_communication.php

This file is responsible for all interactions with the database. This ensures that no data or server-side code responsible for interaction with potentially sensitive data could leak out. Some functions used in other files are also stored here, since this file is required in most files.

Communication with server is realised through PDO. This ensures that no potentially malicious code could be executed through user input. All of the SQL queries are first prepared and data is then inserted separately. Each file using database connection has to first create a PDO connection which is then passed to other functions. This means that no two functions can access the database at the same time.

All of the backend data checks are also present in this file. Each function using dynamic data and interacting with the database checks all of the inputs, if they are valid. 

**Noteworthy** is the inclusion of reCaptcha check for login and register requests. This functionality is unfortunately JavaScript dependent and users will not be able to log in or register if they have JavaScript execution disabled.

## User Unaccessible PHP Files

These files are logout.php, validation.php and interaction.php. If a GET (except for logout.php) or invalid POST requests are sent to these files, they are automatically redirected to the index page.

### logout.php
Logout serves only purpose and that is to unset the "username" value from the session, but the rest of the session is preserved. This means that the user is logged out, but all of their settings are preserved. If a request is sent, but user is not logged in, nothing happens.

### validation.php
Validation serves as a communication point for AJAX requests. This file handles requests for validation of already registered usernames and emails. Frontend asks, if a value is already present in the database, and validation responds with simple 'true' or 'false'.

Second purpose is for logging in. User does not have to send a POST request, instead an AJAX POST request is sent to validation.php and evaluated here. The file responds with a simple 'true' or 'false' and frontend reacts accordingly.

### interaction.php
Interaction handles AJAX requests for adding comments, likes and changing settings in the same way as validation.php. This removes the need for a webpage reload which is better for the user.

## User Accessible PHP Files

These files render a HTML5 document with dynamic data generated from server backend and handle POST requests in case Javascript execution is not possible. 

Only exception is style.php, which serves as a CSS file. It changes it's content based on the session values. This affects only nav, footer and a elements.