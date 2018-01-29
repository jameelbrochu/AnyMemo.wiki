## Layered Diagram

![](https://user-images.githubusercontent.com/25251601/35489497-80d07626-0465-11e8-972a-fe3e6c27d232.jpeg)

The AnyMemo application is split into three layers: Application, Domain, and Data. The Application layer contains classes that interact with the resources to display the UI of the application. It also contains the launch of the app. The Domain layer contains which objects needs persistence and need to be maintained/preserved. The Data layer contains the objects that interact with the database to both read and write as well as storing the persistent objects.