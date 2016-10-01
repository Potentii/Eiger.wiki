# dialogger

> It is a global variable that provides an access point to the dialog system.

<br>



## dialogger.subscribe(dialog)

Subscribes a new dialog into the system

You will need to subscribe all dialogs before try to use it.

***

* ***dialog*** - _Dialog_ - The dialog object

***

Before subscribing the dialog, it needs to exists on the html first:
``` html
<section data-dialog="user-picker">
</section>
```
Then just subscribe the Dialog object:
``` javascript
dialogger.subscribe(new Dialog('user-picker'));
```
<br><br>
 


## dialogger.open(dialog\_name, params)

Opens a new dialog, passing a parameter optionally

***

* ***dialog\_name*** - _string_ - The dialog's name
* ***params*** - _object_ - A serialized data that will be passed into the dialog's open listener

***
To open a new dialog:
``` javascript
dialogger.open('user-picker');
```

Opening the same dialog, but passing some parameters this time:
``` javascript
dialogger.open('user-picker', {id: 3});
```
<br><br>



## dialogger.dismiss()

Closes the current dialog
<br><br>



## dialogger.onOpen(dialog\_name, action)

Defines an action (or a group of actions) to be executed when the dialog gets opened

***

* ***dialog\_name*** - _string_ - The dialog's name
* ***action(dialog, params)*** - _fn|fn[]_ - A function (or functions) that will be called
 * ***dialog*** - _Dialog_ - The opened dialog object
 * ***params*** - _object_ - The data sent to this page

***

Assigning an action to the dialog's open event:
``` javascript
dialogger.onOpen('user-picker', function(dialog, params){
   // ...
});
```
<br><br>



## dialogger.onDismiss(dialog\_name, action)

Defines an action (or a group of actions) to be executed when the dialog gets closed

***

* ***dialog\_name*** - _string_ - The dialog's name
* ***action(dialog, params)*** - _fn|fn[]_ - A function (or functions) that will be called
 * ***dialog*** - _Dialog_ - The opened dialog object

***

Assigning an action to the dialog's dismiss event:
``` javascript
dialogger.onDismiss('user-picker', function(dialog){
   // ...
});
```
<br><br>



## dialogger.setOverlay(element\_id)

Sets the overlay container element that holds all dialogs

***

* ***element\_id*** - _string_ - The dialog container id
<br><br>
<br><br>



## dialogger.getDialogs()

Retrieves all subscribed dialogs
<br><br>
<br><br>


# Dialog

> Represents a dialog object.

<br>



## constructor(name)

Instantiate a new Dialog object

***

* ***name*** - _string_ - The dialog's name. It needs to be unique, as the dialog system will use it in order to identify the dialog
<br><br>
<br><br>



## getDOM()

Retrives the html element of this dialog
<br><br>


