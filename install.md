# Install Guide
*For pre-alpha dev work*

## Prerequisites

You need the following:

- PHP-enabled web server
- mysqli-enabled database
- working web browser

I'd recommend installing XAMPP ([https://www.apachefriends.org](https://www.apachefriends.org)) locally for an easy dev environment.

After you've successfully completed installing XAMPP ([[XAMPP home screen displays|http://localhost]]), make sure both Apache and MySQL are running.

## Database setup

Import the **clean.sql** file to your chosen database via [[PhpMyAdmin|http://localhost/phpmyadmin/]], it will create the necessary tables and fill in *some* test data.

You'll need to edit [[backend/database.php|https://github.com/jyoko/clean-app/blob/restruct/backend/database.php]] to match your username/password/database, it's 'root/appitizer/clean' in the file. If you don't change the default configuration root has no password, so change the values to ('root','','*myDatabase*').

## You're done!

Copy the entire project into your htdocs or other web-accessable directory and browse to localhost/*local-directory*/worksheet.html to try it out.

In a broader sense, appIzer can be applied to any FORM, and the core components will continuously be more usable independent of the dev project.
