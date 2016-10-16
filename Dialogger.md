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
 


## dialogger.open(dialog\_name, params, onQuickDismiss)

Queues up a new dialog, passing a parameter optionally

***

* ***dialog\_name*** - _string_ - The dialog's name
* ***params*** - _object_ - A serialized data that will be passed into the dialog's open listener
* ***onQuickDismiss*** - _fn_ - A dismiss listener that will be called once when the user closes this dialog. It's not a permanent listener

***
To open a new dialog:
``` javascript
dialogger.open('user-picker');
```

Opening the same dialog, but passing some parameters this time:
``` javascript
dialogger.open('user-picker', {id: 3});
```

Opening again, and setting a parameter and a 'quick dismiss' listener:
``` javascript
dialogger.open('user-picker', {id: 3, key: 'c'}, function(dialog, status, params){
    console.log('The user closed the dialog, and the output was: ' + params);
});
```
<br><br>



## dialogger.dismiss(status, params)

Closes the current dialog

***

* ***status*** - _number_ - The dismissing status of this dialog, you could use one of the predefined status(DIALOG_STATUS_NEGATIVE, DIALOG_STATUS_NEUTRAL, or DIALOG_STATUS_POSITIVE)
* ***params*** - _object_ - The parameters that will be passed to all dismiss listeners
<br><br>



## dialogger.onOpen(dialog\_name, action)

Defines an action (or a group of actions) to be executed when the dialog gets opened

***

* ***dialog\_name*** - _string_ - The dialog's name
* ***action(dialog, params)*** - _fn|fn[]_ - A function (or functions) that will be called
 * ***dialog*** - _Dialog_ - The opened dialog object
 * ***params*** - _object_ - The data sent to this dialog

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
* ***action(dialog, status, params)*** - _fn|fn[]_ - A function (or functions) that will be called
 * ***dialog*** - _Dialog_ - The opened dialog object
 * ***status*** - _number_ - The dismissing status
 * ***params*** - _object_ - The parameters sent when the dialog got dismissed

***

Assigning an action to the dialog's dismiss event:
``` javascript
dialogger.onDismiss('user-picker', function(dialog, status, params){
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


