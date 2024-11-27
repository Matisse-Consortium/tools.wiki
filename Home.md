# [MATISSE](http://www.eso.org/sci/facilities/paranal/instruments/matisse.html.html) Tools

## You are on the MATISSE tools distribution page.
The MATISSE tools are an addition to the standard data reduction software [that is distributed separately by ESO](http://www.eso.org/sci/software/pipelines/matisse/matisse-pipe-recipes.html) to make it easier to use. These scripts were developped for the MATISSE commissionning to ease the reduction of [MATISSE data](https://www.eso.org/public/news/eso1808/), and may be of some use for general users. However, please note that they should be used at your own risks!
These tools are composed of:

1. Python tools to make data reduction easier than only with `esorex`
2. Shell scripts as a wrapper for the IRBIS image reconstruction software


## Python tools
These scripts are meant to reduce and visualize data from [MATISSE](http://www.eso.org/sci/facilities/paranal/instruments/matisse.html).

### Quick install:
```bash
pip install git+https://github.com/Matisse-Consortium/tools.git
```

You may encounter missing libraries, so you may want to type also the command `pip install tqdm colorama` additionally.

### Quick use

1. `mat_autoPipeline.py <raw data directory>`
2. `mat_tidyupOiFits.py <product directory>`
3. `mat_autoCalib.py <oifits directory>`
4. `mat_showOiData.py <a MATISSE oifits file>`


### More info

* Installation instructions are given [here](https://github.com/Matisse-Consortium/tools/wiki/Installation).


## IRBIS interface
An IRBIS interface has been developed by K. H. Hofmann as a set of shell scripts, in order to make it easy to use.

## Development status
The development status of the pipeline (including the ESO version of the code) is ongoing.