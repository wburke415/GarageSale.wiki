* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm
* /search
  * ProductIndex
    * ProductIndexItem
* /users/:userId
  * ProfileComponent
* /products/new
  * ProductForm
* /products/:chirpId
  * ProductShow
* /products/:productId/edit
  * ProductForm