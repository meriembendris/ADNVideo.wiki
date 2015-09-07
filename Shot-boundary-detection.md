# The Shot boundary detection module


##  Shot boundary detection

Shot boundaries based on peaks detection in HSV histograms distances on a window.

To use the shot boundary detector do :

`./shot-boundary-detector --video video.MPG`

Output format : 
```
<shot>
  <shotId>19</shotId>
  <timeStart>44.44</timeStart>
  <timeEnd>45.96</timeEnd>
  <frameStart>1110</frameStart>
  <frameEnd>1148</frameEnd>
  <score>4.03543</score>
</shot>
```


Score is the break distance.


Other options :
`--idx`  mapping frame_numbers and times

`--window` specify the size of the window search (default 9)

`--scale` specify the image scale (default 1.0)

***

##  View Shot boundaries

Input : frame number or time. Output: plot four frames before/after the specifed frame :

`./view-shot-boundaries --video video.MPG`

![toto](https://github.com/meriembendris/opencv-utils/blob/master/images/view-boundaries-example.png?raw=true)

## Optimization and time consuming
To reduce time computation, change the window search size and image scale using options. For more optimization, refer to the _"shot-boundary-detector.cc"_. Change the opencv resizing function to CV_INTER_NN.


It is also possible to specify the window size and image scale in the configuration file _configure/configure.cfg_ 
