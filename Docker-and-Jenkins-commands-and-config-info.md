### Deleting all the containers
Before deleting the volumes, you need to delete all the existing containers using the following command (make sure the application is not running)
```
docker rm $(docker ps -a -q) -f
```

### Deleting all the volumes
Once all the containers are deleted, you can delete all the Docker volumes on your computer using the following command
```
docker volume prune
```

If you don't want to delete all the Docker volumes on your computer, you can search for a specific one and deleting it
```
docker volume ls
docker volume rm <name_of_volume>
```
```
docker volume create jenkins-vol
```
```
docker run --name jenkins-container -p 8080:8080 -p 50000:50000 -v jenkins-vol:/var/jenkins_home -d jenkins
```

Get the Android Emulator plugin and then go to the configure file in your Jenkins project
![emulator](https://user-images.githubusercontent.com/15826622/35996611-fb0abe06-0ce4-11e8-9acc-8ed2d10d9718.PNG)

and enter these gradle tasks:

```
assembleFree
installFreeDebug
connectedFreeDebugAndroidTest
```