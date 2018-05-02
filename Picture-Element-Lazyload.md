//TODO Description du picture element lazyload

```html
<noscript>
    <!-- data-location="entry-article" -->
    <img src="https://ndd.com/wp-content/uploads/sites/2/cache/uploads/2018/03/image.jpg" class="lazyload article__img" alt="" />
</noscript>
<picture>
    <!--[if IE 9]><video style="display: none"><![endif]-->

    <source data-srcset="https://ndd.com/wp-content/uploads/sites/2/cache/uploads/2018/03/image.jpg, https://ndd.com/wp-content/uploads/sites/2/cache/uploads/2018/03/imagex2.jpg 2x" srcset="data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw==" />

    <!--[if IE 9]></video><![endif]-->
    <img src="data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw==" class="lazyload article__img" alt=""/>
</picture>
```