If you want to change de user information (logged user) on the top of site um need to add this code in every page you want to change

```
<script src="/js/loginGoogle.js"></script>
    <script>
      lg = new loginGoogle();
      lg.renderAutentica();
    </script>
```

On te topo um need to include two ids for the name and the photo.

```
<span id="player-name"><a href="/pb/User/settings/info" **id="name**">alfZinhoddd</a></span>
      <a href="/logout" title="Sair"><span id="x-icon" class="inline-b player-nav-i"></span></a>
      <span><img src="/alf/bi/image/user.png" class="rounded-circle" **id="photo"** style="width: 35px" title="foto" /></span>
```