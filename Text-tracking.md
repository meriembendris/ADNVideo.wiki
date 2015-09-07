
`tracking-tess-ocr-detector` tracks OCR text boxes detected by the [tess-ocr-detector](https://github.com/meriembendris/opencv-utils/wiki/Text-detection-and-recognition) in consecutive frames. 
The tracker is based on geometrical matching and _Levenshtein_ distance.

To use the text tracker do:

`./tracking-tess-ocr-detector --input ocr-results.xml --output tracked-ocr-results.xml`

Output XML format: 
```
<box>
  <timeStart>90.016</timeStart>
  <timeEnd>101.016</timeEnd>
  <ratioX>1024</ratioX>
  <ratioY>576</ratioY>
  <positionX>168</positionX>
  <positionY>469</positionY>
  <width>557</width>
  <height>24</height>
  <confidence>0.82</confidence>
  <ocr>D'ENTREPRISES RECLAMENT UN "PACK ANTIGRISE"</ocr>
</box>
```

Other options :

`--output` specify the output XML file (default ocr_results.xml)


