<h1 id="top" style="font-size:50px">Installation</h1>

# Link to MongoDB

To connect your AquilaCMS website to a Mongo database, you can :

## - Run MongoDB and AquilaCMS

You just need to install [MongoDB](https://www.mongodb.com/try/download), and run it

Then, when you install AquilaCMS, you can use this connection string : `mongodb://localhost:27017/NAME_OF_DATABASE`

## - Run a MongoDB image in Docker

You can run a MongoDB image next to the AquilaCMS image in a docker network

```sh
# create a network to link mongo and Aquila CMS
docker network create aquila
# create the mongo instance
docker run --name mongo -p 27017:27017 --network=aquila mongo
# pull the latest and run AquilaCMS
docker run -p 127.0.0.1:3010:3010/tcp --network=aquila --name aquila aquilacms/aquilacms
```

> Legend :
>
> - after that, you can use this mongodb container with this connection link : `mongodb://mongo:27017/NAME_OF_DATABASE`

## - Use an external link

You just need to put the correct link for the `Connection String` in the installation page.

Example : an Atlas database

## - Use a local link with AquilaCMS image

Example: you are running AquilaCMS in a docker but your MongoDB is on your host machine

The solution is to bind MongoDB to your network ip and not to your localhost

You need to edit your `mongod.conf` or `mongo.cfg` (windows)

To do that:

- stop the mongodb deamon/service
- change your `bindIp` by your network ip instead of `127.0.0.1`
- (re) start the mongodb deamon/service
