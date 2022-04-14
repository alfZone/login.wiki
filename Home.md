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
 
The controllerUser must be added to the site controllers. The controller has several methods to perform various operations. We explain only the two indispensable for this purpose

* `getAutentication()` - Read session variables to get loggod user credentials on system
* `logout()` - Destroy session variables to remove authetication

# Valida.js

A js file (chat.js) must be added to /js/code folder to provide funcions to do all the task needed tor the system. Valida means validation in Portuguese. In the javasecrip file we have 4 functions:

* `const verificaAutentica = async ()` - checks if a user is logged into the system. If it fails, send it to the "error.html" page.
* `const renderAutentica= async ()` - checks if a user is logged into the system. If it's the photo and the name of the update. If it fails, send it to the "error.html" page.
* `function logout()` - Perform a logout of the system and send to the page "notlogged.html".
* `function signOut()` - Perform a logout from google authetication. 

# Routes

4 new routes musk be add to route.php file

`//Autenticação`

`Route::get(['set' => '/autenticacao/getAutentication', 'as' => 'users.getAutentication'], 'ControllerUser@getAutentication');`

`Route::get(['set' => '/autenticacao/logout', 'as' => 'users.logout'], 'ControllerUser@logout');`

`Route::get('/validacaoLogin', function(){  require _CAMINHO_ADMIN. "valida.php";});`

`Route::post('/validacaoLogin', function(){  require _CAMINHO_ADMIN. "valida.php";});`


# Login.html

# index.html

The logged page must have two HTML elements to recebe user photo and name.

 `<img src="https://www.esmonserrate.org/images/user.png" alt="AdminLTE Logo" id="photo" class="brand-image img-circle elevation-3" style="opacity: .8">`

 `<span class="brand-text font-weight-light" ><small id="name">Administração</small></span>`


And need also a call to the script for update the elements

`<script src="/js/code/valida.js"></script>`

  `<script>`
    `renderAutentica();`
  `</script>`



