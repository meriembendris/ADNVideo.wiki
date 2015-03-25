# The text detection module

Detect automatically text boxes in frames and apply Tesseract OCR tool for text recognition.

To use the text detector do :

`./tess-ocr-detector --video Video.MPG`


Output format :
_Video_name start_time end_time shot shot_Id start_frame end_frame middle_frame start_time end_time middle_time score_. Score is the break distance.


Other options :

`--data` specify tessdata directory (default /usr/share/tesseract-ocr/tessdata/)

`--lang` specify tesseract model language (default fra)

`--mask` use image mask for text box search

`--ignore-accents` do not predict letters with diacritics

`--show` show text boxs beeing processed




##  Text box detection and tracking

Text boxes are detected following the method described in the paper [From Text Detection in Videos to Person Identification](http://mrim.imag.fr/johann.poignant/pdf/POIGNANT--ICME--2012.pdf)


 

##  Text recognition