
`tracking-tess-ocr-detector` tracks OCR text boxes in consecutive frames.

To use the text tracker do :

`./tess-ocr-detector --input ocr-results.xml --output tracked-ocr-results.xml`

Output XML format : 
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
