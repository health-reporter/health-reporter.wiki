We are using [AppVeyor](https://www.appveyor.com/) as our CI environment.

With every push, it builds our application and notifies whether or not the build was successful. The results of any particular build can be seen next to the corresponding commit in our VCS. For successful builds, it shows a green checkmark:

![](http://i.imgur.com/0qPTvA4.png)

For unsuccessful builds, you can see a red cross:

![](http://i.imgur.com/k8IiQe3.png)

By clicking on a checkmark or a cross, you will be taken to the AppVeyor [page](https://ci.appveyor.com/project/liivur/health-reporter/build/1.0.18) that shows full information about the build: who did the push, when they did it, on what branch, what is the console output, compilation messages and so on. It is also possible to download [artifacts](https://ci.appveyor.com/project/liivur/health-reporter/build/1.0.18/artifacts) produced as a result of every build.

You can see a complete [history](https://ci.appveyor.com/project/liivur/health-reporter/history) of all builds performed by AppVeyor.