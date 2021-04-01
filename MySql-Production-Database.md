# MySql Database

The database in production must persist data over multiple deployments. The decision to use a MySql database was made previously.
In order to protect the data from getting erased, the docker container uses a volume.

## Setting up the Database

The database is currently running and there is no reason to stop the mysql docker image. If you want to reset the data, see below.

If, for some reason, you still need to restart the mysql docker, here is how to do it (some of these steps might not be necessary, 
because they are already present).

If the docker volume does not exist anymore:

```
docker volume create evatooldb_volume
```

Then pull the mysql image from dockerhub

```
docker pull mysql
```

Run the container and use the volume

```
docker run --name evatooldb_container -v evatooldb_volume:/var/lib/mysql --net=host -e MYSQL_ROOT_PASSWORD=<password> -d mysql:latest
```

*-v* uses a volume. Then enter the docker console and log into mysql.

```
docker exec -it evatooldb_container bash

mysql -u root -p<password>

```

Lastly, create the database

```
create database evatooldb;
```

Now you just have to re-deploy the application (backend).

## Resetting the Database

When you need to reset the database (no flaway scripts or other circumstances) you can do so by logging into the server
(credentials required) and executing the following commands

```
docker exec -it evatooldb_container bash
```

to enter the container console

```
mysql -u <user> -p<password>
```

to log into the mysql database

```
drop database evatooldb;
```

to delete the database

```
create database evatooldb;
```

to re-create the databse. This is important. The deployment does not automatically create the database.

And then redeploy the backend application

Alternatively, it is possible to set the ddl-auto property in the application properties to create-drop.
