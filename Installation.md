## Installation

1. Copy/upload all files into a folder alongside your current website files.
1. Make sure this folder has write permissions to allow the database to be created.
1. In a web browser navigate to the folder you have just created, you should now be presented with confirmation that the system is working.

## Managing users
There are two types of user, a superuser and a normal user. They are essentially the same, with the exception that a superuser can create/edit/delete user accounts.

Once you visit the management page (the folder that you uploaded earlier) you have the option to log in, for your first visit please log in using the following:

* Username: admin
* Password: basicpassword

This is a superuser account and will let you set up your first set of users. It is also highly recommended that you change the password to this account to something more secure.

_If you visit the management page as a normal user you will only have the option to change your password_

## Protecting a page
1. Any pages you wish to protect must have the extension .php, if you have a .htm or .html please change this to .php, this will not affect the contents of your page.
1. Add the following code to the very top of the page, before any text in the file:

`<?php`
`session_start();`

`if (!isset($_SESSION['loggedin']) || $_SESSION['loggedin'] != true) {`
  `echo 'You must log in to view this page';`
  `exit();`
`}`
`?>`

_If you are creating a new page you can use the included file 'secured_page.php' as a template_

## Integration with your website
You can place a link to the logout page anywhere on your site, point it to:
`path/to/managementfolder/logout.php`

You can easily change the look of the management pages to be in keeping with your website by altering the contents of header.php and footer.php, these pages are included in all of the management pages so anything you add to these files will be reflected across all of the management pages.

You can also display the username and/or user type of the active user by including the following within your html:

Username:
`<?php echo $_SESSION['username'];?>`

User type:
`<?php echo $_SESSION['usertype'];?>`
