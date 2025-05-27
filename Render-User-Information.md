If you want to change the logged-in user information at the top of the site, you need to add the following code on every page where you want this to happen:

```php
<script src="/js/loginGoogle.js"></script>
    <script>
      lg = new loginGoogle();
      lg.renderAutentica();
    </script>
```

At the top of the page, you also need to include two HTML elements with the following IDs for the user’s name and profile photo:

```html
<span id="player-name"><a href="/pb/User/settings/info" **id="name**">alfZinhoddd</a></span>
      <a href="/logout" title="Sair"><span id="x-icon" class="inline-b player-nav-i"></span></a>
      <span><img src="/alf/bi/image/user.png" class="rounded-circle" **id="photo"** style="width: 35px" title="foto" /></span>
```