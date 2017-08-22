Katana documentation:
=====================

## Refrences

### Active Tab
Returns back the active tab's body as an jquery object
#### Example:
```javascript
katana.$activetab;
```
## Client Server Communication "katana.templateAPI Object"

### Opening App or "Tab"
Returns back the active tab's body as an jquery object
#### Example:
##### Javascript
```javascript
katana.templateAPI.load( url "some url that returns html", jsUrls "as string seperated by ","" );
```
or
##### HTML
```html
<div katana-click="katana.templateAPI.load" url="some_html_location" jsUrls="list of js file urls to add on open"></div>
```

### Opening subApp or "Page within a tab
Creates a page within a tab.
#### Example:
##### Javascript
```javascript
katana.templateAPI.subAppLoad( url "some url that returns html" );
```
or
##### HTML
```html
<div katana-click="katana.templateAPI.subAppLoad" url="some_html_location"></div>
```

### Post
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
### Trigger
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