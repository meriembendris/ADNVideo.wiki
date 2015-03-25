# The Shot boundary detection module


##  Shot boundary detection

Shot boundarie detection based on **put ref. 

To use the shot boundary detector do :

`./shot-boundary-detector --video video.MPG`

Output format :
_Video_name start_time end_time shot shot_Id start_frame end_frame middle_frame start_time end_time middle_time score_. Score is the break distance.


Other options :

`--repere-video`  MPG video file read with repere-extract-keyframe, requires idx

`--idx`  mapping frame_numbers and times

`--window` specify the size of the window search (default 9)

***

##  View Shot boundaries

Input : frame number or time. Output: plot four frames before/after the specifed frame :

`./view-shot-boundaries --video video.MPG`

![toto](https://github.com/meriembendris/opencv-utils/blob/master/images/view-boundaries-example.png?raw=true)

## Optimization and time consuming : 
Change the window search size and image scale. It is also possible to specify values of the window search size and the image scale in the configuration file configure/configure.cfg
