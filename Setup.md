Before we start a few things need to be setup. The most important one is creating a MongoDB container in docker. This can be done by using the docker commands or if you prefer a user interface; Kitematic.

## Using Kitematic

1. Start Kitematic.
2. Type in "mongo" into the search bar.
3. Choose the "official mongo" and press "CREATE".
4. Select the container on the left side.
5. Press settings on the upper right side.
6. Change the "NAME" to "my_mongodb", dont forget to press "SAVE".
7. Right top corner press "Hostname/Ports".
8. Change the "PUBLISHED IP:PORT" to "localhost:37017", dont forget to press "SAVE".
9. The server will reboot and you are good to go!

## Using Docker Command Line

**1. The next step will pull the latest mongo image from docker.**
```sh
$ docker pull mongo
```
**2. Run the image by using the following command:**
```sh
$ docker run --name my_mongodb -d -p 37017:27017 mongo
```
Param explanation:
- --name: this will give a name to the container. The name can be used to start, restart, stop, kill, and remove a container.
- -p 37017:27017, this will bridge the standard mongo port 27017 in the docker container to port 37017 on the local machine.
- (optional parameter) -v ~/data:/data/db, this allows the user to define a local path for storing the data. The data will be stored locally instead of within the docker container.

**3. To check if the container is running, execute the following command:**

```sh
$ docker ps
```
**Additional info:**

To start, restart, stop, kill, and remove the container.

```sh
$ docker start my_mongodb
```
```sh
$ docker restart my_mongodb
```
```sh
$ docker stop my_mongodb
```
```sh
$ docker kill my_mongodb
```
```sh
$ docker rm my_mongodb
```
