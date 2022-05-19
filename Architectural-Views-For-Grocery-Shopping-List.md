# Logical View 

## The logical view is concerned with the functionality provided to users.

*The user will required to enter the relevant credentials to sign in and log in to the website.

*The website will provide the user with a catalogue of which they can browse through list of items they wish to purchase.

*Each object item has got description attributes along with the price of the product.

*The user can see the quantity availability of the product and they can add as many items as they want.

*Items can be added and removed from the list.

*The customer is able to see the total price of objects in the list before they checkout to purchase the product.

# Development View

## the development view is concerned with software administration from the point of view of the programmer

*The website make use of mongo database for the back end.

*The front end uses react-redux because of user interface binding.

*When the user enters the user name and password in the website, the json strings are passed through the application user interface to the database.

*To ensure confidentiality  the database make use of a gensalt encryption library which can is mapped to the password.

* The user is then saved and  created a profile in the customer component subsystem of the database to keep track of the products purchased.

* The catalogue make use of the axios library to add the catalogue content along with the necessary data pay load of each item into the local storage database.

*Modules accompanied by the library includes adding and removing the products into the shopping cart component.

