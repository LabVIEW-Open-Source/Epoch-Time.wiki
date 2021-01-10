## GPS and UNIX Epochs Time

Unix and GPS Time computations are performed, including support for Leap Seconds. The library accounts for divergence of UTC and TAI (International Atomic Time) over time, to properly calculate GPS time.

![image](https://user-images.githubusercontent.com/11728548/104110804-2d6cfc80-52a9-11eb-8ef9-36ea583df8c7.png)

#Epochs
A series of Epoch classes are abstracted in the palette and can be used for even more granularity or to build new methods that migrate from one epoch to another. The base Epoch class represents the local system time, unless it is overwritten. Current overrides include UTC, Unix and GPS.

GPS Epoch starts on Jan 6th, 1980
Unix Epoch starts on Jan 1st, 1970
UTC Epoch starts on Jan 1st, 1904
TAI epoch starts on Jan 1st, 1900 and is used to calculate leap second differential between GPS and UTC.
GPS is fixed to TAI, by definition, but with a 19 seconds offset.

![image](https://user-images.githubusercontent.com/11728548/104110894-14b11680-52aa-11eb-88b4-a0985f16f266.png)

