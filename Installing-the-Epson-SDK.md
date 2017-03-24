The guide to performing the installation can be found on the [Epson's Developer Guide](https://tech.moverio.epson.com/en/bt-2000/pdf/developers_guide.pdf) page 20. This page is used to write a clearer set of instructions.

## My System

Linux, Ubuntu 16.04
Android Studio 2.1.3

## Procedures

Step 1: Download the SDK: [link](https://tech.moverio.epson.com/en/bt-2000/sdk_download.html)

Step 2: Import the H725Ctrl.ja file into the _libs_ directory of your project. The common file path is:  Home/AndroidStudioProjects/WifiDirectClient2/app/libs

Step 3: From Android Studio, go into build.gradle and add the following code

`allprojects {`
    `repositories {`
        `jcenter()`
    `}`
    `gradle.projectsEvaluated {`
        `tasks.withType(JavaCompile) {`
            `options.compilerArgs.add('-Xbootclasspath/p:/home/ivan/AndroidStudioProjects/WifiDirectClient2/app/libs/H725Ctrl.jar')`
        `}`
    `}`
`}`

