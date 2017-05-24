A sidebar application can be either one of the following types by where the resources are located;
### Client side applications
- Resources (html, js, css, images) are available in the extension package
- Ajax calls may be used to fetch data from the server
- `manifest.json` sample;
```javascript
{
  ...
  "sidebar_action": {
    "default_icon": {                      
      "16": "images/icon16.png"
    },
    "default_page": "index.html",          
    "default_title": "Client side application"
  }
  ...
}
```
- Typical example of client side application is the widget panel in Whale browser sidebar, all of the UI resources are located in the browser package and some widgets fetch data from the server (e.g. exchange rate) and updates the UI.
- In this case, the local scripts have privilege to use the [extension APIs](https://developer.chrome.com/extensions/manifest).

![](https://github.com/naver/whale-developers/blob/master/docs/NCapture004.PNG?raw=true)

### Server side application
- If you are running a mobile web service, you may want to reuse it and build a package as a sidebar extension.
- The advantage of wrapping your mobile web as a sidebar extension, rather just using your mobile web site as a web panel, is that you can inject all the powerful extension APIs in your mobile service.
- However, you still need a index page to initiate your sidebar extension and the `manifest.json` should look like following;
```javascript
{
  ...
  "sidebar_action": {
    "default_icon": {                      
      "16": "images/icon16.png"
    },
    "default_page": "index.html",          
    "default_title": "Client side application",
    "use_navigation_bar": true,
    "mobile_user_agent": true
  }
  ...
}
```
- Your `index.html` may look like this which redirects your extension to your website;
```
<html>
<head>
  <meta http-equiv="refresh" content="0;URL='https://m.naver.com'">
</head>
<body>
</body
</html>
```
- Or else you can also create a js file to replace the index page, if you do not want to create history.
index.html
```
<html>
<head>
  <script src="index.js"></script>
</head>
<body>
</body
</html>
```
index.js
```
location.replace('https://m.naver.com');
```

- You can control 
- Typical example of server side application is the [Sidebar - Music Player](https://store.whale.naver.com/detail/fgjhgmbkbffhjogahkckmbfhnjpaiaed). The player resources are loaded from the web, and some extra UI are injected using [content scripts](https://developer.chrome.com/extensions/content_scripts).
![](https://github.com/naver/whale-developers/blob/master/docs/NCapture005.PNG?raw=true)

You can also toggle you application client side pages and server side pages