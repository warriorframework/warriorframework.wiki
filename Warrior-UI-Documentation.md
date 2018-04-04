
Warrior UI Documentation:
========================

## Refrences

### Active Tab
Returns back the active tab's body as an jquery object
#### Example:
```javascript
katana.$activeTab;
```

### View
Returns back a div containing all dom elements in body as an jquery object
#### Example:
```javascript
katana.$view;
```
## Method Calling / Event Handling

### katana-click
"katana-click" handles all click events, all you need to do is provide the attribute "katana-click" and a method name. katana click calls the method and returns to the method the attached div element as the "this" argument
#### Example:
```html
<div katana-click="katana.templateAPI.load"></div>
```
### katana-rclick
"katana-rclick" handles all right click events, all you need to do is provide the attribute "katana-rclick" and a method name. katana rclick calls the method and returns to the method the attached div element as the "this" argument
#### Example:
```html
<div katana-rclick="katana.templateAPI.load"></div>
```
#### katana.rcPanel
"the rc(right click) panel is method that with the right dom structure would allow a developer to load a list in which is tied to the right click of an element"
##### Example:
```html
<div class="rc-container">
  <div katana-rclick="katana.rcPanel"></div>
  <ul class="rc-menu" style="display:none;">
    <li katana-click="someFunction">Some list item</li>
  </ul>
</div>
```
### katana-change
"katana-change" handles all input feild change events, all you need to do is provide the attribute "katana-change" and a method name. katana change calls the method and returns to the method the attached div element as the "this" argument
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
### tab-template
If you include a tab-template class div in youre html your app/page will have the text inside the div as the tab name. If you include the only class on this tab you will make it so if someone trys to open a tab with the same name while one instance is open, it will only redirect them to the currently open instance if it. (as of now special char's such as '/' or '.' cannot be part of the name or it will not work correctly must be compatible with jquery selector).
#### Example:
```html
  <div class="tab-template">GeneralSettings</div>
```
or
```html
  <div class="tab-template only">someTabName only to be in one tab</div>
```
### Translator
include the code in the example to include a translator file, this file would be used to include tool-tips, and a readable name for input feilds. The JSON Structure is also in the example. place the json file you create directly under your static folder such as "appName/static/appName/translation.json". For this to work your html input feilds must have a key attribute. This tool can also be used to add specification if a field is required.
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
      "translateTo": "label name( readablename )",
      "required" : true,
      "cssClass" : "someCssClassToAdd",
      "data" : "some data to pass to the element retreviable by .data() on the element"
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
katana.templateAPI.load( url, jsUrls "as string seperated by a comma" , limitedStyles, tabTitle, callBack "returns container to the function", options "full jquery ajax options object" );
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
katana.templateAPI.subAppLoad( url, limitedStyles, callBack "returns container to the function", options "full jquery ajax options object" );
```
or
##### HTML
```html
<div katana-click="katana.templateAPI.subAppLoad" url="some_html_location"></div>
```
### Closeing subApp or "Page" within a tab
closes a page within a tab.
#### Example:
##### Javascript
```javascript
katana.closeSubApp();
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

## Tools "Reuseable methods"

### openDialog( data, title, buttons, callback )
This method opens a dialog confimration box that runs the callback code after the user has confirmed, otherwise the callback is never called.
#### Example:
```javascript
katana.openDialog( data, title, buttons, callback );
```
### closeDialog( dialog, callback )
This method closes a dialog and calls an optinal callback.
#### Example:
```javascript
katana.openDialog( data, title, buttons, callback );
```
### toJSON()
This method returns a json that is directly convertible to xml useing the xmltodict library in python, to make this method run correctly please see implementation of the settings app.
#### Example:
```javascript
katana.toJSON();
```
### toggleActive()
toggles the active class on an element.
#### Example:
```javascript
katana.toggleActive.call(elem);
```
or
```html
<div katana-click="toggleActive"></div>
```
### toggleActiveGlobal()
toggles the active class on an element, but adds one click event on all other elements to where if you click anything the active class is removed from the elment.
#### Example:
```javascript
katana.toggleActiveGlobal.call(elem);
```
or
```html
<div katana-click="toggleActiveGlobal"></div>
```
### multiSelect( $elem, $elemToReplace )
This method finds a script template multi-select, inside of a parent div and creates a multi select drop down, you may find further examples of this in the settings app email settings.
#### Example:
```javascript
katana.multiSelect( someParentDiv, someParentDiv.find('specificInput') );
```
and
```html
<script type="text/template" id="multi-select">
  <div class="dropdown-placeholder" katana-click="katana.toggleActive"></div>
  <div class="multi-select-dropdown hidden">
    <div class="field pocket-field">
      <input type="checkbox" value="per_execution" katana-change="katana.multiSelect">
      <label>For every execution</label>
    </div>
    <div class="field pocket-field">
      <input type="checkbox" value="first_failure" katana-change="katana.multiSelect">
      <label>At first failure</label>
    </div>
    <div class="field pocket-field">
      <input type="checkbox" value="every_failure" katana-change="katana.multiSelect">
      <label>For every failure</label>
    </div>
  </div>
</script>
```
### quickAnimation( $elem, className, duration )
This method takes an jquery dom element and adds a class that may be attributed with some animation, this class will be removed once the durration "in milliseconds" times out.
#### Example:
```javascript
katana.quickAnimation( $elem, className, duration );
```
## validationAPI
The validationAPI tool is used for validating a form.
### Input field structure
in you're input field add a validation-check attribute and specify a function to run during validation init() in that function return true if it passes or run katana.validationAPI.addFlag( $inputField, responseText ) if it fails. (input field must be wrapped in a div with field class)
```html
<div class="field">
  <label>Some Field</label>
  <input validation-check="object.someFunctionToRun">
</div>
```
### katana.validationAPI.init( container )
This method should be called to initialize the validation and returns back a bool ( true if passes false if there is an error ) if container is not passed then it will check the entire tab for validation fields.
#### Example:
```javascript
if( katana.validationAPI.init( container ) ){
// Save file
}
```
### katana.validationAPI.addFlag( $inputField, responseText )
This function is to be called to add a validation flag.
```javascript
validateIP: function( $elem ){
  if(/^(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$/.test( $elem.val() ))
    return true;
  else
    katana.validationAPI.addFlag( $elem, 'invalid-ip');
}
```
### katana.validationAPI.PCV (pre-canned validations) object
This object contains functions that are generic validation checks.
#### katana.validationAPI.PCV.validateIP( $inputField )
Validates input for if Valid IP address

## fileExplorerAPI
### init()
This method can be added through html, this converts a standard text field into a custom file selector field, once the file is selected the url is returned to the input field as a text value.
#### Example:
```html
<div class="field">
  <label></label>
  <input type="text">
  <div class="file-explorer-launcher" katana-click="katana.fileExplorerAPI.init"></div>
</div>
```
## Basic precanned html classes with styles
### input feilds html format
#### Example:
```html
<div class="field">
  <label></label>
  <input type="text">
</div>
```
### two-rows
divides the page 50%/50% in two columns divs
#### Example:
```html
<div class="two-rows">
  <div></div>
	<div></div>
</div>
```
### flex-rows
divides the page into flexable columns, with min width of 300px but no max width
#### Example:
```html
<div class="flex-rows">
  <div></div>
	<div></div>
	<div></div>
</div>
```
### tool-bar > title
page title can be styled into the tool bar
#### Example:
```html
<div class="tool-bar">
	<div class="title">Profile Settings</div>
</div>
```
### to-scroll
this class can be added to any div and makes a div scrollable
#### Example:
```html
<div class="to-scroll">
</div>
```
### left
aligns text/content left
#### Example:
```html
<div class="left">
</div>
```
### center
aligns text/content center
#### Example:
```html
<div class="center">
</div>
```
### button
styles a div to look like a button
#### Example:
```html
<div class="button">Im a Button</div>
```
### relative-tool-bar
adds a small toolbar to and div if you add a div with a class title before it, the toolbar expands to fit it better.
#### Example:
```html
<div class="title"></div>
<div class="relative-tool-bar"></div>
```
### add
adds a add icon before any text
#### Example:
```html
<div class="button add"></div>
```
