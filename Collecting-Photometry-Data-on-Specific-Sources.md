#Mining .als Files

For every rccdYYMMDD.xxxx.align.fits image that was successfully processed by daophot and allstar, an sister file rccdYYMMDD.xxxx.align.fits.als is created. The .als file is an ascii file which contains photometry data for every point source that was identified. The first two lines of the als file contain information about the parameters allstar used (fwhm, low pixel value threshold, etc). The third line is blank, and all preceding lines there after contain information for each fitted star.  For each fitted star it lists a running ID number, x pixel coordinate, y pixel coordinate, magnitude, error, local sky value, number of fitting iterations, chi, and "sharp".

![first ten lines of a typical .als file](https://github.com/ih64/XRB-phot/blob/master/tutorial_images/head_als.png)

In this page, we will discuss how to read through the .als files and extract photometry data for particular sources we are interested in, like the X-Ray Binary and comparison stars.

## Finding the stars you care about

If you recall, in past steps we took great care to align all the images to a common pixel coordinate system. This will pay off big time here. To find the stars we are interested in, in all of the .als files, we need only to identify its x,y pixel coordinates in one of the aligned images. since all of the images are aligned, these coordinates will specify the position of the star in *every aligned image*. 

Creating the coordinate list is described in length in the previous section. However, I will give a brief run down here for completeness. First, start up xgterm, ds9, and IRAF. Then in your xgterm which is running IRAF, type 

```
ecl> imexamine rccdYYMMDD.xxxx.align.fits > photcoords.lis
```

to display the image in ds9. your cursor will turn to a blinking black disk. hover your cursor over the xrb in the field, and press 'x'. repeat for the rest of the stars in the field your are interested in. once you are done press 'q' on your keyboard. if you look in your current working directory, you should find the ascii file 'photcoords.lis'. open it up in a text editor and have a look to ensure the x and y coordinates are in the first and second column. additionally, ensure there is no other junk in the header of the file. sometimes you will see a line with "z1=, z2=". This is telling you about the contrast scale being used by ds9. Delete this line and save the the file. If you try to run the code with this line in the coordinate list, it will crash. 

if you need to, copy a version of photcoords.lis to the directory where the .als files are currently stored.

now start up IPython and do the following to import python programs we will use.

```python
cd /net/xrb-archive/usb-data/PROGRAMS
import xrbOpticalReduction
import glob
```

now change directory to the place where the .als files live and the photcoords.lis file lives, and take note of the filter of the data you are reducing. a typical command sequence to crate an R band photometry data frame for AqlX-1 is listed below.

```python
cd /net/xrb-archive/usb-data/AqlX-1/fitsimages/R_aligned/
filelist=sorted(glob.glob('*.als'))
photdf=xrbOpticalReduction.mineALS(filelist,'R',photcoords='photcoords.lis',pickle=True,csv=True)
```
This is of course assuming the .als files are in the directory /net/xrb-archive/usb-data/AqlX-1/fitsimages/R_aligned/.

In the above sequence, we first create a file listing of all the *.als files in the current working directory. Then we execute the mineALS function, which iterates over every als file and extracts photometry data for the stars specified in photcoords.lis.

This will save the photometry dataframe to the variable photdf. It will also save the files 'photdf.pkl' and 'photdf.csv' to disk in your current working directory. these are pickled and comma separated value files of photdf, respectively. if you dont want to save these to disk, specify pickle=False and/or csv=False in the function call above, instead.

