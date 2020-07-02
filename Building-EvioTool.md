# Building EvioTool

This tool uses a standard "cmake" build scheme. This includes a build of needed the EVIO and ET libraries.

Steps:

* git clone https://github.com/JeffersonLab/EvioTool.git
* cd EvioTool
* mkdir build # Always use out-of-place build.
* cd build
* cmake -DCMAKE\_INSTALL\_PREFIX=${HOME} .. # Replace ${HOME} with install dir.
* make 
* make install

The libraries currently created are:

* libevio-5.1
    * libeviocxx is no longer build, but can be turned on if you want. Edit the CMakeLists.txt.
* libEvioTool 
* libHPSEvioReader

The executatble created are, amongst others:

* EvioTool_Test
* HPSEvioReader_Test
* HPS_Trigger_Filter
* evio2xml
* eviocopy

## Details

The basic steps can be modified.
