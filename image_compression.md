# Image compression & HTML/CSS

### Embedding images in HTML/CSS

[Have a look at responsive images](http://responsiveimages.org)

### Compressing PNG/JPEG

A script called `convert_script.sh` in `assets/img` was written after the following article:

[A nice article on ImageMagick `convert` and `mogrify` and their options](https://www.smashingmagazine.com/2015/06/efficient-image-resizing-with-imagemagick/)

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


Tune the dPDFSETTINGS to change the quality of output.pdf.

Available settings are:


* /screen   (screen-view-only quality, 72 dpi images)
* /ebook    (low quality, 150 dpi images)
* /printer  (high quality, 300 dpi images)
* /prepress (high quality, color preserving, 300 dpi imgs)
* /default  (almost identical to /screen)

3) online

[https://docupub.com/pdfcompress/](https://docupub.com/pdfcompress/)
