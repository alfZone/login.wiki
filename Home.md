# **Welcome to the Login Google wiki!**

# Concept

The following image depicts a conceptual model for Google authentication. When a client submits an email and password, the authentication process is forwarded to Google's OAuth 2.0 system to confirm whether the email and password correspond to a registered user. If successful, a token is generated for the web application, which must have been previously registered. Subsequently, the token and the email are transmitted to the server by Google's OAuth 2.0 system. Initially, on the server side, the token undergoes validation, followed by a check of the email's existence in the database. If everything checks out, a session variable is established, and the user is redirected from the login page to the authenticated page. Conversely, if the login credentials are invalid, a "no permission" page is presented.


![autenticação Google](https://github.com/alfZone/login/assets/47450247/eb33b3a8-bda4-44a8-bd67-69bae23eb19a)


# Copy Files


The necessary files are located inside the `src ` (source) folder. There is a simple login template with a minimal number of files and a version adapted to my framework. In this section, I will explain each of the required files.

## index.html

The `index.html` file is an example of a login page. It includes a JavaScript script from Google, `https://accounts.google.com/gsi/client`, which is necessary for Google login.

Additionally, 2 divs for configure your app identity by following the instructions provided at [Google Identity Services documentation](https://developers.google.com/identity/gsi/web/guides/display-button?hl=pt-br).

```
<div id="g_id_onload"
        data-client_id="YOUR_GOOGLE_CLIENT_ID"
        data-login_uri="https://your.domain/your_login_endpoint"
        data-auto_prompt="false">
    </div>
    <div class="g_id_signin"
        data-type="standard"
        data-size="large"
        data-theme="outline"
        data-text="sign_in_with"
        data-shape="rectangular"
        data-logo_alignment="left">
    </div>
```

The `YOUR_GOOGLE_CLIENT_ID` is the ID provided by Google. It is used as the endpoint to validate the email and token returned from Google's verification process.

The second div contains the button configuration.

## config.php

The `config.php` file is a configuration file that defines paths, Google ID, and database access credentials.

```
//Paths for files.  CAMINHO is the portuguese word for PATH
define("_CAMINHO_TEMPLATE", "...");
define("_CAMINHO_TEMPLATE_ADMIN", "../templates/AdminLTE/");
define("_CAMINHO_CLASSES", "../classes/");
define("_CAMINHO_ADMIN", "../admin/");
define("_CAMINHO_IMAGENS", "...");

define("_CAMINHO_LOGIN", "/public/admin/login");
define("_CAMINHO_BACKEND", "/public/admin/in");


define("_AUTORES", 'alf');
define("_METAKEYS", 'Login Google');
define("_SERVER", 'localhost');
define("_SITE", 'Login Google');
define("_DOMINIO", '....');

//Database credentiails
define("_GOOGLEID", 'YOUR_GOOGLE_CLIENT_ID');

//Database credentiails
define("_BDUSER", 'BDUSER');
define("_BDPASS", 'PASSBD');
define("_BD", 'BDNAME');
```

## config.js

In the `/js/code/` folder, there are two important files: `config.js` and `loginGoogle.js`.
`config.js` is a configuration file that provides paths for JavaScript redirection to the API.

```
class config {


  constructor() {}

  get url() {
    return window.location.protocol + "//" + window.location.host + "/";
  }

  get urlRenderAutentication() {
    return this.url + "/public/autenticacao/getAutentication";
  }

  get urlLogout() {
    return this.url + "/public/autenticacao/logout";
  }

  get urlLogin() {
    return this.url + "/public/admin/login";
  }
}
```

Three main paths:
* `urlRenderAuthentication()` - The path for the validation endpoint.
* `urlLogout()` - The path for logging out of the session.
* `urlLogin()` - The path for the login page.





## loginGoogle.js

`loginGoogle` is a class that provides three methods to be included on pages for specific purposes:

* `renderAutentica()` - Retrieves user authentication information to render on a page, displaying the user's name and photo (#name and #photo). If there is no authenticated user, the script redirects to the login page.
* `verificaAutentica()` - Verifies if a user is authenticated; if not, redirects to the login page. This is useful for pages that only allow registered users.
`logout()` - Performs a system logout, destroying the session variables.

At the end of the script, an instance of the class is created and the user authentication rendering is executed.



```
class loginGoogle {
    

  constructor() {
    this.c=new config();
  }
  
  
//render the authenticated user information
  async renderAutentica(){

    //console.log("ver");
    const response = await fetch(this.c.urlRenderAutentication)
    const lv = await response.json()
    for (const v of lv) {
      if (v.user!== null){
         document.getElementById("photo").setAttribute("src", v.foto)
         document.getElementById("name").innerHTML =v.nome
      }else{
        window.location.href = this.c.urlLogin;
      }
      
    }
   
  }

  //check if there is an authenticated user
  async verificaAutentica(){

    const response = await fetch(this.c.urlRenderAutentication)
    const lv = await response.json()
    for (const v of lv) {
      if (v.user!== null){
        //dfdsfdsfsdf
      }else{
        window.location.href = this.c.urlLogin;
      }
      
    }
   
  }
  
    async logout(){

      const response = await fetch(this.c.urlLogout);
      window.location.href = this.c.urlLogin;
   
  }
  
}

window.onload = function() {
  var lg = new loginGoogle();
  
  //lg.verificaAutentica();
  lg.renderAutentica();
}

```

## Internal Model

The following image shows how routes, controllers, and classes work together to provide authentication management.

The API for authentication management is defined in the router.php file. The ControllerLoginGoogle.php controller is invoked from the API endpoints and uses classes to manage sessions and the database.

The Authentication.php manages session variables to store user information.
Users.php accesses the Users table in the database.

![routes_controller_class_login drawio](https://github.com/alfZone/login/assets/47450247/47f8e29b-809e-4fa1-bd48-5b194e526332)

## classes Users and Authentication

The two class Users and Authentication should be copy to your web site. The namespace and use path should also be redefine acording to your foldes.

`namespace classes\db;`

`use classes\db\LayerDB;`

The User and Authentication classes may already exist in your project. Be careful if you decide to change them. Make a backup of that first.

**a.** The Users class must have a mysql statement to display a list of valid users for the site

"loginGoogle" => 'SELECT `id`, `email`, `name`, `type`  FROM `authUser` WHERE `email`=:email and active=1'

If name isn't the name of the field for the user's name, mask it as name for better compatibility.

for exemple:

"loginGoogle" => 'SELECT id, nameOfUser as name FROM tableUsers WHERE block=0 order by nameOfUser '

**b.** The Authentication class can be modified if you want to change the number of session variables.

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



# index.html OLDOLDODL

The logged page must have two HTML elements to recebe user photo and name.

 `<img src="https://www.esmonserrate.org/images/user.png" alt="AdminLTE Logo" id="photo" class="brand-image img-circle elevation-3" style="opacity: .8">`

 `<span class="brand-text font-weight-light" ><small id="name">Administração</small></span>`


And need also a call to the script for update the elements

`<script src="/js/code/valida.js"></script>`

  `<script>`
    `renderAutentica();`
  `</script>`


