Welcome to the AndroidPatternCode wiki!

One security option for an Android lock screen is a 3x3 set of dots (Fig. 1), which can be connected in a specific pattern to unlock the phone (Fig. 2).

Fig. 1

![Blank 3x3 pattern of dots](https://raw.githubusercontent.com/wknowleskellett/AndroidPatternCode/master/Pattern.png)

Fig. 2

![3x3 pattern of connected dots](https://raw.githubusercontent.com/wknowleskellett/AndroidPatternCode/master/Connected.png)

Note that when two edge dots are connected, they automatically select any relevant central point in the process. This program will account for the fact that that central point may not be utilized later in the pattern.

Currently (September 2018) the program returns a code that uses every dot, labeled across then down from the top-left corner as integers 0 through 8. This code accounts for "middle" dots. Hopefully in the future, the program may account for a visual representation of the pattern through an elaborate print function.

