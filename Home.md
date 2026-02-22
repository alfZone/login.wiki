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

update the paths in /js/code/config.js

```js
get urlRenderAutentication() {
      return  this.url + "/public/autenticacao/getAutentication";
    }

    get urlLogout() {
      return this.url + "/public/autenticacao/logout";
    }

    get urlLogin() {
      return this.url + "/public/admin/login";
    }
```


