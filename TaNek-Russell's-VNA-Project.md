# **Background**

This year Electronics II I have the goal of improving the Vector Network Analysis(VNA). We took on the design of making the VNA differential and adding buffer amps to reduce the noise between the low pass filter and the ADC. A third oscillator was also added to mimic the output sent in the reflection bridge. This would enable me to measure the open circuit Vs. All of these changes would require some modification to the code from the previous year.


# **Troubleshooting**

The software that I am using consists of Energia which will be comprised of C libraries offered by Texas Instruments because it is compatible by Texas Instruments because it is compatible with the MSP432. To get the energia code going, we had to make a few files into links. There were a number of files that needed to be made into links to get the program to run. Libraries such as ADC 14, constants, dynamic command parser and signal processing needed to be changed into links. To change these files we used Terminal. The program did not work when we compiled it the first time. We realized that we added the wrong "ino" file. After we added the correct "ino" file which is _wwu_vna.ino.


# **Improvements**

Improvements that are being made is changing the previous code to make it differential. This code was provided by Texas Instruments. The ADC14singleDifferential2sCompliment.c needed to be changed into .cpp and .h files. The names of the functions also had to be changed so that they do not conflict with an existing ADC14VNA file.

Pins P5.4 and P5.5 for the reference channel and P5.2 and P5.1 for the test channel have to be set to compensate for the differential mode of the VNA.
