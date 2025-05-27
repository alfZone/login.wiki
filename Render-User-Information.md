If you want to change the logged-in user information at the top of the site, you need to add the following code on every page where you want this to happen:

```html
<script src="/js/loginGoogle.js"></script>
    <script>
      lg = new loginGoogle();
      lg.renderAutentica();
    </script>
```

At the top of the page, you also need to include two HTML elements with the following IDs for the user’s name and profile photo:

```html
      <span id="player-name"><a href="/pb/User/settings/info" id="name">NAME</a></span>
      <span><img src="/image/user.png" class="rounded-circle" id="photo" style="width: 35px" title="foto" /></span>
```