## INTRODUCTION

The BT-200 demonstrated better performance than the BT-200 tested with the application. The video quality was not as good as both the S4 and BT-2000 which is attributed to its VGA camera. The audio quality however, was slightly better than the S4.

### STREAMING METHODS

No buffered stream was used, and data packets were written directly onto the socket's output stream; this was to enable a real-time stream. Implementing a buffered stream will allow for higher resolution and fps, but will result in latency from the stream.

Buffered stream had a significantly better performance for the BT-200. The stream was flushed every 5 frames.

### VIDEO

The BT-200 has a fixed number of fps range:
1. 4 to 30fps
2. 8 to 30fps
3. 10 to 30fps
4. 15 to 30fps
5. 30 to 30fps

The (15 to 30) fps range performed the most optimally.

The following resolutions are available:
1. 640 x 480
2. 320 x 240
3. 352 x 288
4. 240 x 160
5. 176 x 144
6. 160 x 120
7. 128 x 96
8. 480 x 640
9. 288 x 352
10. 240 x 320
11. 240 x 160
12. 144 x 176
13. 120 x 160
14. 96 x 128

Preview frames were retrieved and converted to jpgs prior to transmission at 70% quality.

Optimal resolution tested was (320 x 240). Increasing the resolution led to sluggish frame rates.

### AUDIO

The minimum buffer required is 1408. However, the delay introduced by other operations within the application will require the extraction of a larger audio buffer for smooth and audible sound. 

The best buffer size I found was 2816. But using this buffer size will limit the video transmission frame rate to about 15 frames per second.