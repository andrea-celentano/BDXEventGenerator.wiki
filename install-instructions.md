**To install the BDX event generator, follow these instructions**

# SL6, 64 bits
## Pre-requirements
1. g2c (yum install g2clib-devel)
2. gfortran (yum install gcc-gfortran libgfortran)
3. git (yum install git)
4. ROOT, at least 5.32 version (see: [ROOT Web page](https://root.cern.ch/))

## Download
1. Move to a convenient working directory
2. Use: `git clone https://github.com/andrea-celentano/BDXEventGenerator/`
3. When the download is done, if you type `ls` you should see the following directory structure:
`AprimeAlAlpha1  clean.csh  DetectorInteraction  ExRootAnalysis  farm.py  job.csh  README.md  run  singleHost.py  utils.py`

## Compilation
Code compilation is automatically performed during the run. The run script will check for the existance of the binaries on the system, if not they will be compiled.