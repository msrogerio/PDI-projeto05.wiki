# Project 5 - PDI
## Resizing and Reconstruction
<br>
(1.1) Read the image `I = im2double(imread('Fig0507(a)(ckt-board-orig).tif'))`;<br>
(1.2) Rescale with K scale `imresize(I , k)`; <br>
(1.3) Apply noise imnoise `( f , 'salt & pepper' , 0.5 )`; <br>
(1.4) Apply the median filter using an array of [3 3], [5 5], [7 7] and [9 9]; <br>
(1.5) Apply the adaptive median filter (size 9 or other); <br>
(1.6) View and comment on the result of median filter restoration and adaptive median filter. <br>

--
<br>
### Functions used:
`close all`  - closes all figures whose handles are visible. _(https://www.mathworks.com/help/matlab/ref/close.html?searchHighlight=close%20all&s_tid=srchtitle#d123e174909)_<br>
`clear`  - removes all variables from the current workspace, releasing them from system memory. _(https://www.mathworks.com/help/matlab/ref/clear.html?searchHighlight=clear&s_tid=srchtitle)_<br>
`clc` - Clear Command Window. _(https://www.mathworks.com/help/matlab/ref/clc.html?searchHighlight=clc&s_tid=srchtitle)_<br>
`imread()` - Read image from graphics file. _(https://www.mathworks.com/help/matlab/ref/imread.html?searchHighlight=imread&s_tid=srchtitle)_<br>
`figure` - Create figure window. _(https://www.mathworks.com/help/matlab/ref/figure.html?searchHighlight=figure&s_tid=srchtitle)_<br>
`subplot()` - Create axes in tiled positions. _(https://www.mathworks.com/help/matlab/ref/subplot.html?searchHighlight=subplot&s_tid=srchtitle)_<br>
`imshow()` - Display image. _(https://www.mathworks.com/help/images/ref/imshow.html?searchHighlight=imshow&s_tid=srchtitle)_<br>
`title()` - Add title. _(mathworks.com/help/matlab/ref/title.html?searchHighlight=title&s_tid=srchtitle)_<br>
`imhist()` - Histogram of image data. _(https://www.mathworks.com/help/images/ref/imhist.html?searchHighlight=imhist&s_tid=srchtitle)_<br>
`double()` - Double-precision arrays. _(https://www.mathworks.com/help/matlab/ref/double.html?s_tid=doc_ta)_<br>
`im2double()` - Convert image to double precision. _(https://www.mathworks.com/help/matlab/ref/im2double.html?searchHighlight=im2double&s_tid=srchtitle)_<br>
`imresize()` - Resize image. _(https://www.mathworks.com/help/images/ref/imresize.html?searchHighlight=imresize&s_tid=srchtitle)_<br>
`size()` - Array size. _(https://www.mathworks.com/help/matlab/ref/size.html?searchHighlight=size&s_tid=srchtitle)_<br>
`imnoise()` - Add noise to image. _(https://www.mathworks.com/help/images/ref/imnoise.html?searchHighlight=imnoise&s_tid=srchtitle)_<br>
`medfilt2()` - 2-D median filtering. _(https://www.mathworks.com/help/images/ref/medfilt2.html?searchHighlight=medfilt2&s_tid=srchtitle)_<br>

--
### Useful commands:
Generation of the pdf report: <br>
`publish(“name_project.m”, "pdf")`<br>

--
<br> 
### References
GONZALEZ, R. C., WOODS, R. E. Processamento de Imagens Digitais. Editora Edgard Blucher, ISBN São Paulo, 2000. <br>
Support MathWorks, 2021. Disponível em: https://www.mathworks.com/help/. Acesso em: 31 de maio. de 2021. <br>