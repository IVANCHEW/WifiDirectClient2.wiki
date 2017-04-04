## INTRODUCTION

The S4 demonstrated the best performance out of the three device tested with the application. It had superior video and audio quality, furthermore it had a latency of less than one second.

### STREAMING METHODS

The streaming application was limited only by the S4's minimum audio buffer requirement, which limited the fps of the stream.

No buffered stream was used, and data packets were written directly onto the socket's output stream; this was to enable a real-time stream. Implementing a buffered stream will allow for higher resolution and fps, but will result in latency from the stream.

### VIDEO

The available frame rates is from 7 fps to 120 fps (These are values returned when the .getSupportedPreviewFpsRange()). I have not tested anything beyond 30 fps. For a smooth visual experience, a frame rate of above 15 fps should be used.

The following resolutions are available:
1. 1920 x 1080
2. 1440 x 1080
3. 1280 x 720
4. 1056 x 864
5. 960 x 720
6. 800 x 480
7. 720 x 480
8. 640 x 480
9. 352 x 288
10. 320 x 240
11. 176 x 144

Preview frames were retrieved and converted to jpgs prior to transmission at 70% quality.

### AUDIO

The minimum buffer required is 1024. However, the delay introduced by other operations within the application will require the extraction of a larger audio buffer for smooth and audible sound. 

The best buffer size I found was 2048. But using this buffer size will limit the video transmission frame rate to about 15 frames per second.