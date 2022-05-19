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

# Process View

## The process view is concerned with the dynamic aspects of the system,
explaining the system processes and how they communicate

*User enters the credentials to login the website, if one is incorrect the user remain logged out until they register the new profile or enter the authenticated credentials.

*User access their profile and access the available products on the website.

*user click on items to asses the product review.

*If the user have interest in buying the item they can add the product to the cart or /and Wishlist otherwise they can go back to browse the catalogue .

*User can go to the cart to review chosen products, and they can remove the product from the cart.

*User can view total cost of all products and checkout.

*User then logs out the website.

# Physical View

## The physical view is concerned with the physical distribution of the system,
as well as the physical connections between distributed parts

* Device nodes include:

-client device which can either be a mobile cellphone or a computer

-Website server hardware

-Market device

*Execution Environment Nodes includes:

	-Internet browser

	-website server

	-Market server

*Client device composes of an ENN browser which builds artifact 
configured by HTML client.
*The client makes a request to the website device server which stores all the products artifacts into the database. 

*The website server-device model will act as client for  the server “market device server model”.

*Market server model is essentially a collection of companies that want their products available on the website.

*The website will request an artifact consisting of all products made available by the companies and these products will be stored in the website server and delivered to the users.

# Scenarios

## list of steps defining interactions
between a role and a system to achieve some goal

*User creates a profile to be verified and authorized to use the website.

*Sellers/developers add items to the website catalogue .

*User browse the website catalogue to find products.

*User add products to cart and checkout or add the products tot eh wish list.

*Sellers can remove outdated products to add latest product that are on high demand.

