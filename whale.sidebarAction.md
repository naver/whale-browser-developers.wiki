## Manifest 
We distinguish a sidebar extension from ordinary extension by existence of the `sidebar_action` property in the manifest file. 
```javascript
{
  ...
  "sidebar_action": {
    "default_icon": {                      // required 
      "16": "images/icon16.png",
      "48": "images/icon48.png",
      "128": "images/icon128.png"
    },
    "default_page": "popup.html",          // required
    "default_title": "Sidebar Extension",   // optional; shown in tooltip
    "use_navigation_bar": true,      // optional; true is default
    "mobile_user_agent": true        // [NOT IMPLEMENTED YET] optional; true is default
  }
  ... 
}
```

* `default_icon` is the icon to launch the sidebar extension. 

![854ab8a52ad9.PNG](https://github.com/naver/whale-developers/blob/master/docs/34650d96-080e-11e7-815c-854ab8a52ad9.png)

* `default_page` is the local resource path to the initial page of the extension.
* `default_title` is the string shown as the tool tip.

![f0d550f01d6e.png](https://github.com/naver/whale-developers/blob/master/docs/fec442d6-080f-11e7-9a1c-f0d550f01d6e.png)

* `use_navigation_bar` is the flag whether the navigation bar is turned on or off, default is true. When you are not using the navigation bar, you must be aware of that your extension page may be navigated to other websites from drag events. To avoid this matter, please refer to [How to avoid my extension from changing urls.](https://github.com/naver/whale-developers/wiki/How-to-avoid-my-extension-from-changing-urls)

![4afddeff04f8.png](https://github.com/naver/whale-developers/blob/master/docs/253a55b2-0fc8-11e7-9b7d-4afddeff04f8.png)

* `mobile_user_agent` is weather the extension panel provides mobile or desktop user agent, default is true
if set true the UA will be 
```
Mozilla/5.0 (Linux; Android 5.0; Nexus 5 Build/WHALE) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/52.0.2743.116 Whale/0.7.31.0 Mobile Safari/537.36 sidebar
```
otherwise
```
Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/52.0.2743.116 Whale/0.7.30.0 Safari/537.36 sidebar
```
versions numbers may vary.

## types
### [ColorArray](https://developer.chrome.com/extensions/browserAction#type-ColorArray)
### [ImageDataType](https://developer.chrome.com/extensions/pageAction#type-ImageDataType) 


## methods
### **show**
```javascript
whale.sidebarAction.show(integer windowId, object details, function callback); 
```
* Opens the sidebar and gives focus to extension panel. If sidebar is already opened, give focus to extension panel.
* Parameters
  - integer **windowId** (optional) - id of the targeted window. If not defined, targets current window.
  - object **details** (optional) - 
    - string **url** (optional) - url to load in extension panel, if not defined loads the default page
    - boolean **reload** (optional) - when the requested url and current url is identical, reload extension if set to true, default is false
  - function **callback** (optional) - callback parameter should be a function that looks like this:
  ```javascript
  function (integer windowId) {
  }
  ```

### **hide**
```javascript
whale.sidebarAction.hide(integer windowId, function callback);
```
* Closes sidebar (if only the focus is on the current extension panel).
* Parameters
  - integer **windowId** (optional) - id of the targeted window. If not defined, targets current window.
  - function **callback** (optional) - callback parameter should be a function that looks like this:
  ```javascript
  function (integer windowId) {
  }
  ```

### **setTitle**
```javascript
whale.sidebarAction.setTitle(object details);
```
* Sets the title of the sidebar action. This is displayed in a tooltip over the sidebar action. This affects all the other windows at the same time.
* Parameters
  - object **details**
    - string **title**

### **getTitle**
```javascript
whale.sidebarAction.getTitle(function callback);
```
* Retrieves the title of the sidebar action. 
  - function **callback** - callback parameter should be a function that looks like this:
  ```javascript
  function (String result) { ...  }
  ```

### **setIcon**
```javascript
whale.sidebarAction.setIcon(object details);
```
* Sets the icon of the sidebar action. This affects all the other windows at the same time.
* Parameters
  - object **details** 
    - ImageDataType **icon**

### **setPage**
```javascript
whale.sidebarAction.setPage(object details); 
```
* Sets the resource path to be opened in sidebar when the user clicks on the sidebar icon.
* Parameters
  - object **details**
    - string **page** - The resource path of the html file. If set to the empty string (''), no sidebar is shown.


### **getPage**
```javascript
whale.sidebarAction.getPage(function callback); 
```
* Retrieves the resource path of the html document.
* Parameters
  - function **callback** - callback parameter should be a function that looks like this:
  ```javascript
  function (string result) {
  }
```

###  **setBadgeText**
```javascript
whale.sidebarAction.setBadgeText(object details);
```
* Sets the badge text for the sidebar action. The badge is displayed on top of the icon. This affects all the other windows at the same time.
* Parameters
  - object **details** 
    - string **text**

### **getBadgeText**
```javascript
whale.sidebarAction.getBadgeText(function callback);
```
* Retrieves the badge text of the sidebar action. 
* Parameters
  - function **callback** - callback parameter should be a function that looks like this:
  ```javascript
  function (String result) { ...  }
  ```

###  **setBadgeBackgroundColor**
```javascript
whale.sidebarAction.setBadgeBackgroundColor(object details);
```
* Sets the background color for the badge. This affects all the other windows at the same time.
* Parameters
  - object **details**
    - string or ColorArray **color** - An array of four integers in the range [0,255] that make up the RGBA color of the badge. For example, opaque red is [255, 0, 0, 255]. Can also be a string with a CSS value, with opaque red being #FF0000 or #F00.

###  **getBadgeBackgroundColor**
```javascript
whale.sidebarAction.getBadgeBackgroundColor(function callback);
```
* Retrieves the background color of the badge.
* Parameters
  - function **callback** - callback parameter should be a function that looks like this:
  ```javascript
  function (ColorArray result) { ...  } // array of integers
  ```

## events
###  onClicked
```javascript
whale.sidebarAction.onClicked.addListener(function callback);
```
* Fired when a browser action icon is clicked.
* Parameters
  - function **callback** - callback parameter should be a function that looks like this:
  ```javascript
  function (object result) { 
     // result.windowId
     // result.opened - true / false whether sidebar is opened or closed
  } 
  ```

