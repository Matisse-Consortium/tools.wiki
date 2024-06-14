# [MATISSE](http://www.eso.org/sci/facilities/paranal/instruments/matisse.html.html) tools

## You are on the MATISSE tools distribution page.
The MATISSE tools are an addition to the standard data reduction software [that is distributed separately by ESO](http://www.eso.org/sci/software/pipelines/matisse/matisse-pipe-recipes.html) to make it easier to use. These scripts were developped for the MATISSE commissionning to ease the reduction of [MATISSE data](https://www.eso.org/public/news/eso1808/), and may be of some use for general users. However, please note that they should be used at your own risks!
These tools ar composed of:

python tools to make data reduction easier than with only esorex
shell scripts as a wrapper for the IRBIS image reconstruction software


## Python tools
These scripts are meant to reduce and visualize data from [MATISSE](http://www.eso.org/sci/facilities/paranal/instruments/matisse.html).

### Quick install:
`pip install --user https://gitlab.oca.eu/MATISSE/tools/-/archive/master/tools-<version>.tar`
`<version>` can be `master` or `0.1`. You would then type
`pip install --user https://gitlab.oca.eu/MATISSE/tools/-/archive/master/tools-0.1.tar`
or
`pip install --user https://gitlab.oca.eu/MATISSE/tools/-/archive/master/tools-master.tar`
You may encounter missing libraries, so you may want to type also the command `pip install --user tqdm colorama` additionally.

### Quick use:

`mat_autoPipeline.py <raw data directory>`
mat_tidyupOiFits.py <product directoy>
mat_autoCalib.py <oifits directoy>
mat_showOiData.py <a MATISSE oifits file>


More info:


[Here, you will find a description of how to reduce and visualize MATISSE data](https://github.com/MATISSE/tools/-/wikis/Using%20the%20pipeline) with these scripts together with the MATISSE DRS.
Installation instructions are given [there](https://github.com/MATISSE/tools/-/wikis/Installation).


IRBIS interface
An IRBIS interface has been developed by K.-H. Hofmann as a set of shell scripts, in order to make it easy to use.

Development status
The development status of the pipeline (including the ESO version of the code) is provided [there](https://github.com/MATISSE/tools/-/wikis/Known%20bugs%20and%20development%20plan)