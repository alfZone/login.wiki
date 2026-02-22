# Introduction

In this repository, we provide two classes for simple login (username and password) and login with Google.

# Installation

Inside the `src` folder, you will find the folders and files that need to be copied into your project.

- **Admin (optional)** – Contains an example of a `tableDB` for your project. See `tableDB` for further explanations.
- **app** – This folder contains three controllers for managing users (optional), simple login (user and password), and Google login. Copy the folder to the root directory of your project.
- **classes** – Contains three subfolders. Copy the `authentication` and `google` folders into the `classes` folder of your project. Check if these folders already exist in your site:
  - **authentication** – Classes for managing authentication and users.
  - **db (optional)** – Decrypt class.
  - **google** – Google login class.
- **images (optional)** – Some images that can be used in your project.
- **js/code** – Contains 4 files that should be copied into the `/js/code` folder of your project:
  - **Config.js** – Configuration file for login, with paths for validating login, logout, and other actions.
  - **jwt-decode.js** – Used to encrypt and decrypt the Google message containing user data.
  - **login.js** – Class for simple login.
  - **loginGoogle.js** – Class for Google login.
- **routes (optional)** – Routes to be added to your project for validation.
- **templates (optional)** – A sample login form.
- **vendor** – A set of files required for Google login.
- **config.php (optional)** – Information to be added to your `config.php` file.
- **index.html (optional)** – A sample login form.

# Configuration

## 1. Update the JavaScript Configuration

Update the paths in `/js/code/config.js`:

```js
get urlRenderAutentication() {
    return this.url + "YOUR_PATH_TO_GET_AUTHENTICATION";
}

get urlLogout() {
    return this.url + "YOUR_PATH_TO_LOGOUT";
}

get urlLogin() {
    return this.url + "YOUR_PATH_TO_LOGIN";
}
```

## 2. Configure the PHP Settings

Add the following information to your config.php file:

```php
//ID GOODLE
define("_GOOGLEID", 'YOUR_GOOGLE_CLIENT_ID');


define("_PATH_TO_LOGIN", "/public/admin/login");
define("_PATH_TO_BACKEND", "/public/admin");

```
Google Client ID Configuration
The `YOUR_GOOGLE_CLIENT_ID` must be configured in your app identity by following the instructions provided in the [Google Identity Services documentation](https://developers.google.com/identity/gsi/web/guides/display-button?hl=pt-br).

To create an account or access your credentials, use the [Google Cloud Console](https://console.cloud.google.com/apis/dashboard).


## 3. Add the Routes

Add these routes to `/routes/routes.php` and replace the placeholder paths with your preferred ones:

```php
//Authentication
Route::get('/login', function(){require _PATH_FOR_ADMIN_TEMPLATE. "login.html";});  //path for login form
Route::get('/admin', function(){require _PATH_FOR_ADMIN_TEMPLATE. "index.php";});   //path for backoffice land page

Route::get(['set' => 'PATH_FOR_LOGOUT', 'as' => 'loginGoogle.logout'], 'ControllerLoginGoogle@logout');
Route::get(['set' => 'PATH_TO_GET_AUTHENTICATION_INFORMATION', 'as' => 'LoginGoogle.getAutentication'], 'ControllerLoginGoogle@getAutentication');

Route::get(['set' => 'PATH_TO_VALIDATE_LOGIN_GOOGLE', 'as' => 'LoginGoogle.validaLogin'], 'ControllerLoginGoogle@validaLogin');
Route::post(['set' => 'PATH_TO_VALIDATE_LOGIN_GOOGLE', 'as' => 'LoginGoogle.validaLogin'], 'ControllerLoginGoogle@validaLogin');

Route::get(['set' => 'PATH_TO_VALIDATE_LOGIN_SIMPLE', 'as' => 'LoginSimples.validaLogin'], 'ControllerLoginSimples@validaLogin');
Route::post(['set' => 'PATH_TO_VALIDATE_LOGIN_SIMPLE', 'as' => 'LoginSimples.validaLogin'], 'ControllerLoginSimples@validaLogin');
```

## 4. Change form login.html

In the login form be segure that you have a form with action="PATH_TO_VALIDATE_LOGIN_SIMPLE" and method="POST" and the elements user and passw to be validate.

```html
<!-- Formulário de Login -->
        <form id="loginForm" action="PATH_TO_VALIDATE_LOGIN_SIMPLE" method="post">
          <div class="form-floating">
            <input type="email" class="form-control" id="email" name="user" placeholder="nome@exemplo.com" required />
            <label><i class="bi bi-envelope me-2"></i>Email</label>
          </div>

          <div class="form-floating">
            <input type="password" class="form-control" id="password" name="passw" placeholder="Password" required />
            <label><i class="bi bi-lock me-2"></i>Password</label>
          </div>

          <div class="links-row">
            <label class="remember-me"> <input type="checkbox" checked /> Lembrar-me </label>
            <a href="recuperar-password.html" class="forgot-password">Esqueceu a password?</a>
          </div>

          <button type="submit" class="btn-login" id="btnLogin">
            <span class="spinner" id="loginSpinner"></span>
            <span>Entrar</span>
          </button>
        </form>

```
