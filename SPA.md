# spa

> The spa is a global variable that provides an access point to the page management system methods.

<br>



## spa.subscribe(page, [load\_action], [unload\_action])

Subscribes a new page to the SPA system

It's necessary to subscribe/add the page using this method in order to make it navigable by the user.

***

* ***page*** - _Page_ - A Page object that stores all information about a document section
* ***load\_action(page\_name, params)*** - _fn|fn[]_ - The callback function (or an array of functions) that will be called every time user navigates to this page
 * ***page\_name*** - _string_ - The current page's name
 * ***params*** - _object_ - The data sent to this page
* ***unload\_action(page\_name)*** - _fn|fn[]_ - The callback function (or an array of functions) that will be called every time user lefts this page
 * ***page\_name*** - _string_ - The page's name

***

If we have a page called _"login"_ in our HTML:
``` html
<section data-page="login">
</section>
```
We should do this in order to subscribe the page:
``` javascript
// *Subscribing the section with data-page="login" as a page:
spa.subscribe(new Page('login'));
```
Optionally we could pass callbacks:
``` javascript
spa.subscribe(
   new Page('login'), 
   function(page, params){
      console.log('user navigated to login page');
   }, 
   function(page, params){
      console.log('user just left login page');
   });
```
Other way of getting the same result:
``` javascript
spa.subscribe(new Page('login'), login_onUserNavigate, login_onUserLeft);

function login_onUserNavigate(page, params){
   console.log('user navigated to login page');
}

function login_onUserLeft(page, params){
   console.log('user just left login page');
}
```
<br><br>
 


## spa.onNavigate(page\_name, action)

Defines an action (or a group of actions) to be executed when user navigate to a given page

***

* ***page\_name*** - _string_ - The page's name
* ***action(page\_name, params)*** - _fn|fn[]_ - A function (or functions) that will be called every time user navigates to this page
 * ***page\_name*** - _string_ - The current page's name
 * ***params*** - _object_ - The data sent to this page

***

``` javascript
// *Assigning an action to navigation event on the "login" page:
spa.onNavigate('login', function(page, params){
   console.log('Welcome to the login page');
});
```
<br><br>



## spa.onUnload(page\_name, action)

Defines an action (or a group of actions) to be executed when user left a given page

***

* ***page\_name*** - _string_ - The page's name
* ***action(page\_name)*** - _fn|fn[]_ - A function (or functions) that will be called every time user lefts this page
 * ***page\_name*** - _string_ - The page's name

***

``` javascript
// *Assigning an action that will be executed when the user left the "login" page:
spa.onUnload('login', function(page, params){
   console.log('Get back soon');
});
```
<br><br>



## spa.navigateTo([page\_name], [params])

Navigates to a new page

It basically stacks a new history state (via History API), triggers the loading action of the given page, and unloads the previous one.

This will only work if called after SPA gets loaded.

***

* ***page\_name*** - _string_ - Is the page's name. If left empty, the default page will be loaded instead
* ***params*** - _object_ - The serialized data that will be passed to the page when it loads

***

``` javascript
// *Navigating to the login page, passing any data:
spa.navigateTo('login');

// *Navigating to the user-info page, passing some information:
spa.navigateTo('user-info', {id: 20, name: 'John Doe', email: 'j@doe.com'});
```
<br><br>



## spa.setFallbackPage(page\_name)

Sets the fallback page

The fallback page will be loaded whenever the SPA system could not resolve a page name.

The SPA system will add the first subscribed page as the fallback, but it can be changed anytime after.

***

* ***page\_name*** - _string_ - The page's name
<br><br>



## spa.onReady(action)

Adds an action listener that'll be called when SPA system is ready.

***

* ***action*** - _fn_ - The callback function to be called
<br><br>



## spa.getPages()

Retrieves all pages
<br><br>
<br><br>


# Page

> A class that represents a page (or a section) inside the application.

<br>



## constructor(name, id)

Instantiate a new Page object

***

* ***name*** - _string_ - The page's name. It needs to be unique, as the SPA system will use it in order to identify the page, and to define all the urls routes 
<br><br>







