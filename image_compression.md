# Image compression


### Compressing PDF

1) pdf2ps => ps2pdf 

	1. Convert your PDF to PS (this creates a large file
	2. Convert the new PS back to a PDF

```
pdf2ps large.pdf very_large.ps
ps2pdf very_large.ps small.pdf
```

2) ghostscript

```
gs -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -dCompatibilityLevel=1.6 -dPDFSETTINGS=/screen -sOutputFile=output.pdf programme_jred.pdf
```

3) online

[https://docupub.com/pdfcompress/](https://docupub.com/pdfcompress/)
