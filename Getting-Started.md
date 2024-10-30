# MATISSE data reduction cookbook with the python scripts
## Description of each routine (with the available options)

* to display the man page of a routine, type: `mat_***.py --h` in a terminal.

## Getting the raw data

* from the ESO archive: download your raw data + raw or processed calibration maps.
* Save them in the same directory
* unzip them  

MATISSE raw files are distributed with names sorted in chronological order. Not very easy to keep track of what's going on in the data!

To ease the use of MATISSE data, we've set up a series of little scripts that could make life easier to the end user. A non-exhaustive list is given here:

* Wanna know what star was observed during that given night full of files? --> `mat_listStars.py`
* Wanna list detector integration times associated with each raw file in a night (useful if you are missing a set of bias files)? --> `mat_listDITs.py`
* Wanna change that neat science star that was mistakenly tagged as "calibrator" by the observer? --> `mat_changeCal2Sci.py`
* Wanna browse through MATISSE files with pretty colors? --> `mat_fileDialog.py`
* Wanna have files organized by templates (telescope pointings) and have a click and point interface? --> `mat_logger.py`

## Data reduction

The automatic pipeline scripts allows you to cycle the esorex recipes on all the raw data files contained in a directory.

**It is highly advised to reduce LM bands and N band separately, by using the `--skipN` and `--skipL` options, respectively**

To use it, cd to the directory you wish to reduce your data, then type `mat_autoPipeline.py <your raw data directory>`

The script will create a Iter1 subdirectory where all the reduction block are processed. Since the result may be a bit messy, we also provide a function which groups all the final products (the oifits files) into a single directory.

`mat_tidyup_oifits.py <your processed data directory>` will create a _OIFITS directory and put all the oifits files that were produced by the pipeline in it.

`mat_tidyupCalibMap.py` --> group calibration maps in a single directory

Finally, the `mat_autoCalib.py <your oifits directory>` command will create a CALIBRATED directory where all the calibrated files will be placed.

Typical example command to run the automatic pipeline in the background with the `nohup` command (to reduce a full night takes several hours), keep track of the command executed with a script, save output to a log, and send an email when the job is finished:

```bash
export date=2008-01-04;
export user=`whoami`;
echo 'export date=$date;
mat_autoPipeline.py =<path where your raw data are>/$date --dirResult=<path where you want to reduce your data>/$date --nbCore=1 --maxIter=2;
echo "Dear $user, the process for $date is done!" | mail -s "Process done $date" your@email.eu' > run_$date.sh;
chmod +x run_$date.sh;
nohup ./run_$date.sh > run_$date.log &
```

Vizualisation tools

* `mat_showOiData.py` --> shows a synthetic sheet for each oifits file
* `mat_showOiFreq.py` --> shows visibilities and closure phases as a function of spatial frequencies
* `mat_showTransFunc.py` --> Displays the transfer function of a night
* `mat_showUV.py` --> Displays the (u,v) coverage of each star for a given set of files in a directory
* `mat_evalUV.py` --> Tentative plot of how good or bad your (u,v) plane is for imaging
