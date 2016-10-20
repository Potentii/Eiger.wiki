# srm

> It is a global variable that provides an access point to the String Resource Manager system.

<br>



## srm.loadDictionary(file\_path)

Loads a new dictionary out of a given JSON file path

If it could load the dictionary successfully, it will trigger all the dictionary change event listeners

***

* ***file\_path*** - _string_ - The dictionary file path

***

Loading a dictionary from a file:
``` javascript
srm.loadDictionary('../../static/res/dictionary/en-us.json');
```
<br><br>
 


## srm.setDictionary(new\_dictionary)

Sets a dictionary as the default one

If it could load the dictionary successfully, it will trigger all the dictionary change event listeners

***

* ***new\_dictionary*** - _Array_ - The new dictionary (it must be parseable to a Map object)

***
To set a new valid dictionary:
``` javascript
let dictionary = [
   ['string-id-01', 'text01'],
   ['string-id-02', 'text02'],
   ['string-id-03', 'text03']
];

srm.setDictionary(dictionary);
```
<br><br>



## srm.get(key)

Retrieves a string resource, given its key, or undefined if not found

***

* ***key*** - _string_ - The string resource's key

***
Getting a string resource:
``` javascript
srm.get('string-id-01');
```
<br><br>



## srm.onDictionaryChange(action)

Adds a new listener for the _on dictionary change_ event

***

* ***action*** - _fn|fn[]_ - The action (or an array of actions) to be executed

***
Setting a new dictionary change listener:
``` javascript
srm.onDictionaryChange(() => {
   // ...
});
```
<br><br>


