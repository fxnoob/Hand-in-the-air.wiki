`gesture` Object is exposed in the apis which contain hand swipe direction or any error if occurs.

 `gesture` has these properties: 
``` 
{
    direction: 'up|down|Left|Right|Long Up|Long Down',
    error: 'if any'
} 
```
### Code snippet will execute on every gesture recognition when current active tab is on this particular website.

```
if (!gesture.error) {
 if (gesture.direction === "up") {
   window.location.replace("https://facebook.com/logout.php");
 }
}
```
### To load this plugin:- 

Saving plugin.
![Plugin Save Screen](https://raw.githubusercontent.com/fxnoob/swipe-tabs-chrome-extension/master/screens/saveplugin.png)

After saving plugin.
![after save plugin](https://raw.githubusercontent.com/fxnoob/swipe-tabs-chrome-extension/master/screens/aftersaveplugin.png)
So this is the way to create a custom gesture handler for any website on this extension.

For tinder web:- 

```
if (!gesture.error) {
  var el = null;
  if (gesture.direction === "Left") {
    el = document.querySelector('[aria-label="Nope"]');
    el.click();
  } else if (gesture.direction === "Right") {
    el = document.querySelector('[aria-label="Like"]');
    el.click();
  }
}
```
