We are using [AppVeyor](https://www.appveyor.com/) as our CI environment.

With every push, it

1. builds,
2. tests and
3. deploys our application.

We will refer to these three steps simply as "process" throughout the following document.

For any successful build and test phase, AppVeyor packs the release folder into a .zip archive, uploads it to AppVeyor [artifacts](https://ci.appveyor.com/project/liivur/health-reporter/build/1.0.18/artifacts) page and deploys it on our [FTP server](http://web.zone.ee/health-reporter/). In case of unsuccessful builds or test phases, the deployment stage is not initiated. Thus, the FTP server always contains the last working release archive.

Please refer to the introductions on how to run our app [here](https://github.com/health-reporter/health-reporter#health-reporter-windows-application).

In the end of each process, AppVeyor notifies whether or not it was successful. The results of any process can be seen next to the corresponding commit in our VCS. For successful processes it shows a green checkmark:

![](http://i.imgur.com/0qPTvA4.png)

Otherwise, you can see a red cross:

![](http://i.imgur.com/k8IiQe3.png)

By clicking on a checkmark or a cross, you will be taken to the AppVeyor [page](https://ci.appveyor.com/project/liivur/health-reporter/build/1.0.18) that shows full information about the process: who did the push, when they did it, on what branch, what is the console output, compilation messages and so on.

You can also see a complete [history](https://ci.appveyor.com/project/liivur/health-reporter/history) of all processes performed by AppVeyor.