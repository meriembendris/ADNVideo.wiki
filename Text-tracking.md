
`tracking-tess-ocr-detector` tracks OCR text boxes detected by the [tess-ocr-detector](https://github.com/meriembendris/opencv-utils/wiki/Text-detection-and-recognition) in consecutive frames. 
The tracker is based on geometrical matching and _Levenshtein_ distance.

To use the text tracker do:

`./tracking-tess-ocr-detector --input ocr-results.xml --output tracked-ocr-results.xml`

Output XML format: 
```
<box>
  <Start> 90.016 </Start>
  <End> 101.016 </End>
  <Position_X> 168 </Position_X>
  <Position_Y> 469 </Position_Y>
  <Width> 557 </Width>
  <Height> 24 </Height>
  <Confidence> 0.82 </Confidence>
  <Text> D'ENTREPRISES RECLAMENT UN "PACK ANTIGRISE" </Text>
</box>
```

Other options :

`--output` specify the output XML file (default ocr_results.xml)


