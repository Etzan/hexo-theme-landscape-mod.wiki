Some Additional Features for the theme.
## Switch Banner Image - _[Source Link](http://kuangqi.me/tricks/hexo-banner-auto-switcher/)_
    <script> 
        <% if (theme.switch_banner){ %>
        var d = new Date();
        var m = d.getMinutes();
        var num = Math.ceil((m + 1) / (60 / <%- theme.banner_count %>));
        document.getElementById("banner").style.backgroundImage = "url(/css/images/banner" + num + ".jpg)";
        <% } else { %>
        document.getElementById("banner").style.backgroundImage = "url(/css/images/banner.jpg)";
        <% } %>
    </script>
* Save the code to **../layout/_partial/switch-banner.ejs**
* Place your banner images in **../source/css/images/** (_Suggestion: <300 KB each one_)
* Add `banner_count: x` (actual number of images) to **_config.yml** of the theme
* Add `<%- partial('switch-banner') %>` to **../layout/_partial/header.ejs**
* Delete `url(banner-url)` of banner background property (_line 39_) in **../source/css/_partial/header.styl**
## Article Directory