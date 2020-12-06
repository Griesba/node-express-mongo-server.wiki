Welcome to the node-express-mongo-server wiki!


npm install mongodb --save -- install mongodb and save config in package-lock.json
npm install assert --save -- install assert and save config in package-lock.json

open a command line to start mongo server  
    `mongod --dbpath=data -- telling mongod that 'data' is the folder where database will be saved`  

in another terminal, connect to server  
    `mongo -- connect to the mongod server`  
    `db -- show the curent database`  
    `use confusion -- create new database 'confusion' is the name of the new database`  
    `db.help() -- print help`   
    `db.find() -- show database collection `   
    `db.dishes.insert({name: "Pizza", description: "Squeezy pizza"}); -- create a collection namend "dishes" and insert`  
    `db.dishes.find() -- print detail of dishes collection`  
    `db.dished.find().pretty() -- print a pretty json`  
    `var id = new ObjectId() -- create custom ID`  
    `id.getTimestamp() -- return the creation timestamp off the id`  


### ODM: Object Data Model
Mongoose is an ORM that brings structure to all the mongoDB document through schema.  
Mongoose schema define fields and types of the document.  
`npm install mongoose --save`

## Express Rest-server generation
In the project folder run 
`express rest-server`
new folder will be generated named **rest-server**  

## Starting server methods
to start basic-auth server run  
`node server`  
to start rest-server run  
`npm server`  