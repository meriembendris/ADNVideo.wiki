
`run_lif_cleanocr` cleans the OCR results produced by the [tracking-tess-ocr-detector](https://github.com/meriembendris/ADNVideo/wiki/Text-tracking) or [tess-ocr-detector](https://github.com/meriembendris/opencv-utils/wiki/Text-detection-and-recognition).


To use the text filtering do:

`./tracking-tess-ocr-detector --input ocr-results.xml --output tracked-ocr-results.xml`

Output XML format: 
```
<box>
    <Start>134.84</Start>
    <End>148.04</End>
    <Position_X>149</Position_X>
    <Position_Y>451</Position_Y>
    <Width>644</Width>
    <Height>23</Height>
    <Confidence>0.90</Confidence>
    <ocr>CINO CORPS SANS VIE DE BEBES ONT ETE RETROUVES</ocr>
    <ocrFiltered>[cinq][corps][sans][vie][de De DE dé][bébés][ont][été][retrouvés retrouves]<ocrFiltered>
  </box>
<box>
    <Start>134.84</Start>
    <End>148.04</End>
    <Position_X>149</Position_X>
    <Position_Y>478</Position_Y>
    <Width>637</Width>
    <Height>24</Height>
    <Confidence>0.91</Confidence>
    <ocr>AU DOMICILE D'UN COUPLE A LOUCHATS, EN GIRONDI</ocr>
    <ocrFiltered>[au][domicile][d'un Dun][couple couplé][À a A A. à][!LOUCHATS,!]['en en][Gironde gironde]<ocrFiltered>
</box>

```

Other options :

`--output` specify the output XML file (default ocr_results.xml)


