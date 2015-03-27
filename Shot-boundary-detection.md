# The Shot boundary detection module


##  Shot boundary detection

Shot boundaries based on peaks detection in HSV histograms distances on a window.

To use the shot boundary detector do :

`./shot-boundary-detector --video video.MPG`

Output format :
_Video_name start_time end_time shot shot_Id start_frame end_frame middle_frame start_time end_time middle_time score_. Score is the break distance.


Other options :

`--repere-video`  MPG video file read with repere-extract-keyframe, requires idx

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
