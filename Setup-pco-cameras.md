Draft:
1. install pco camware: https://www.pco.de/software/camera-control-software/pcocamware/
2. install pco matlab: https://www.pco.de/software/third-party-software/matlab/
3. Download and install Matlab Compiler: https://de.mathworks.com/matlabcentral/fileexchange/52848-matlab-support-for-mingw-w64-c-c-compiler
4. Open folder of pco matlab installation, run "pco.matlab\scripts\setup_files.m" in Matlab
5. copy contents of folder "scripts" to "PIVlab\PIVlab_capture_resources\PCO_resources\scripts" or PIVlab App or Toolbox folder
6. Run pco_sdk_example_live_add.m in the scripts folder to see a preview image of youorcamera in matlab. This shouldrun without errors.
Done.