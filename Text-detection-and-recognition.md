# The text detection module

Detect automatically text boxes in frames and apply Tesseract OCR tool for text recognition.


![](https://github.com/meriembendris/opencv-utils/blob/master/images/BFMTV_BFMStory_2011-11-28_175800_2250.png)

To use the text detector do :

`./tess-ocr-detector --video Video.MPG`

Output XML format : 
```
<box>
  <time> 90.016 </time>
  <position_X> 168 </position_X>
  <position_Y> 443 </position_Y>
  <width> 523 </width>
  <height> 24 </height>
  <confidence> 0.78 </confidence>
  <text> HAUSSE DU CHOMAGE EN OCTOBRE: LESYCHEFS </text>
</box>
<box>
  <time> 90.016 </time>
  <position_X> 168 </position_X>
  <position_Y> 469 </position_Y>
  <width> 557 </width>
  <height> 24 </height>
  <confidence> 0.82 </confidence>
  <text> D'ENTREPRISES RECLAMENT UN "PACK ANTIGRISE" </text>
</box>
```


Other options :

`--step` specify processing every step frame (default 1)

`--data` specify tessdata directory (default /usr/share/tesseract-ocr/tessdata/)

`--mask` use image mask for text box search

`--lang` specify tesseract model language (default fra)

`--ignore-accents` do not predict letters with diacritics

`--show` show text boxs beeing processed




##  Text box detection and tracking

Text boxes are detected following the method described in the paper [From Text Detection in Videos to Person Identification](http://mrim.imag.fr/johann.poignant/pdf/POIGNANT--ICME--2012.pdf). See example of text boxes detected using the method and a down mask.

`./generate-mask  input.png mask.png`

![](https://github.com/meriembendris/opencv-utils/blob/master/images/ocr_test1.png)
![](https://github.com/meriembendris/opencv-utils/blob/master/images/ocr_test2.png)




##  Text recognition
Based on TESSERACT
