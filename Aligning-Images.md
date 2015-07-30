# Common Coordinate Systems

In the previous section, we organized all the optical data by object and further organized by filter.
Now we will align all the images of a target in a particular filter. While all the images taken in the same filter will be aligned together, it is not necessarily true that they will be aligned with images of the same target for another target. 

For example. Once we are done aligning GX339-4 B images, all of the GX339-4 B frames will share the same pixel coordinate system. If we then align the GX339-4 I images, all the GX339-4 I images will share the same pixel coordinate system. But the B aligned and I aligned pixel coordinate systems are not necessarily identical.

Why go through this trouble of aligning them anyway? It turns out it will make source identification *much* easier later on when we do photometry of the images, which will make finding the xrb's and comparison stars in the allstar output a lot easier to do.

# A tutorial

I'll try to outline the workflow for aligning images in this section. We will be using some code I wrote up to handle the task of aligning the files.

It turns out aligning the images takes a bit of memory to do, so I would recommend using one of the compute nodes in the department, like turtle or tortoise. You will first need to start up an Ipython session. Also, ensure you are using the /opt/anaconda/bin/python distribution of python, because we will require use of astropy and stuff like that.

So first start up IPython, then import the module I wrote, and navigate to the data you want to align. like this

```python
cd /net/xrb-archive/usb-data/PROGRAMS
import xrbOpticalReduction
cd /net/xrb-archive/usb-data/GX339-4/fitsimages/I/
```

Now in order for this to work, we need to pick a reference image. The program will align all the other images *to the reference image*. So to make it work well, I'd recommend picking an image with low moon brightness, good seeing (fwhm of about 3 pixels is good), clear observing conditions, and good enough exposure time that the stars in the image show up. 

To check for this, you can open up an xgterm window and ds9, start up IRAF, and do

```
cl> imexamine rccdyymmdd.seqnum.fits
```

your mouse cursor will turn into a blinking black disk. hover the cursor in ds9 over a star, and press 'r' on your keyboard. A graphics terminal will open up showing a radial profile, and in the bottom right corner of the graphics terminal you will see three numbers. These three numbers are measures of the fwhm in units of pixels, done with three different algorithms. If the fwhm is around 3.2 or lower, you are probably good to go. For comparison, an image with good seeing is below, with some good choices for psf stars highlighted by green circles.

![typical psf stars](https://github.com/ih64/XRB-phot/blob/master/tutorial_images/psfstars.png)

Now you are ready to align the images. For the sake of argument, lets suppose you looked at the image named 'rccd.myimage.fits', which was taken in the I band, and thought it would work well as the reference image. Back in your Ipython terminal, do the following commands to align the other I band images to this one.

```python
xrbOpticalReduction.alignProcessed('GX339-4','I','rccd.myimage.fits','/net/xrb-archive/GX339-4/fitsimages/I_align/')
```

The first argument is the target name, the second argument is the filter you are working on, the third argument is your reference image, and the third argument is the path to the directory you want to output the aligned images to. Once you are satisfied with this, hit return. A whole ton of output will print to your terminal.

You may notice in the second half the program starts printing the geometrical transformations for each image. In some cases, it will be unable to find transformations for particular images, and will print a message in the terminal saying as much. This is to be expected for a few images, as some have oddities (tracking failed, serious cloud coverage, observations at too high airmass, so on). 

It takes a while for all of this to work, so just be patient. At the end it will print the shape of the reference image, and the prompt will hang for a while. this is normal-at this point the program is outputting the new aligned images to the output directory.  

After it is finished, you can navigate to the directory you specified for output (in this case /net/xrb-archive/GX339-4/fitsimages/I_align/) and check to see the images are there. They will have the file extension _gregister.fits) now. I'd recommend renaming the aligned images, with something like this

```shell
rename _gregister .align *fits
```

You can also open some of these up in ds9 to ensure they are in fact aligned.

If there are far fewer aligned images than images you started off with, I'd recommend trying this over with a different reference image