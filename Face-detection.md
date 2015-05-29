# The Face detection module
The face detector is based on the haar descriptor.

To use the face detector do:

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

`--output` specify the output XML file (default face_results.xml)

`--step` specify processing every step frame (default 1)

`--model` specify the haarcascades model (default /usr/share/opencv/haarcascades/haarcascade_frontalface_alt2.xml)

`--mask` use image mask for text box search

`--lang` specify tesseract model language (default fra)

`--ignore-accents` do not predict letters with diacritics

`--show` show text boxs beeing processed