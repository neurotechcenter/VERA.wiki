In many cases, the primary goal when generating a VERA project is to produce an output file that contains information on the subject's surface model, electrode locations, electrode labels (from a given atlas), and a key relating the electrode numbering found in VERA to the electrode numbering found in a recording scheme. Most of the example Pipeline files distributed with VERA include a MatOutput component to produce such an output file. In our lab, we colloquially refer to this as the "brain.mat" file.

Below is a breakdown of a simple script that demonstrates the use of a brain.mat file. This script can be found in VERA/Tools/OutputDemo/VERAPlotElectrodesDemo.m.

