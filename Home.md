# Additional Features
### Source Link:
* **Blog - _The Bloom of Youth_ [_<1>_](http://kuangqi.me/tricks/hexo-banner-auto-switcher/) [_<2>_](http://kuangqi.me/tricks/enable-table-of-contents-on-hexo/)**
* **Blog - _Zespia_ [_<7>_](https://zespia.tw/)**
## 1. Switch Banner Image
```js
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
```
* Save the code to **../layout/_partial/switch-banner.ejs**
* Place pictures in **../source/css/images/** (_Suggestion: <300 KB each photo_)
* Add `banner_count: x` (actual number of images) to **_config.yml** of the theme
* Add `<%- partial('switch-banner') %>` to **../layout/_partial/header.ejs**
* Delete `url(banner-url)` of banner background property (_line 39_) in **../source/css/_partial/header.styl**
## 2. Table of Contents
```ejs
<% if (!index && post.toc){ %>
    <div id="toc" class="toc-article">
        <strong class="toc-title">Contents</strong>
        <%- toc(post.content) %>
    </div>
<% } %>
```
* Insert the code before `<%- post.content %>` (_line 22_) into **..\layout\_partial\article.ejs**
* Add a style of the talbe in **..\source\css\_partial\article.styl**
```css     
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
```
* Don't forget to add `toc: true` to the [front-matter](https://hexo.io/docs/front-matter.html) if you want to set table of contents to the post you writing!

## 3. Google APIs Replacement for Mainland China
* mirrors.tuna.tsinghua.edu.cn/adobe-fonts/source-code-pro/source-code-pro.css
* cdn.bootcss.com/jquery/2.0.3/jquery.min.js

## 4. Comment Service
For PRC or ROK users, [LiveRe](https://livere.com/) is a good choice to replace the default comment hosting service -
 [Disqus](https://disqus.com/).

## 5. Optional Social Networking for Share-box
```js
// LinkedIn
<a href="https://www.linkedin.com/shareArticle?url=' + encodedUrl + '" class="article-share-linkedin" target="_blank" title="LinkedIn"></a>
// Tencent
<a href="http://connect.qq.com/widget/shareqq/index.html?url=' + encodedUrl + '" class="article-share-qq" target="_blank" title="QQ - TIM"></a>
<a href="http://sns.qzone.qq.com/cgi-bin/qzshare/cgi_qzshare_onekey?url=' + encodedUrl + '" class="article-share-qq" target="_blank" title="Qzone"></a>
// QR Code
<a href="http://qr.liantu.com/api.php?text=' + encodedUrl + '" class="article-share-nowechat" target="_blank" title="QRcode"></a>
// Weibo
<a href="http://service.weibo.com/share/share.php?url=' + encodedUrl + '" class="article-share-weibo" target="_blank" title="Weibo"></a>
// Renren
<a href="http://share.renren.com/share/buttonshare.do?link=' + encodedUrl + '" class="article-share-renren" target="_blank" title="Renren"></a>
```
You can find style and color scheme for share-box here: [Hexo-theme-paperbox](https://github.com/sun11/hexo-theme-paperbox/blob/master/source/css/_partial/article.styl) (_line 360 - 444_)

## 6. Date Format
* In **..\layout\_partial\archive-post.ejs** (_line 4_)
  * `date_format: 'MMM D'` e.g. **`Dec 25`** (_*Default_)
  * `date_format: 'MM-DD'` e.g. **`12-25`** (_*Suggestion_)
* **..\layout\_widget\archive.ejs** (_line 5_)
  * `<%- list_archives({show_count: theme.show_count, type: theme.archive_type}) %>` (_*Default_)
  * `<%- list_archives({format: 'YYYY-MM'}) %>` (_*Suggestion_)
* [More details](https://www.npmjs.com/package/dateformat)

## 7. Logo
Insert a logo image
```css
/* Example */
#logo-wrap 
    width: 50px
    height: 50px
    position: absolute
    top: 50%
    left: 50%
    margin-top: -25px
    margin-left: -25px

#logo
    text-indent: 100%
    white-space: nowrap
    overflow: hidden
    width: 50px
    height: 50px
    display: block
    background-repeat: no-repeat
    -webkit-background-size: 50px
    -moz-background-size: 50px
    background-size: 50px
    background-image: url(images/yourlogo.png)
    background-image: url(images/yourlogo.svg),none
    -webkit-background-size: 50px
    -moz-background-size: 50px
    background-size: 50px
```
You may comment out `<h2 id="subtitle-wrap">...</h2>` attribute for conflictless.