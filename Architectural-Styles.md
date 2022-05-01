# Client-server
*The grocery shopping list implements the Multi-tier client-server architectural style which consists of the presentation tier, application tier and the Data tier. 

*The shopper will interact with the software using a website by browsing through the catalogue , all user inputs will be collected by the presentation tier and process them to the application tier

*On the application tier, the shopping list website make use of Node.js as servers run time and make use of the express to facilitate the communication to with the database

*The software will make use of the mongoes from the mongoDB  on the Data tier level to connect the application tier express to the database.

*Due restricted communication the shoppers user interface and the serves via an API, the data tier is separated from the clients and thus allow much tight security

*This separation allows software developers to test the system at ease

*This system division can be difficult to design and implement due to having many layers

# Representational state transfer
*The shopping list architecture is restful and therefore ,it has certain constraints associated with it

*The server and client evolves separately ,that is modification made to the client interface may not affect the server structure 

*Each shopping list session is not retained by the server

*Proxy servers can be added in the system, and this will allow to show the most frequently purchased product by each users at the beginning of the catalogue.

*shoppers have no knowledge regarding the intermediate connections made between the website and servers involved

*This architecture make use of standard interfaces for the request and response ,that is the shoppers access multiple resources on the website using server-provided links,(example ,clicking on the product and going to the url that will give the product description )
