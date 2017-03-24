The guide to performing the installation can be found on the [Epson's Developer Guide](https://tech.moverio.epson.com/en/bt-2000/pdf/developers_guide.pdf) page 20. This page is used to write a clearer set of instructions.

## My System

Linux, Ubuntu 16.04
Android Studio 2.1.3

## Procedures

**Step 1**: Download the SDK: [link](https://tech.moverio.epson.com/en/bt-2000/sdk_download.html)

**Step 2**: Import the H725Ctrl.jar file into the _libs_ directory of your project. The common file path is: {user}/AndroidStudioProjects/WifiDirectClient2/app/libs

**Step 3**: From Android Studio, enter the "Projects" file tree then go into build.gradle and add the following code

    allprojects {
        repositories {
            jcenter()
        }
        gradle.projectsEvaluated {
            tasks.withType(JavaCompile) {
                options.compilerArgs.add('-Xbootclasspath/p:/home/ivan/AndroidStudioProjects/WifiDirectClient2/app/libs/H725Ctrl.jar')
            }
        }
    }

**Step 4**: Sync your gradle with the project.

**Step 5**: From the same file tree, go through WifiDirectClient2 >> app >> libs. Right click H725Ctrl.jar and select "Add as library".

**Step 6**: Once step 5 is completed, you will be able to compile and load the app onto the BT-2000 without issue. However, Android Studio will continue to reflect methods such as 'getSupportedEpsonCameraModes()' as unresolved methods. This is not important, but if you wish, you may amend the .iml to temporarily resolve the problem.

From your terminal

    cd AndroidStudioProjects/WifiDirectClient2/app

And open the **app.iml** with a text editor.

Scroll to the bottom of the file and reposition this line: 

    <orderEntry type="library" exported="" name="H725Ctrl" level="project" />

Before this line:

    <orderEntry type="jdk" jdkName="Android API 24 Platform" jdkType="Android SDK" />

Save the file, and the method will be resolved.

However, take note that you will have to repeat these steps whenever you rebuild your projects. Which occurs whenever you close and reopen Android Studios.

