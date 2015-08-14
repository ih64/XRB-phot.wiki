#Measuring Magnitudes of Many Stars

In the previous section, we aligned all of the images to a common pixel coordinate system. In this section, we will build upon that by using DAOPHOT and ALLSTAR to measure the magnitudes of all the stars we can find in an image, and then look up sources of interest by their pixel coordinates.

Before we do this there are a two files we must prepare. These files indicate important stars to DAOPHOT, ALLSTAR, and the program which looks up stars by their coordinates.

#Picking PSF and Photometry Stars In The Field

before we get started we with doing photometry, we need to do a few things.

1. Make sure you aligned the images. For example, if you are going to work on the R filter for AqlX-1, check the directory /net/xrb-archive/usb-data/AqlX-1/fitsimages/R_align/ to make sure the aligned images live there, and are indeed aligned.
2. Prepare a coordinate list with the x,y pixel coordinates for stars to measure the full width half max. Open up a few of the aligned images until you find one with good seeing and low moon brightness. record the x,y coordinates of several bright, isolated stars, and call the file psfcoords.lis. You can do this with imexamine in IRAF + DS9 by doing ```ecl> imexamine rccd130619.0050.align.fits > psfcoords.lis``` and then hover your cursor in DS9 over the stars you want to use and press 'x' on your keyboard. This will mark their pixel coordinates to the file 'psfcoords.lis'. It is necessary to do this because DAOPHOT requires *a priori* information about the image, like the full width at half max, so it can do its job effectively. Because the images are aligned, when we specify the coordinates for a star in one image, we are also specifying the coordinates for that star in *all images*. Later programs can then use these stars in every frame to measure the fwhm.
3. prepare a coordinate file with the x y pixels of coordinates of the science target and any other stars you want to extract photometric data for. use the same procedure here as the procedure to create the psfcoords.lis file above. This time, instead of calling the file psfcoords.lis, call it photcoords.lis. If you later change your mind about the comparison stars you want to use, it is possible to use a different photcoods.lis file later on to read the output of all the psf photometry (this is discussed in greater detail in the next page in this wiki). Even so, you should pick a few stars now. Reading their magnitudes does not slow the program down much, and you can use the data from these stars to characterize how good of a job the PSF photometry did.
4. open up psfcoords.lis and photcoords.lis in a text editor to ensure the first line **DOES NOT** have a line that looks like "z1=245., z2=23321" (this is telling you about the contrast scale being used by ds9).
For example, the photcoords.lis file for AqlX-1/fitsimages/R_align looks like this

```shell
 bash-4.1$ cat /net/xrb-archive/usb-data/AqlX-1/fitsimages/R_align/photcoords.lis
 483.00  488.00 2953.05
 502.00  508.00 8408.79
 317.00  431.00  10306.
```
the first two colummns are x and y pixel values. the third value is some crap from imexamine. it turns out it doesnt matter what it is, as long as the first two columns are x y values separated by a space. Additionally, there is a step in a later program that will read the photcoords.lis file. Currently, the program is hardcoded to expect three columns. The third column is disregarded. However, if there is no text in the third column it will cause the program to crash. For this reason, **it is necessary for photcoords.lis to have a third column, even if you just populate it with junk.**

For comparison, an image with good seeing is below, with some good choices for psf stars highlighted by green circles.

![typical psf stars](https://github.com/ih64/XRB-phot/blob/master/tutorial_images/psfstars.png)

#Running The Photometry Pipeline

Now we are ready to do some psf photometry on these images. I made a python wrapper that will do this all for you. It takes hella long to run though, about 1 minute an image. I highly recommend you do this on one of the department workhorse computers, like turtle, tortoise, esca, etc. Before I go into any further detail, I want to put out the disclaimer that the following discussion is not comprehensive. To have a fuller understanding of how these programs look, you can look at the source code in this git repository. I've taken great care to document every function, and describe each step with comments.

First, start up IPython. Then follow along with the steps below. The example below is if we were doing PSF photometry for AqlX-1 R band data, but you can swap out the target and filter to do photometry for other targets and filters as you like

```python
import glob
cd /net/xrb-archive/usb-data/PROGRAMS
import xrbOpticalReduction
cd ../AqlX-1/fitsimages/R_align/
filelist=sorted(glob.glob('*.fits'))
xrbOpticalReduction.makePSFPhotDF(filelist)
```

lets talk about what each of these steps means, line by line.

1. import a module called 'glob'. this module is useful listing files the way you would with linux/unix syntax, and stores them in a python list. 
2. cd to the PROGRAMS directory.
3. once in the PROGRAMS directory ,import the python programs that helps do PSF photometry.
4. cd to the directory where the aligned *.fits files we want to do psf photometry live.
5. make a sorted python list, which contains all the fits file names.
6. finally, execute the program which will do the psf photometry.

After you execute this command, you will notice the IRAF graphics terminal will pop up and show you some stuff about the image the program is currently reducing. It isn't particularly important. In fact, I tried to turn it off, but to no avail. If you want to amuse yourself you can look at this window as the program iterates from image to image, to check that the FWHM is coming out to reasonable numbers. If you consistently see very high numbers (I'd say > 7 pixels) even in Chilean-summer months, You might want to stop the program by doing Ctrl+C a bunch of times, pick new PSF stars, and try again.

![IRAF graphics terminal showing avg fwhm](https://github.com/ih64/XRB-phot/blob/master/tutorial_images/avgpsf.png)

Back in your terminal, you will notice a whole bunch of activity. The upshot of this all, is that for every image specified in the variable 'filelist', the program does the following. 

1. measures the average fwhm of the image using the stars in the psfcoords.lis file  
2. finds all the stars in the image it can and remembers their pixel coordinates by convolving gaussians characterized by fwhm you specified with the image data.
3. generates a PSF from 20 stars it found in the image  
4. does PSF photometry on *all* the stars it is able to accurately fit the psf from step 3 to. This can take a few iterations on the image (usually about 10) as the underlying program, ALLSTAR, simultaneously fits the stars it finds, removes the stars whose fits converged from the image, then goes through the image again. This helps deal with blended stars etc.  
5. finally, it looks up the stars whose coordinates you specified in the photcoords.lis file, from the .als file ALLSTAR produced, extracts their photometry data, and stores it.

![psf photometry is being run by the program allstar](https://github.com/ih64/XRB-phot/blob/master/tutorial_images/allstar.png)

when the program finishes iterating over every image, it returns a pandas data frame to that contains one row for every image it was able to reduce. the columns will be for information on the image, like observation date and airmass, as well as data from the psf photometry, like the magnitude and sky brightness for each star in the photcoords.lis file, and meta data like the chi square for the psf fit for these stars as well. This data is also saved to disk in your current working directory as 'photdf.csv.' We will talk more about how to work with the padas dataframe later on

