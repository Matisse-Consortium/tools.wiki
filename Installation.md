## Installing the pipeline

The python scripts and IRBIS interface absolutely need the MATISSE pipeline to be installed. You must refer to the [installation manual](http://www.eso.org/sci/software/pipelines/matisse/matisse-pipe-recipes.html) of the pipeline to get it installed prior to anything else. You may also refer to the [alternative installation](https://gitlab.oca.eu/MATISSE/tools/wikis/alternative-installation-of-MATISSE-pipeline) from a tar.gz file method by J. Isbell.

## Getting the python scripts

### Installation with pip

To use the main version of the python scripts, you can use pip.

`pip install --user https://gitlab.oca.eu/MATISSE/tools/-/archive/master/tools-master.tar`

## Installing directly from the git repository (dangerous!)

Download source code with git

`$ git clone git@gitlab.oca.eu:MATISSE/tools.git`

Set the directory of python files with `export PATH=$PATH:`

example: `export PATH=$PATH:/data/Tools/mat_tools`

## Getting the IRBIS scripts

Write how to do it