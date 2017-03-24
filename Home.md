# Wifi Direct Client 

This application is used to provide video and audio streaming from the Epson BT-2000 through Wifi Direct. A companion app to display the streamed data can be found here: [Link](https://github.com/IVANCHEW/WifiP2P)

The application uses the Epson SDK's API to configure the device's "camera mode". The SDK is available here: [Epson SDK](https://tech.moverio.epson.com/en/bt-2000/sdk_download.html)

## System

To program and test the application, I use Ubuntu 16.04, Android 2.1.3.

The application has been tested on _Epson BT-2000_ and _Samsung Galaxy S4_.

The Receiving device tested with is a _Samsung Galaxy Tab S2_.

## Default Streaming Specifications

The default configuration of the streaming is,

Resolution Size : 640 x 480 pixels

Frame Rate: 7.5 fps

Socket Port: 7950

Socket Buffer Size : 1024 * 1024

## Using the Github Codes

For the absolute beginner, this section provides instruction on how to use the codes found on this git repository. (This installation will work assuming a default Android Studios Installation)

Open a terminal and enter the following to move into the working directory of Android Studios

    cd AndroidStudioProjects

Then clone the repository into the directory

    git clone https://github.com/IVANCHEW/WifiDirectClient2.git

You can now open Android Studios to open the project file. 

There is no need to manually install the Epson SDK as it should already be configured with the cloned package.