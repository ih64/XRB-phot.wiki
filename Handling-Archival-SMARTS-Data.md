# Finding and Organizing Data

There is a lot of data here. Let's describe where it comes from, where it is, and how it got there.

Everything involved in this project is under the directory /net/xrb-archive/usb-data/. Craig set up this space for me to pull old data off hard drives and organize it by object. Along with the fits images on disk, I've also started putting programs that deal with the fits images, and even images that I've pulled off of CD's, here too. In the future, you may choose to reorganize everything to reflect this. For now, though, I'll try to describe how everything is currently arranged so it is understandable, and easier for you to reorganize if you choose to.

## Finding XRB data on SMARTS[1,2,3]

I tried to first systematically understand where the smarts data is on the hard drives before downloading them and working on them. To this end, I slapped together two hack-y programs in the module xrbOpticalAddressBook.py. On the yale computers, this program and all programs are under /net/xrb-archive/usb-data/PROGRAMS/

The programs in xrbOpticalAddressBook.py made output files, which I'v moved to /net/xrb-archive/HARDDRIVEPATHS.
There you will find YYYYxtb.txt. These files have the paths of any smarts data with YALE-03A-0001 as the owner, organized by the year YYYY.

You will also find some .txt files that are named after targets. these list the paths for all the smarts data on the hard drive, organized by object. To make these, you might do something in IRAF like

```
ecl> heselet @2015xrb.txt $I "OBJECT=='LMCX-3'" > LMCX-3.txt
ecl> heselet @2014xtb.txt $I "OBJECT=='LMCX-3'" > LMCX-3.txt
ecl> heselet @2013xrb.txt $I "OBJECT=='LMCX-3'" > LMCX-3.txt
ecl> heselet @2012xrb.txt $I "OBJECT=='LMCX-3'" > LMCX-3.txt
```
and so on

Once you create these OBJECT.txt files, you can start copying data off of the hard drives to /net/xrb-archive/usb-data/ like this, for example,

```
ecl> !mkdir /net/xrb-archive/usb-data/LMCX-3/
ecl> !mkdir /net/xrb-archive/usb-data/LMCX-3/fitsimages
ecl> imcopy @LMCX-3.txt /net/xrb-archive/usb-data/LMCX-3/fitsimages
```

Another cool file in there is objects_by_year.txt. It breaks down the observations by year by object by filter.

After sorting images by object, we can start to sort them further by filter. Let's see that in a later section.

## Getting Data off CD's

This is much easier to do, because Suzanne has already done the heavy lifting. She organized SMARTS data from 2003-2010 by object on CD. Find them in a binder and stick the CD's in your computer. You will have to look under /media/disk or /media/K3b\ data\ project/ to see the data that is on the disk, depending on the type of CD. From there, you copy the data over to the target directory under /net/xrb-archive/usb-data/ you set up in the step above. I would recommend you don't change directory to /media/disk/ or /media/K3B\ data\ project/, because this has lead to problems ejecting and unmounting the disk. Instead, do something like this

```shell
cd ~
rsync --ignore-existing /media/disk/ccdTargetdata/*.fits /net/xrb-archive/usb-data/Target/fitsimages/
```

this will ensure you are not in the directory /media/, and will ensure you don't spend time overwritting data you have already downloaded from hard drives.

## Organization by Object

Under /net/xrb-archive/usb-data/ you will find directories named after targets. These have all the optical fits images I could find for that target (from the hard drives *and* cds). All of these directories have the following substructure (using GX339-4 as an example)

GX339-4/
* fitsimages/  
  * B/   
  * B_aligned/   
  * V/  
  * V_aligned/  
  * I/  
  * I_aligned/
* photometry  
  * B_aligned/   
  * V_aligned/  
  * I_aligned/

The fits images are subdivided by what filter they were observed in. The data pulled off from disks or cds is are in the B,V, and I filters. the {B,V,I}_align directories contain versions of the images in the {B,V,I} directories that have been aligned to a common coordinate system. More on that later.

To sort the fits images into their filter directories, you might do something like this in IRAF

```
ecl> cd /net/xrb-archive/usb-data/TARGET/fitsimages/
ecl> !mkdir B/
ecl> !mkdir V/
ecl> !mkdir I/
ecl> hselect *.fits $I "CCDFLTID=='B'" > B.lis
ecl> hselect *.fits $I "CCDFLTID=='V'" > V.lis
ecl> hselect *.fits $I "CCDFLTID=='I'" > I.lis
ecl> move @B.lis B/
ecl> move @V.lis V/
ecl> move @I.lis I/
ecl> delete *.lis
```

### Caveats
Although it is not common, some objects also have observations in the R band. In this case, you will also find R and R_align directories under their target directory.

Some objects will also have a directory TARGET/fitsimages/corrupted. There you will find fits files that cannot be read, have corrupted headers, and so forth. In my experience so far, corrupted data are data that come from CD's. Some of the CD's have been sitting in binders for a few years, and I suppose have degraded a bit.

The data on hard drives is from the year 2009 and onward. 2009, 2010, and the first three months of 2011 are on the hard drive SMARTS1. The last part of 2011, and 2012 are on SMARTS2. The rest is on SMARTS3. 

Data from 2003-2009 is on CDs, although some targets have CD's of data up to 2010. There is some overlap between the time coverage of CD data and hard drive data. I copied all of the 2009 data from hard drive first, and then the 2009 data from CD second, to ensure that any data not at the intersection of the two was copied. However, I did not document well which files come from CD and which come from hard drive.

In the next session, we will discuss what to do with the {B,V,I}_align directories in the next section.