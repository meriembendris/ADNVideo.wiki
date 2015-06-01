Automatic splits detection based on Sobel Filters and template matching.

To use the split detection from templates do :

`./subshot-from-template --video video.MPG --shots video.shots --templates templates.txt`

The templates file describing split templates in this format : 

`Id_split  N  x_1  y_1  width_1  height_1  ..  x_ y_n  width_n  height_n`

N is the number of split. Coordinates are on 1024x576. See the example below:


```
2-big-left 2 58 78 606 340 674 76 290 342 \
2-horizontal 2 2 96 1018 144 2 248 1018 232 \
3-big-left 3 58 76 606 342 674 76 290 168 674 250 290 168 \
4-big-left 4 52 84 304 340 366 84 292 340 668 84 302 164 668 258 302 166 \
```


![](https://github.com/meriembendris/opencv-utils/blob/master/images/split-detection-from-template-example.png)