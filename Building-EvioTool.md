# Building EvioTool

This tool uses a standard "cmake" build scheme. This includes a build of needed the EVIO and ET libraries.

Steps:

* git clone https://github.com/JeffersonLab/EvioTool.git
* cd EvioTool
* mkdir build # Always use out-of-place build.
* cd build
* cmake -DCMAKE\_INSTALL\_PREFIX=${HOME} # Replace ${HOME} with install dir.
* make 
* make install

The libraries currently created are:

* libevio-4.4.6
* libeviocxx-4.4.6    # Build but  not needed.
* libEvioTool 
* libHPSEvioReader

The executatble currently created are:

* EvioTool_Test
* HPSEvioReader_Test
* evio2xml
* eviocopy

## Details

The basic steps can be modified.
