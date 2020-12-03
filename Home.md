Welcome to the node-express-mongo-server wiki!


open a command line to start mongo server  
    `mongod --dbpath=data -- telling mongod that 'data' is the folder where database will be saved`  

in another terminal, connect to server  
    `mongo -- connect to the mongod server`  
    `db -- show the curent database`  
    `user confusion -- create new database 'confusion' is the name of the new database`  
    `db.help() -- print help`   
    `db.find() -- show database collection `   
    `db.dishes.insert({name: "Pizza", description: "Squeezy pizza"}); -- create a collection namend "dishes" and insert`  
    `db.dishes.find() -- print detail of dishes collection`  
    `db.dished.find().pretty() -- print a pretty json`  
    `var id = new ObjectId() -- create custom ID`  
    `id.getTimestamp() -- return the creation timestamp off the id`  
