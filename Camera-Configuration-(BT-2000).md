# Introduction

The BT-2000 camera should not be configured like a normal Android Device camera. 

## Camera Mode

The BT-2000 has an additional camera parameter, the **Camera Mode**. The various modes can be retrieved as:

    List<String> epson_supported = param.getSupportedEpsonCameraModes();
    Log.d(TAG, "Supported Modes:");
    for (String s : epson_supported){
        Log.d(TAG, "Mode: " + s);
    }

I use the "single-through-VGA" camera mode, which can be set with:

    param.setEpsonCameraMode(epson_supported.get(2));

## Camera Resolution

The smallest camera resolution available on the BT-2000 is 640 x 480 pixels. 

It can be set manually, or using the following codes:

    Camera.Size previewSize;
    previewSize = getSmallestPreviewSize();
    param.setPreviewSize(previewSize.width,previewSize.height);

With the function:

    private Camera.Size getSmallestPreviewSize (){

        Camera.Size result = null;
        Camera.Parameters param = mCamera.getParameters();
        for (Camera.Size size : param.getSupportedPreviewSizes()){
            if (result==null){result=size;}
            else{

               int resultArea = result.width*result.height;
                int newArea = size.width*size.height;
    
                if (newArea<resultArea){
                    result = size;
                }
            }
        }

        return result;
    }

## Camera Frame Rate

The BT-2000 does not offer a range of frame rates, but a single frame rate per setting. I set the frame rate at 7.5 frames per second with the following code:

    getFPS();
    param.setPreviewFpsRange(fpsList.get(0)[0],fpsList.get(0)[1]);

Using the function:

    public void getFPS(){
        try{
            fpsList=param.getSupportedPreviewFpsRange();
            int x1 = 0;
            for (int[] x: fpsList) {
                int[] y = fpsList.get(x1);
                x1 = x1 + 1;
                Log.d(TAG, "FPS List: " + y[0] + "," + y[1]);
            }
        }catch(Exception e){
            Log.d(TAG,"Error in getting FPS: " + e.getMessage());
        }

    }

## Starting the Preview

Once the parameters have been configured to your desired values, set the parameters and start the preview with:

    mCamera.setParameters(param);
    try{
        mCamera.startPreview();
        Log.d(TAG, "Camera Preview Size: " + previewSize.width + " x " + previewSize.height);
        Log.d(TAG, "Preview Format: " + param.getPreviewFormat());
    }catch(Exception e){
        Log.d(TAG,"Error starting preview");
    }


