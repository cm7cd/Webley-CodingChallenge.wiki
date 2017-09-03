Webley-coding challenge

A coding challenge from Webley to process the data from CSV files and find the combination of dishes from a menu to exactly match the target price

Firstly, pull or download the code from GitHub and save it on your local machine.

Steps to run the project:

Install Java on Ubuntu a. sudo apt-get install default-jre b. sudo apt-get install default-jdk
Download the project and save it on your local machine.
You have to download the jar file and place in /usr/local folder. For your convenient purpose, I have placed it on GitHub. Install log4j file and set the path in case to have log files generated
$ export CLASSPATH=$CLASSPATH:/usr/local/apache-log4j-1.2.17/log4j-1.2.17.jar
$ export PATH=$PATH:/usr/local/apache-log4j-1.2.17/
Open terminal and move to the project folder and file by using command cd
For compilation use javac MenuPuzzle.java
For execution java MenuPuzzle
Now, you can see the output on the terminal if you find any combinations with logs generated, in case if you want to check in a separate file you can find in the same location named with menupuzzle.txt
Notes:

Code can be executed on Windows and Linux machines you can find the appropriate folders on the GitHub
Programs accept an input file in CSV format, reads the information and extracts the date based on the criteria provided.
Log4j Jar file https://github.com/cm7cd/Webley-CodingChallenge/blob/master/log4j-1.2.17.zip

Linux Version https://github.com/cm7cd/Webley-CodingChallenge/tree/master/Webley-Linux/Webley

Windows or eclipse version https://github.com/cm7cd/Webley-CodingChallenge/tree/master/Webley-Windows/Webley