# Introduction

This application can easily be re-programmed to be used with a general Android device such as a phone or a tablet. The only difference is the camera configuration.

## Edit 1

For the BT-2000 application, the Epson SDK specific codes were used to configure the camera. These codes are located within the *Preview Class*, within the *onSurfaceChanged* function.

    List<String> epson_supported = param.getSupportedEpsonCameraModes();
    Log.d(TAG, "Supported Modes:");
    for (String s : epson_supported){
        Log.d(TAG, "Mode: " + s);
    }
    Log.d(TAG,"Selected Mode: " + epson_supported.get(2));
    param.setEpsonCameraMode(epson_supported.get(2));

To use a camera of a general device, comment these lines out.

Because the lowest camera resolution of a general camera is most likely to be too small to be used adequately, it is recommended to comment out the function which selects the lowest camera resolution:

    previewSize = getSmallestPreviewSize();

And to use the following function which allows the user to choose a specific camera resolution:

    getResSize();
    previewSize = resSize.get(7);
