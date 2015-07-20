
`run_lif_cleanocr` cleans the OCR results produced by the [tracking-tess-ocr-detector](https://github.com/meriembendris/ADNVideo/wiki/Text-tracking) or [tess-ocr-detector](https://github.com/meriembendris/opencv-utils/wiki/Text-detection-and-recognition). For each ocr result, the tool checks the grammar. Each word is proposed with its declensions. results between `!` do not match words on the vocabulary. Sentence without any matches are rejected.


To use the text filtering do:

`./run_lif_cleanocr --input ocr.filtred.xml  --lex lexique.txt  ` 

Output XML format: 
``` 
<box>
    <Start>14639.24</Start>
    <End>14639.64</End>
    <Position_X>213</Position_X>
    <Position_Y>443</Position_Y>
    <Width>49</Width>
    <Height>10</Height>
    <Confidence>0.78</Confidence>
    <ocr>L-l-r</ocr>
    <ocrFiltered>REJECTED<ocrFiltered>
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

`--confusion` specify confusions file (eg. o p)

`--threshold` specify the filtering threshold (percentage of sentence to be found in the lexicon)

