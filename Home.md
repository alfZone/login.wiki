Welcome to the login wiki!

Setup Google Login

# Copy Files

# classes Users and Authentication

The two class Users and Authentication should be copy to your web site. The namespace and use path should also be redefine acording to your foldes.

`namespace classes\chat;`

`use classes\db\LayerDB;`

The User and Authentication classes may already exist in your project. Be careful if you decide to change them. Make a backup of that first.

**a.** The Users class must have a mysql statement to display a list of valid users for the site

"listOfUsers" => 'SELECT id, name FROM tableUsers WHERE block=0 order by name'

If name is't the name of the field for users name mask as name for more compatability

for exemple:

"listOfUsers" => 'SELECT id, nameOfUser as name FROM tableUsers WHERE block=0 order by nameOfUser '

# ControllerUser.php
 
# Valida.js

Valida means validation in Portuguese. In the javasecrip file we have 4 functions:

* `const verificaAutentica = async ()` - checks if a user is logged into the system. If it fails, send it to the "error.html" page.
* `const renderAutentica= async ()` - checks if a user is logged into the system. If it's the photo and the name of the update. If it fails, send it to the "error.html" page.
* `function logout()` - Perform a logout of the system and send to the page "notlogged.html".
* `function signOut()` - Perform a logout from google authetication. 








