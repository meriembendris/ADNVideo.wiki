# The Face detection module

![](https://github.com/meriembendris/opencv-utils/blob/master/images/faceDetection.jpg)


The face detector is based on the [Haar Cascades classifiers](http://docs.opencv.org/modules/objdetect/doc/cascade_classification.html). To use the face detector do:

`./face-detector --video video.avi  --model haarcascade_frontalface_alt2.xml`

Output XML format: 
```
<face>
    <time>0.04</time>
    <positionX>225</positionX>
    <positionY>123</positionY>
    <width>53</width>
    <height>53</height>
    <confidence>0.275543</confidence>
</face>
```

Other options :

`--model` specify the haarcascades model (default /usr/share/opencv/haarcascades/haarcascade_frontalface_alt2.xml)

`--output` specify the output XML file (default face_results.xml)

`--step` specify processing every step frame (default 1)

`--threshold` filter faces following skin colour (default 0.0)

`--show` show the video