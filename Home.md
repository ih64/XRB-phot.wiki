# XRB-phot

## About

The Yale X-Ray binary group has been using the SMARTS 1.3-m telescope + ANDICAM imager in CTIO to photometricaly monitor southern X-Ray Binary sources since 2003. In this project, we aim to organize the SMARTS optical data for these targets, and then use a photometry pipeline to create long term light curves for each of them.  

In the future, we hope to fold in an IR pipeline that will combine dither positions, do sky subtraction, and flat fielding so we can use our photometry pipeline to generate IR data, as well.  

Additionally, we hope to incorporate data taken with the YALO 1-m telescope + ANDICAM. These data are from 1998 and 1999, and are currently stored on magnetic tapes.  

## Finding and Organizing Data

There is a lot of data here. Let's describe where it comes from, where it is, and how it got there.

Everything involved in this project is under the directory /net/xrb-archive/usb-data/. Craig set up this space for me to pull old data off hard drives and organize it by object. Along with the fits images on disk, I've also started putting programs that deal with the fits images, and even images that I've pulled off of CD's, here too. In the future, you may choose to reorganize everything to reflect this. For now, though, I'll try to describe how everything is currently arranged so it is understandable, and easier for you to reorganize if you choose to.

### Finding XRB data on SMARTS[1,2,3]

I tried to first systematically understand where the smarts data is on the hard drives before downloading them and working on them. To this end, I slapped together two hack-y programs in the module xrbOpticalAddressBook.py. On the yale computers, this program and all programs are under /net/xrb-archive/usb-data/PROGRAMS/

The programs in xrbOpticalAddressBook.py made output files, which I'v moved to /net/xrb-archive/HARDDRIVEPATHS.
There you will find YYYYxtb.txt. These files have the paths of any smarts data with yale-03a-0001 as the owner, organized by the year YYYY.

You will also find some .txt files that are named after targets. these list the paths for all the smarts data on the hard drive, organized by object. To make these, you might do something in IRAF like

```
heselet @2015xrb.txt $I "OBJECT=='LMCX-3'" > LMCX-3.txt
heselet @2014xtb.txt $I "OBJECT=='LMCX-3'" > LMCX-3.txt
heselet @2013xrb.txt $I "OBJECT=='LMCX-3'" > LMCX-3.txt
heselet @2012xrb.txt $I "OBJECT=='LMCX-3'" > LMCX-3.txt
```
and so on

Once you create these OBJECT.txt files, you can start copying data off of the hard drives to /net/xrb-archive/usb-dat/ like this, for example,

```
!mkdir /net/xrb-archive/usb-data/LMCX-3/
!mkdir /net/xrb-archive/usb-data/LMCX-3/fitsimages
imcopy @LMCX-3.txt /net/xrb-archive/usb-data/LMCX-3/fitsimages
```

Another cool file in there is objects_by_year.txt. It breaks down the observations by year by object by filter.

After sorting images by object, we can start to sort them further by filter. Let's see that in the next section

### Getting Data off CD's

This is much easier to do, because Suzanne has already done the heavy lifting. She organized SMARTS data from 2003-2010 by object on CD. Find them in a binder and stick the CD's in your computer. You will have to look under /media/disk or /media/K3b\ data\ project/ to see the data that is on the disk. From there, you copy the data over to the target directory under /net/xrb-archive/usb-data/ you set up in the step above.

### Organization by Object

Under /net/xrb-archive/usb-data/ you will find directories named after targets. These have all the optical fits images I could find for that target (from the hard drives *and* cds). All of these directories have the following substructure

+Target  
-----+B   
-----+B_aligned   
-----+V  
-----+V_aligned  
-----+I  
-----+I_aligned  

The fits images are subdivided by what filter they were observed in. The data pulled off from disks or cds is are in the B,V, and I filters. the {B,V,I}_align directories contain versions of the images in the {B,V,I} directories that have been aligned to a common coordinate system. More on that later.

To sort the fits images into their filter directories, you might do something like this

```
!mkdir B/
!mkdir V/
!mkdir I/
hselect *.fits $I "CCDFLTID=='B'" > B.lis
hselect *.fits $I "CCDFLTID=='V'" > V.lis
hselect *.fits $I "CCDFLTID=='I'" > I.lis
move @B.lis B/
move @V.lis V/
move @I.lis I/
delete *.lis
```

In the next session, we will discuss what to do with the {B,V,I}_align directories in the next section.

## Aligning Images

