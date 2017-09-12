
Warrior UI Documentation:
========================

## Refrences

### Active Tab
Returns back the active tab's body as an jquery object
#### Example:
```javascript
katana.$activeTab;
```
## Method Calling / Event Handling

### katana-click
"katana-click" handles all click events, all you need to do is provide the attribute "katana-click" and a method name. katana click calls the method and returns to the method the attached div element as the "this" argument
#### Example:
```html
<div katana-click="katana.templateAPI.load"></div>
```
### katana-change
"katana-change" handles all input feild keyup events, all you need to do is provide the attribute "katana-change" and a method name. katana change calls the method and returns to the method the attached div element as the "this" argument
#### Example:
```html
<input type="text" katana-change="katana.templateAPI.load">
```
### auto-init
"auto-init" will call a method by name when a tab or page is opened. "auto-init" returns the element attached to it as the "this" argument to the method called.
#### Example:
```html
<div auto-init="settings.emailSettings"></div>
```
### refreshAutoInit
calls all auto-init methods in a given div container
#### Example:
```javascript
katana.refreshAutoInit( divContainer )
```
### tabAdded
an event you can listen to that gets triggered after a tab is added. it can be used on katana.$view
#### Example:
```javascript
katana.$view.on('tabAdded', function(){
  var newTab = katana.$activeTab;
});
```
### subAppAdded
an event you can listen to that gets triggered after a page withen a tab is added. it can be used on katana.$view
#### Example:
```javascript
katana.$view.on('subAppAdded', function(){
  var newTab = katana.$activeTab;
});
```
## HTML template Inserts

### csrf-container
If you include a csrf-container with a csrf_token for django, django and katana api will automaticly handle your csrf.
#### Example:
```html
<div class="csrf-container">{% csrf_token %}</div>
```
### tool-bar
If you include a tool-bar class div in youre html it will be moved outside page-content-inner under page-content automaticly.
#### Example:
```html
<div class="tool-bar"></div>
```
### limited-styles-true
If you include a limited-styles-true class div in youre html your app/page will load with minimal styling.
#### Example:
```html
<div class="limited-styles-true"></div>
```
### Translator
include the code in the example to include a translator file, this file would be used to include tool-tips, and a readable name for input feilds. The JSON Structure is also in the example. place the json file you create directly under your static folder such as "appName/static/appName/translation.json". For this to work your html input feilds must have a key attribute.
#### Example:
##### HTML
```html
<div class="translator" url="{% load staticfiles %} {% static 'appName/translations.json'  %}"></div>
```
##### JSON File
```javascript
{
  "data": [
    {
      "key": "key value",
      "toolTip": "info",
      "translateTo": "label name( readablename )"
    },
    {
      "key": "key value",
      "toolTip": "info",
      "translateTo": "label name( readablename )"
    }
  ]
}
```

## Client Server Communication "katana.templateAPI Object"

### Opening App or "Tab"
Returns back the active tab's body as an jquery object
#### Example:
##### Javascript
```javascript
katana.templateAPI.load( url, jsUrls "as string seperated by a comma" , limitedStyles, tabTitle, callBack "returns container to the function" );
```
or
##### HTML
```html
<div katana-click="katana.templateAPI.load" url="some_html_location" jsUrls="list of js file urls to add on open"></div>
```

### Opening subApp or "Page" within a tab
Creates a page within a tab.
#### Example:
##### Javascript
```javascript
katana.templateAPI.subAppLoad( url, limitedStyles, callBack "returns container to the function" );
```
or
##### HTML
```html
<div katana-click="katana.templateAPI.subAppLoad" url="some_html_location"></div>
```

### post( url, csrf, toSend, callBack )
Makes a ajax Post to the server and handles csrf each defined variable is optional and if html is set up correctly will be handled automaticly.
#### Example:
##### Javascript
```javascript
katana.templateAPI.post( url, csrf, toSend "data to send", callBack );
```
or
##### HTML
```html
<div katana-click="katana.templateAPI.post" post-url="some_url_to_post_to">
	<input type="text" name="some_name" value="some_value" placeholder="will be serilized automaticly">
	<div class="csrf-container">{% csrf_token %}</div>
</div>
```
### trigger( url, callback )
Calls a method on the server.
#### Example:
##### Javascript
```javascript
katana.templateAPI.trigger( url, callback );
```
or
##### HTML
```html
<div katana-click="katana.templateAPI.trigger" trigger-url="some_url_to_hit">
```
## Popup controls "katana.popupController object"

### open( data, title, callBack )
This method creates and opens a new popup it takes two arguments title, and data. Title is a string title of the popup, and data is html to be added inside the popup.
#### Example:
```javascript
katana.popupController.open( data, title, callBack );
```
### closePopup( popup )
This method closes a given popup, if popup is not given it will close the active popup.
#### Example:
```javascript
katana.popupController.closePopup( popup );
```
### openWindow( popup )
This method opens a minimized popup.
#### Example:
```javascript
katana.popupController.openWindow( popup );
```