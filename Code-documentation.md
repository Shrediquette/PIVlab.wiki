This document explains all files and functions that are part of PIVlab. The files are listed in alphabetical order.
## accuracy.m
Test script for new users. Generates random artificial PIV images, analyzes them and compares the calculated velocity with the true velocity.
## background_GUI.fig, .m
A GUI that can be used to calculate the average image from a series of images. This image is subtracted from each image, and the resulting image is stored.
## dctn.m
From Damien Garcia: N-D discrete cosine transform. Used in smoothn.m.
## ellipse.m
From D.G. Long: Adds ellipse to plot. Used in PIVlab to extract velocity data from an elliptic area.
## exportfig.m
Exports figures. Used to export image formats from PIVlab.
## f_readB16.m
From Carl Hall: Reads PCO b16 image format. Used to import b16 files in PIVlab.
## fastLICFunction.m ,.c
From Nima Bigdely Shamlo, Matlab VFV Toolbox 1.0: Generates Line Integral Convolution visualization in PIVlab. The C-Code needs to be compiled for each Matlab installation (compilation runs automatically if a suitable compiler is installed in Matlab, e.g. the "MATLAB Support for MinGW-w64 C/C++ Compiler").
## hsbmap.mat
Custom colormap data
## icons.mat
Graphics for the zoom and pan icons
## icons_quick.mat
Graphics for the Quick-Access toolbar
## idctn.m
From Damien Garcia: N-D inverse discrete cosine transform. Used in smoothn.m.
## inpaint_nans.m
From John D'Errico: Used to interpolate missing data. Better than nearest neighbor, linear or spline interpolation (see Williams Thesis).
## mmstream2.m
From D.C. Hanselman: Draws 2D streamlines in PIVlab.
## nanmax.m



## PIVlab_postproc.m
Post-processes vector map data that was generated in PIVlab. It contains a filter for velocity limits, a local median check and a stdev filter.
## PIVlab_preproc.m
Preprocesses PIV images before analysis. It stretches the histogram (especially important with 16-bit images), performs intensity capping, performs contrast-limited adaptive histogram equalization (CLAHE), performs a spatial highpass, and a wiener2 denoise filter.
## PIVlab_Quickview.m ,.fig
An additional GUI that is helpful when recording PIV images. It allows to quickly assess the suitability of camera and timing settings of the recorded images by displaying raw data, vectors, displacement histogram and correlation coefficients.