## Google APIs Replacement for Mainland China
https://mirrors.tuna.tsinghua.edu.cn/adobe-fonts/source-code-pro/source-code-pro.css
https://cdn.bootcss.com/jquery/2.0.3/jquery.min.js

## Comment Feature
For PRC or ROK user, [LiveRe](https://livere.com/) is a good choice to replace Default comment hosting service.

# Additional Features for the Theme
### Source Link: _[*1](http://kuangqi.me/tricks/hexo-banner-auto-switcher/) [*2](http://kuangqi.me/tricks/enable-table-of-contents-on-hexo/)_
## 1. Switch Banner Image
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
* Place pictures in **../source/css/images/** (_Suggestion: <300 KB each photo_)
* Add `banner_count: x` (actual number of images) to **_config.yml** of the theme
* Add `<%- partial('switch-banner') %>` to **../layout/_partial/header.ejs**
* Delete `url(banner-url)` of banner background property (_line 39_) in **../source/css/_partial/header.styl**
## 2. Table of Contents
    <% if (!index && post.toc){ %>
      <div id="toc" class="toc-article">
        <strong class="toc-title">Contents</strong>
          <%- toc(post.content) %>
      </div>
    <% } %>
* Insert the code before `<%- post.content %>` (_line 22_) into **..\layout\_partial\article.ejs**
* Add a style of the talbe in **..\source\css\_partial\article.styl**
       
      /* Example */
      .toc-article
         background #eee
         border 1px solid #fff
         border-radius 1px
         margin 1.5em 0 0.3em 1.5em
         padding 1.6em 1em 0 1em
         max-width 28%
       .toc-title
         font-size 120%
       #toc
         line-height 1em
         font-size 0.9em
         float right
         .toc
           padding 0
           margin 1em
           line-height 1.8em
           li
             list-style-type none
         .toc-child 
           margin-left 1em
* Don't forget add `toc: true` to the [front-matter](https://hexo.io/docs/front-matter.html) if you want to set table of contents to the post you writing!
