# Basic use with Executables

If you want to compile your code, you can follow the example of the EvioTool_Test or HPSEvioReader_Test codes.

The EvioTool_Test code uses only the EvioTool library and simply reads a little bit from an EVIO file.

The [HPSEvioReader](https://github.com/JeffersonLab/EvioTool/tree/master/HPSEvioReader) library, and the [HPSEvioReader_Test](https://github.com/JeffersonLab/EvioTool/tree/master/HPSEvioReader_Test) executable, give a more extensive example. The library shows how you can take a primitive (as in unsigned int) bank from EvioTool and write a specialize interpreter for it. This is done for the SVT bank, which for EVIO is simply a list of integers, but the data has a specific structure that is unpacked in in the [SVTbank](https://github.com/JeffersonLab/EvioTool/blob/master/HPSEvioReader/SVTbank.h) code.  