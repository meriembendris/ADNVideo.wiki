
`run_lif_cleanocr` cleans the OCR results produced by the [tracking-tess-ocr-detector](https://github.com/meriembendris/ADNVideo/wiki/Text-tracking) or [tess-ocr-detector](https://github.com/meriembendris/opencv-utils/wiki/Text-detection-and-recognition).


To use the text filtering do:

`./tracking-tess-ocr-detector --input ocr-results.xml --output tracked-ocr-results.xml`

Output XML format: 
```
<box>
  <start> 90.016 </start>
  <end> 101.016 </end>
  <positionX> 168 </positionX>
  <positionY> 469 </positionY>
  <width> 557 </width>
  <height> 24 </height>
  <confidence> 0.82 </confidence>
  <ocr> D'ENTREPRISES RECLAMENT UN "PACK ANTIGRISE" </ocr>
</box>
```

Other options :

`--output` specify the output XML file (default ocr_results.xml)


