### TodoList - can be found here http://todolistme.net/
Our competitor’s site has a load time of less than 4 seconds which compares badly to our load time of 1.6 seconds with a performance score of 64 and a best practices score of 62 out of 100. The site is not responsive and therefore not mobile friendly.

There are many critical things that could be done to increase performance of this site:
* Viewport meta tag should be added to define scaling.
* Content is not sized correctly for the viewport.
* Html element should include a language attribute.
* Text based responses should be served with compression (gzip)
* This site loads partially as has to wait for things like the background image of texture.png which takes 594ms to download and is of 129kb. A better image here would be to use a smaller background image of a few pixels wide and use css to repeat it along the page.
* The total external resource count reached 23 which is higher than the recommended of 20. 
* There are 16 individual images being used on the page. Use css image sprites will greatly decrease the total external resources that need to be loaded. Or use svgs which will help performance even further and will cut down on http requests.
* Many inline styles are found - external stylesheets should be used. All css would be minified and in one css file. At the moment there are a total of 3 css files
* All JavaScripts should be in external js files and not inline. All js files should be collected into a single minified include file and minimized. There are a total of 9 js files being loaded which could easily be reduced to 1. This file should then be included at the bottom of the page to avoid blocking the page load. Also scripts dynamically injected via document.write() should be avoided as can delay page load by tens of seconds.
* Advertisements are taking a long time to finish downloading sometimes 12 seconds. Decision should be made as to if they are necessary or if they could be replaced with quicker downloading advertisements such as text based ones.
* Adding labels to forms elements will help improve best practices and help screen readers.
