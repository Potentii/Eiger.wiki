# snack

> snack is a global variable that provides an access point to the snackbar system.

<br>



## snack.open(message, time, [button\_text], [action])

Shows a new snackbar with the given message

It queues the snack and process it when it's possible

You can use one of the predefined periods: TIME_SHORT(4s) or TIME_LONG(8s), but you can also define a custom time simply passing a number (in milliseconds)

If no button\_text or action was set, the button will not be displayed

When user click on the button, the snackbar is automatically dismissed


***

* ***message*** - _string_ - The message to be displayed
* ***time*** - _number_ - The period that the snackbar will be active
* ***button\_text*** - _string_ - The text inside the button
* ***action()*** - _fn_ - The function that will be called once the user click the button

***

In order to show a snackbar without action for 2 seconds:
``` javascript
snack.open('Moved to trash bin', 2000);
```

The same snackbar using one of predefined periods:
``` javascript
snack.open('Moved to trash bin', snack.TIME_SHORT);
```

To give it an action:
``` javascript
snack.open('Moved to trash bin', snack.TIME_SHORT, 'undo', () => {
   // The user clicked on the action
});
```
<br><br>

 

## snack.dismiss()

Dismisses the current snackbar, if any
<br><br>



