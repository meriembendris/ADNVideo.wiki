###  1. Shot boundary detection
`./shot-boundary-detector --video video.MPG`

Returns shot boundaries detected on the console output as :

Video_name start_time end_time shot shot_Id start_frame end_frame middle_frame start_time end_time middle_time score

Score is the break distance.


Options:

`--repere-video`  MPG video file read with repere-extract-keyframe, requires idx

`--idx`  mapping frame numbers to times

`--window` specify the size of the window search (default 9)
