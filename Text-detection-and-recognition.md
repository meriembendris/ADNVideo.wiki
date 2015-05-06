
`tess-ocr-detector` localizes automatically text boxes in frames and applies Tesseract OCR for  banner's text recognition.

![](https://github.com/meriembendris/opencv-utils/blob/master/images/BFMTV_BFMStory_2011-11-28_175800_2250.png)

To use the text detector do :

`./tess-ocr-detector --video Video.MPG --output ocr-results.xml`

Output XML format : 
```
<box>
  <Time> 90.016 </time>
  <Position_X> 168 </Position_X>
  <Position_Y> 469 </Position_Y>
  <Width> 557 </Width>
  <Height> 24 </Height>
  <Confidence> 0.82 </Confidence>
  <Text> D'ENTREPRISES RECLAMENT UN "PACK ANTIGRISE" </Text>
</box>
```

Other options :

`--step` specify processing every step frame (default 1)

`--data` specify tessdata directory (default /usr/share/tesseract-ocr/tessdata/)

`--mask` use image mask for text box search

`--lang` specify tesseract model language (default fra)

`--ignore-accents` do not predict letters with diacritics

`--show` show text boxs beeing processed

It is also possible to specify the processing step in the configuration file _configure/configure.cfg_
##  Generate masks

Generate masks for text boxes search (white on the region, black everywhere else).

![](https://github.com/meriembendris/opencv-utils/blob/master/images/test_mask.png)


Input : image and an output filename. Output: save the mask in the output filename. Draw a rectangle using the mouse and use the right click to confirm. To generate the mask do :

`./generate-mask  input.png mask.png`


###  Text box detection

Text boxes detection method based on coarse detection is described in the paper [From Text Detection in Videos to Person Identification](http://mrim.imag.fr/johann.poignant/pdf/POIGNANT--ICME--2012.pdf). Results of text boxes detection for the previous frame are :

![](https://github.com/meriembendris/opencv-utils/blob/master/images/ocr_test2.png)

![](https://github.com/meriembendris/opencv-utils/blob/master/images/ocr_test1.png)

###  Text recognition
Based on the [TESSERACT](http://code.google.com/p/tesseract-ocr/) OCR toolbox. 