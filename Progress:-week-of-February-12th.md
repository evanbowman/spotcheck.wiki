# Introduction

Over the past week we have developed the functionality of the application in a number of ways:
 1. Integrated gal parser
 2. Region of interest is drawable and grid based (e.g. rows, columns)
 3. New algorithm for spot segmentation based on connectivity and blob detection
 4. The application guesses a good threshold value to use for feature detection, rather than requiring user input
 5. Users can still play with the threshold values, only they are now adjustable per each spot rather than per image
 6. More polished results page that integrates the gal data
 7. Results exportable to a CSV format (readable by MS Excel or similar)

# Visual examples of above features

 * New region of interest selection page, the user can now specify a grid with rows and columns. The row and column boxes are pre populated based on the number of entries in the gal file.

<a href="http://imgur.com/KtoXwCX"><img src="http://i.imgur.com/KtoXwCX.gif" title="source: imgur.com" /></a>

 * The threshold for spot segmentation is pre populated with a default value estimated by the application. Users can still adjust the values, on a per spot basis. We are still working on filtering out the grid zero points. In the image below, the application displays for each spot the original image to the left, and a binary mask representing the segmented spot to the right.

<a href="http://imgur.com/bqvHX5t"><img src="http://i.imgur.com/bqvHX5t.gif" title="source: imgur.com" /></a>

 * The results page matches the gal data with the info computed about each spot, and supports export to a CSV format so that the data may be imported by a spreadsheet program like MS Excel:

<a href="http://imgur.com/Y6428ZJ"><img src="http://i.imgur.com/Y6428ZJ.gif" title="source: imgur.com" /></a>

* Our revised spot segmentation algorithm does a better job at extracting spots from the datasets:

<a href="http://imgur.com/Nsox6UY"><img src="http://i.imgur.com/Nsox6UY.png" title="source: imgur.com" /></a>
<a href="http://imgur.com/kb1mRe3"><img src="http://i.imgur.com/kb1mRe3.png" title="source: imgur.com" /></a>