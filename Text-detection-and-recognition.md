# The text detection module

Detect automatically text boxes in frames and apply Tesseract OCR tool for text recognition.

To use the text detector do :

`./tess-ocr-detector --video Video.MPG`


Output XML format : 
```
<box>
  <position_X> 390 </position_X>
  <position_Y> 458 </position_Y>
  <time> 0.36 </time>
  <width> 236 </width>
  <height> 22 </height>
  <confidence> 0.71 </confidence>
  <text> ICI TEXT </text>
</box>
```


Other options :

`--data` specify tessdata directory (default /usr/share/tesseract-ocr/tessdata/)

`--lang` specify tesseract model language (default fra)

`--mask` use image mask for text box search

`--ignore-accents` do not predict letters with diacritics

`--show` show text boxs beeing processed




##  Text box detection and tracking

Text boxes are detected following the method described in the paper [From Text Detection in Videos to Person Identification](http://mrim.imag.fr/johann.poignant/pdf/POIGNANT--ICME--2012.pdf)
![](https://github.com/meriembendris/opencv-utils/blob/master/images/BFMTV_BFMStory_2011-11-28_175800_2250.png)






 

##  Text recognition