# The Shot boundary detection module


##  Shot boundary detection

Shot boundarie detection based on **put ref. Returns shot boundaries detected on the console output. To use the detector do :


`./shot-boundary-detector --video video.MPG`

Output format :
_Video_name start_time end_time shot shot_Id start_frame end_frame middle_frame start_time end_time middle_time score_. Score is the break distance.


Options:

`--repere-video`  MPG video file read with repere-extract-keyframe, requires idx

`--idx`  mapping frame numbers to times

`--window` specify the size of the window search (default 9)

***

##  View Shot boundaries

Takes a frame number or time and shows the four frames before and after the specifed frame :

`./view-shot-boundaries --video video.MPG`

![toto](https://github.com/meriembendris/opencv-utils/blob/master/images/view-boundaries-example.png?raw=true)