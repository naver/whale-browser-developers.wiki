A sidebar application can be either one of the following types by where the resources are located;
* Client side applications
  - Resources (html, js, css, images) are available in the extension package
  - Ajax calls may be used to work with the server
  - manifest.json sample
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


* Server side application: 
  - loads resources from remote servers



You can also toggle you application client side pages and server side pages