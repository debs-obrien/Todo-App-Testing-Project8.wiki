Our site straight away loads all content and has a performance of 95, accessibility of 94 and best practices of 77 out of 100.

Improvements however can be made:
* Viewport meta tag should be included to define scaling
* Content is not sized correctly for the viewport.
* Html element should include a language attribute.
* Text based responses should be served with compression (gzip)
* A total of 8 javascript files are being called and 2 css files, these could be reduced to one each and then minified for faster load time.

Before going to production:
Use Gulp to concatenate all JavaScripts and minify them to cut down on http requests and load time.
