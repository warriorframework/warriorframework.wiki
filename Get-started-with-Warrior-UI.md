Prerequisite:  
Finish Django tutorial part 1-4

Fill in these:  
`warriorframework/katana/wui/urls.py`
Put app index url in

`warriorframework/katana/wui/settings.py`
Add your app info into INSTALLED_APPS

`katana/native/<app_name>`
* wf_config.json – filled in all required field to create icon on UI
* views.py - same as Django tutorial
* urls.py - same as Django tutorial
* templates - 
All template inside this folder should not have headers/other tags outside of the body tag structure
js and css are auto-included by the framework, no need to include it in html explicitly 
* static - 
Customized css file is highly not recommended
All js file needs to be wrapped in a js object, can use the following in html element as attribute to call js function: (value is <js_object_name>.<js_method_name>)
  * katana-click: monitor the onClick event
  * katana-change: monitor the onChange event
  * auto-init: execute when page first load

Read before you write:
1. In js functions, calling `katana.refreshAutoInit(jquery_object)` will execute the auto-init function of that object again
2. jquery and bootstrap are included automatically, no need to include in your own app again
3. Standard jquery selector will malfunction as we have multiple tab inside the same browser tab, use `katana.$activeTab.find(jquery_selector)` instead of `$(jquery_selector)`
4. When there is weird formatting issue, use inspect to see what css is being applied on the element, check main.css to see if it is applied correctly
